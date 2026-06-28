# WPA Cracking

Echoputer implements a complete, self-contained WPA/WPA2-PSK offline cracking pipeline.
No external tools, no host PC, no internet connection is required once a handshake or PMKID has been captured.
All cryptographic primitives — SHA-1, HMAC-SHA1, PBKDF2, and the IEEE 802.11i PRF — are written in pure no_std Rust inside `src/radio/wpa.rs`.
The cracking path is exercised by the `networktest` feature against authoritative published test vectors.

---

## Table of Contents

1. [Background: WPA/WPA2-PSK Security Model](#background-wpawpa2-psk-security-model)
2. [The Crypto Chain from Passphrase to MIC](#the-crypto-chain-from-passphrase-to-mic)
   - [SHA-1](#sha-1)
   - [HMAC-SHA1](#hmac-sha1)
   - [PBKDF2 → PMK](#pbkdf2--pmk)
   - [PRF-512 → PTK](#prf-512--ptk)
   - [KCK and the EAPOL-Key MIC](#kck-and-the-eapol-key-mic)
3. [The IEEE 802.11i 4-Way Handshake](#the-ieee-80211i-4-way-handshake)
   - [Message Flow](#message-flow)
   - [Key Information Bits](#key-information-bits)
4. [Frame Parsing: LLC/SNAP to EAPOL-Key Body](#frame-parsing-llcsnap-to-eapol-key-body)
5. [PMKID: Clientless Crack Handle](#pmkid-clientless-crack-handle)
   - [KDE Wire Format](#kde-wire-format)
6. [The Handshake Struct](#the-handshake-struct)
7. [Offline Crack Loop](#offline-crack-loop)
   - [Built-in Weak List](#built-in-weak-list)
   - [SD Wordlist](#sd-wordlist)
   - [Performance on the LX7](#performance-on-the-lx7)
8. [The hashcat .22000 Format](#the-hashcat-22000-format)
9. [Capture Paths in mod.rs](#capture-paths-in-modrs)
   - [Passive Sniff](#passive-sniff)
   - [Active PMKID Solicitation](#active-pmkid-solicitation)
   - [Evil-Twin Half-Handshake](#evil-twin-half-handshake)
10. [Test Vectors and networktest](#test-vectors-and-networktest)
11. [References](#references)

---

## Background: WPA/WPA2-PSK Security Model

[Wi-Fi Protected Access 2](https://en.wikipedia.org/wiki/WPA2) (WPA2), standardised as [IEEE 802.11i-2004](https://en.wikipedia.org/wiki/IEEE_802.11i-2004), replaced the broken WEP and the transitional WPA (TKIP) with a cryptographically sound authenticated key exchange.
In **Personal** (PSK) mode — the mode used by home and small-office networks — both the access point and each supplicant (client) derive session keys from a shared passphrase.
The passphrase is never transmitted.
Instead it is stretched by a slow key-derivation function into a **Pairwise Master Key (PMK)**, and both sides then prove knowledge of the PMK by computing a Message Integrity Code (MIC) over the handshake frames.

The weakness exploited here is a **dictionary attack** on that MIC: if an attacker captures the 4-way handshake frames (or the PMKID from the first message), they can test candidate passphrases offline at the rate their hardware allows.
The attack was first made practical by [coWPAtty (2004)](https://en.wikipedia.org/wiki/CoWPAtty) and was later systematically accelerated by GPU cracking tools such as hashcat.
The Echoputer implementation runs the same computation — all on the ESP32-S3 microcontroller.

---

## The Crypto Chain from Passphrase to MIC

### SHA-1

[SHA-1](https://en.wikipedia.org/wiki/SHA-1) (Secure Hash Algorithm 1) is a 160-bit (20-byte) cryptographic hash function standardised in [FIPS PUB 180-4](https://csrc.nist.gov/publications/detail/fips/180/4/final).
Although SHA-1 is no longer recommended for collision-sensitive applications, it remains the correct primitive inside WPA2's HMAC-SHA1 construction (where preimage resistance, not collision resistance, is what matters).

Implementation: `wpa::sha1` in `src/radio/wpa.rs`.

The function follows the standard Merkle–Damgård construction:

1. Pad the message: append `0x80`, then zero bytes until `len % 64 == 56`, then the 64-bit big-endian bit count.
2. Process each 64-byte block through an 80-round schedule with four non-linear functions and four round constants:

```
rounds  0–19: f = (b & c) | (~b & d),  k = 0x5A827999
rounds 20–39: f = b ^ c ^ d,           k = 0x6ED9EBA1
rounds 40–59: f = (b&c) | (b&d) | (c&d), k = 0x8F1BBCDC
rounds 60–79: f = b ^ c ^ d,           k = 0xCA62C1D6
```

3. Add the compressed values back into the five 32-bit state words (initial constants `67452301 EFCDAB89 98BADCFE 10325476 C3D2E1F0`).
4. Serialise the five words big-endian → 20-byte digest.

The implementation is verified against the known-answer test `sha1("abc") == a9993e364706816aba3e25717850c26c9cd0d89d`.

### HMAC-SHA1

[HMAC](https://en.wikipedia.org/wiki/HMAC) (Hash-based Message Authentication Code) is defined in [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104).
Given a key `K` and message `m`:

```
HMAC(K, m) = SHA1( (K ⊕ opad) || SHA1( (K ⊕ ipad) || m ) )
```

where `ipad = 0x36 * 64` and `opad = 0x5C * 64`, and the key is zero-padded (or SHA1-hashed if longer than 64 bytes) to 64 bytes.

Implementation: `wpa::hmac_sha1` in `src/radio/wpa.rs`.

```rust
pub fn hmac_sha1(key: &[u8], msg: &[u8]) -> [u8; 20] {
    let mut k = [0u8; 64];
    if key.len() > 64 { k[..20].copy_from_slice(&sha1(key)); }
    else              { k[..key.len()].copy_from_slice(key); }
    let mut ipad = [0x36u8; 64];
    let mut opad = [0x5cu8; 64];
    for i in 0..64 { ipad[i] ^= k[i]; opad[i] ^= k[i]; }
    let ih = sha1(&[ipad, msg].concat());
    sha1(&[opad, ih].concat())
}
```

Verified against [RFC 2202](https://www.rfc-editor.org/rfc/rfc2202) test vector 1: `HMAC-SHA1(0x0b*20, "Hi There") == b617318655057264e28bc0b6fb378c8ef146be00`.

### PBKDF2 → PMK

[PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) (Password-Based Key Derivation Function 2) is defined in [RFC 2898](https://www.rfc-editor.org/rfc/rfc2898) (superseded for clarity by [RFC 8018](https://www.rfc-editor.org/rfc/rfc8018)).
For WPA/WPA2, the PMK is:

```
PMK = PBKDF2(HMAC-SHA1, passphrase, SSID, 4096, 32)
```

That is: 4096 iterations of HMAC-SHA1, with the SSID as the salt, yielding 32 bytes.

The derivation works in blocks.  For a 32-byte output and a 20-byte PRF only two blocks are needed (block 1 gives bytes 0–19, block 2 gives bytes 20–31):

```
U₁ = HMAC-SHA1(pass, salt || INT(block))
U₂ = HMAC-SHA1(pass, U₁)
...
U₄₀₉₆ = HMAC-SHA1(pass, U₄₀₉₅)
T = U₁ ⊕ U₂ ⊕ ... ⊕ U₄₀₉₆
```

Implementation: `wpa::pbkdf2_sha1` and the thin wrapper `wpa::wpa_pmk`:

```rust
pub fn wpa_pmk(passphrase: &str, ssid: &str) -> [u8; 32] {
    let mut pmk = [0u8; 32];
    pbkdf2_sha1(passphrase.as_bytes(), ssid.as_bytes(), 4096, &mut pmk);
    pmk
}
```

Verified against the [RFC 6070](https://www.rfc-editor.org/rfc/rfc6070) test vectors (`c=1` and `c=4096`) and the PMK test vector from [IEEE 802.11i Annex H.4](https://standards.ieee.org/ieee/802.11i/3127/): `wpa_pmk("password", "IEEE") == f42c6fc52df0ebef9ebb4b90b38a5f902e83fe1b135a70e23aed762e9710a12e`.

The WPA passphrase length constraint is 8–63 printable ASCII characters (defined in IEEE 802.11i § 8.5.1.3); the crack loop silently skips shorter/longer wordlist lines.

### PRF-512 → PTK

The [IEEE 802.11i](https://en.wikipedia.org/wiki/IEEE_802.11i-2004) Pseudo-Random Function (PRF) stretches the 32-byte PMK into the 64-byte Pairwise Transient Key (PTK) used for actual traffic encryption.
The label string is exactly `"Pairwise key expansion"`, and the data field is a lexicographically ordered concatenation of the two MAC addresses and the two nonces:

```
B = min(AA, SA) || max(AA, SA) || min(ANonce, SNonce) || max(ANonce, SNonce)
PTK = PRF-512(PMK, "Pairwise key expansion", B)
```

where each PRF block is `HMAC-SHA1(PMK, label || 0x00 || data || i)` for `i = 0, 1, 2, ...`, with blocks concatenated until 64 bytes are filled.

Implementation: the private function `prf512` in `src/radio/wpa.rs`:

```rust
fn prf512(key: &[u8], label: &[u8], data: &[u8], out: &mut [u8; 64]) {
    let mut off = 0usize;
    let mut i = 0u8;
    while off < 64 {
        let mut buf = Vec::with_capacity(label.len() + data.len() + 2);
        buf.extend_from_slice(label);
        buf.push(0x00);
        buf.extend_from_slice(data);
        buf.push(i);
        let h = hmac_sha1(key, &buf);
        let n = core::cmp::min(20, 64 - off);
        out[off..off + n].copy_from_slice(&h[..n]);
        off += n; i += 1;
    }
}
```

Three HMAC-SHA1 calls suffice: 3 × 20 = 60 bytes from iterations 0–2, plus 4 bytes of iteration 3, gives 64 bytes total.

### KCK and the EAPOL-Key MIC

The PTK is partitioned into sub-keys (IEEE 802.11i § 8.5.1.2):

| Bytes | Sub-key |
|-------|---------|
| 0–15  | KCK — Key Confirmation Key |
| 16–31 | KEK — Key Encryption Key |
| 32–63 | TK — Temporal Key (traffic encryption) |

The **MIC** (Message Integrity Code) in msg2 and msg3 is computed as:

```
MIC = HMAC-SHA1(KCK, EAPOL-Key-frame-with-MIC-field-zeroed)[0..16]
```

Only the first 16 bytes of the 20-byte HMAC-SHA1 output are used.
This is exactly the computation that [hashcat mode 22000](https://hashcat.net/wiki/doku.php?id=hashcat) performs internally.
Verifying a candidate passphrase therefore requires:

1. Compute PMK via PBKDF2 (4096 HMAC-SHA1 calls — the expensive step).
2. Compute PTK via PRF-512 (3–4 HMAC-SHA1 calls — cheap).
3. Compute MIC via HMAC-SHA1(KCK, eapol) and compare the first 16 bytes — (1 HMAC-SHA1 call, cheap).

The implementation in `wpa::check_passphrase` (`src/radio/wpa.rs`):

```rust
pub fn check_passphrase(hs: &Handshake, pass: &str) -> bool {
    // PMKID path omitted here — see PMKID section
    let pmk = wpa_pmk(pass, hs.ssid_str());
    let mut b = Vec::with_capacity(76);
    let (m1, m2) = if hs.ap_mac <= hs.cli_mac { (&hs.ap_mac, &hs.cli_mac) } else { (&hs.cli_mac, &hs.ap_mac) };
    b.extend_from_slice(m1); b.extend_from_slice(m2);
    let (n1, n2) = if hs.anonce <= hs.snonce { (&hs.anonce, &hs.snonce) } else { (&hs.snonce, &hs.anonce) };
    b.extend_from_slice(n1); b.extend_from_slice(n2);
    let mut ptk = [0u8; 64];
    prf512(&pmk, b"Pairwise key expansion", &b, &mut ptk);
    let mic = hmac_sha1(&ptk[..16], &hs.eapol[..hs.eapol_len]);
    mic[..16] == hs.mic
}
```

The `eapol` buffer is the raw 802.1X frame from msg2, with its own MIC field zeroed at byte offsets 81–96 within the frame (i.e., `eapol[81..97] = [0; 16]`).
This zeroing must happen at capture time; the stored `Handshake.mic` holds the captured MIC separately.

---

## The IEEE 802.11i 4-Way Handshake

The [4-Way Handshake](https://en.wikipedia.org/wiki/IEEE_802.11i-2004#The_four-way_handshake) is the protocol by which an authenticator (AP) and a supplicant (STA) prove mutual knowledge of the PMK and derive fresh per-session PTKs.
It uses EAPOL-Key frames (EAP over LAN, [IEEE 802.1X](https://en.wikipedia.org/wiki/IEEE_802.1X)) transported inside 802.11 data frames.

### Message Flow

```
AP                                            STA
 |                                              |
 |--- msg1: ANonce (AP-generated random) ------>|
 |                                              |
 |<-- msg2: SNonce + MIC(KCK, msg2) -----------|
 |          STA generates SNonce here;          |
 |          both sides now have PTK             |
 |                                              |
 |--- msg3: install GTK + MIC ----------------->|
 |                                              |
 |<-- msg4: ACK + MIC -------------------------|
```

The attacker needs msg1 (for ANonce) and msg2 (for SNonce and the MIC).
With those two frames, any candidate passphrase can be tested offline without further interaction with the AP.

### Key Information Bits

The `key_info` word at byte offsets `[bs+1..bs+3]` of the EAPOL-Key body encodes the message type via three flags (bit positions from LSB):

| Bit | Mask   | Meaning |
|-----|--------|---------|
| 3   | 0x0008 | Pairwise key (vs. group) |
| 7   | 0x0080 | ACK (AP→STA direction) |
| 8   | 0x0100 | MIC present |
| 9   | 0x0200 | Secure (keys already installed) |
| 12  | 0x1000 | Encrypted Key Data |
| 0–2 | 0x0007 | Key Descriptor Version (2 = HMAC-SHA1/CCMP; 1 = HMAC-MD5/TKIP) |

The four message types are disambiguated as:

| ACK | MIC | Secure | Message |
|-----|-----|--------|---------|
| 1   | 0   | –      | 1 (ANonce from AP) |
| 0   | 1   | 0      | 2 (SNonce + MIC from STA) |
| 1   | 1   | –      | 3 (GTK install from AP) |
| 0   | 1   | 1      | 4 (ACK from STA) |

This is the logic in `wpa::parse_eapol` (lines 353–359 of `src/radio/wpa.rs`).

---

## Frame Parsing: LLC/SNAP to EAPOL-Key Body

An 802.11 data frame carrying an EAPOL packet has the following structure:

```
[ 802.11 MAC header (24–30 bytes, variable with QoS/addr4) ]
[ LLC/SNAP: AA AA 03 00 00 00 88 8E ]   ← 8 bytes; 0x888E = EAPOL ethertype
[ 802.1X header: version(1) type(1) len(2) ]  ← type 0x03 = EAPOL-Key
[ EAPOL-Key body (95+ bytes) ]
```

EAPOL-Key body byte offsets (from the body start `bs`):

| Offset | Length | Field |
|--------|--------|-------|
| 0      | 1      | Descriptor Type (0x02 = RSN) |
| 1–2    | 2      | Key Information |
| 3–4    | 2      | Key Length |
| 5–12   | 8      | Key Replay Counter |
| 13–44  | 32     | Key Nonce (ANonce or SNonce) |
| 45–60  | 16     | Key IV |
| 61–68  | 8      | Key RSC |
| 69–76  | 8      | Reserved |
| 77–92  | 16     | Key MIC |
| 93–94  | 2      | Key Data Length |
| 95+    | var    | Key Data (KDEs) |

The **MIC field** at body offset 77–92 maps to 802.1X-frame offsets 81–96 (adding the 4-byte 802.1X header: version + type + 2-byte length).
This is why the zeroing step in `handshake_cb` (`src/radio/mod.rs`, lines 292–295) writes to `eapol[81..97]`.

`parse_eapol` tolerates variable-length 802.11 MAC headers (24 bytes for non-QoS, 26 for QoS) by scanning a 16-byte window starting at offset 24 for the LLC/SNAP signature `AA AA 03 ... 88 8E`.
Address extraction uses the ToDS/FromDS bits in the Frame Control byte to determine which address field is the BSSID and which is the STA:

```rust
let (bssid, sta) = if tods && !fromds {
    (slice6(d, 4), slice6(d, 10)) // STA -> AP: addr1=BSSID, addr2=STA
} else if !tods && fromds {
    (slice6(d, 10), slice6(d, 4)) // AP -> STA: addr1=STA, addr2=BSSID
} else {
    (slice6(d, 16), slice6(d, 10)) // IBSS/WDS: addr3=BSSID
};
```

---

## PMKID: Clientless Crack Handle

The [PMKID attack](https://hashcat.net/forum/thread-7717.html) was published by Jens Steube (hashcat's author) in 2018.
It eliminates the need to capture msg2: the AP broadcasts a **PMKID** in the Key Data of msg1, and that PMKID is a deterministic function of the PMK and the two MAC addresses.

```
PMKID = HMAC-SHA1(PMK, "PMK Name" || AP_MAC || STA_MAC)[0..16]
```

Because the PMK is derived entirely from the passphrase and SSID, an attacker can test candidate passphrases by recomputing this hash without ever waiting for a client to connect.
The attack requires only that the attacker receive one msg1 from the AP.

The PMKID is delivered as an [RSN](https://en.wikipedia.org/wiki/IEEE_802.11i-2004#RSN_IE) Information Element **Key Data Encapsulation (KDE)** in the msg1 Key Data field.

### KDE Wire Format

A KDE has the form `type(1) || length(1) || OUI(3) || data-type(1) || body`:

```
DD 14 00 0F AC 04 <16-byte PMKID>
│  │  └──────┘ │  └─────────────┘
│  │   OUI     │   PMKID (16 B)
│  │           └── KDE type: PMKID List (4)
│  └── length: 0x14 = 20 (OUI 3 + type 1 + PMKID 16)
└── KDE id: vendor-specific (0xDD)
```

`wpa::find_pmkid` walks the Key Data TLV list looking for `id=0xDD, OUI=00:0F:AC, data-type=04`, then returns `body[4..20]` as the 16-byte PMKID (discarding all-zero PMKIDs, which some APs pad in without a real value).

`check_passphrase` handles the PMKID path:

```rust
if let Some(want) = hs.pmkid {
    let pmk = wpa_pmk(pass, hs.ssid_str());
    let mut m = Vec::with_capacity(20);
    m.extend_from_slice(b"PMK Name");
    m.extend_from_slice(&hs.ap_mac);
    m.extend_from_slice(&hs.cli_mac);
    return hmac_sha1(&pmk, &m)[..16] == want;
}
```

A PMKID crack still requires the full PBKDF2 computation per candidate — it is not cheaper per-candidate than a 4-way crack.
Its advantage is that it requires no client traffic: msg1 alone is enough.

Only msg1 frames with **unencrypted** Key Data (key-info bit 0x1000 clear) carry a readable PMKID KDE.
The `enc_key_data` guard in `parse_eapol` ensures encrypted-key-data frames are not mistakenly inspected.

---

## The Handshake Struct

`wpa::Handshake` (`src/radio/wpa.rs`, lines 137–171) is the fixed-size, stack-allocatable representation of a captured credential artifact.
All fields are plain arrays — no heap allocation, suitable for the `UnsafeCell`-based static `HS` in `src/radio/mod.rs`.

```rust
pub struct Handshake {
    pub ssid:     [u8; 32],   // SSID bytes
    pub ssid_len: usize,
    pub ap_mac:   [u8; 6],
    pub cli_mac:  [u8; 6],
    pub anonce:   [u8; 32],   // from msg1 (unused for PMKID path)
    pub snonce:   [u8; 32],   // from msg2 (unused for PMKID path)
    pub eapol:    [u8; 256],  // msg2 802.1X frame, MIC field zeroed
    pub eapol_len: usize,
    pub mic:      [u8; 16],   // captured MIC from msg2
    pub key_ver:  u8,         // 2 = WPA2/CCMP (HMAC-SHA1); 1 = WPA/TKIP (not implemented)
    pub pmkid:    Option<[u8; 16]>, // Some = use PMKID path; None = use 4-way path
}
```

When `pmkid` is `Some`, the `anonce`, `snonce`, `eapol`, `eapol_len`, and `mic` fields are unused.
When it is `None`, the full 4-way MIC verification path is taken.

The `key_ver` field is currently only used to guard the 4-way path: WPA1/TKIP (key_ver=1) uses HMAC-MD5 for the MIC and is not yet implemented; `check_passphrase` returns `false` immediately for those.

---

## Offline Crack Loop

### Built-in Weak List

`Radio::WIFI_PASSWORDS` in `src/radio/mod.rs` (lines 1126–1130) is a 18-entry static list of the most commonly set WiFi passphrases:

```rust
const WIFI_PASSWORDS: &'static [&'static str] = &[
    "12345678", "123456789", "1234567890", "password", "11111111", "00000000",
    "123456789a", "987654321", "qwerty123", "1q2w3e4r", "11223344", "12341234",
    "admin1234", "internet", "wifi1234", "00112233", "88888888", "1234512345",
];
```

This list is tried first, before reading any SD card.
Each entry takes roughly the same wall-clock time as any other candidate: approximately 4096 HMAC-SHA1 calls for the PBKDF2 step.

### SD Wordlist

If the built-in list does not find a match, the caller can pass an `extra: Option<&[u8]>` byte slice — the content of a file loaded from the SD card.
The `wpa::crack_bytes` function streams through it line by line:

```rust
pub fn crack_bytes(hs: &Handshake, bytes: &[u8], mut tick: impl FnMut(u32) -> bool) -> Option<String> {
    let mut i = 0u32;
    for line in bytes.split(|&b| b == b'\n' || b == b'\r') {
        if line.len() < 8 || line.len() > 63 { continue; }
        i = i.wrapping_add(1);
        if !tick(i) { break; }
        if let Ok(s) = core::str::from_utf8(line) {
            if check_passphrase(hs, s) { return Some(s.into()); }
        }
    }
    None
}
```

The wordlist file is expected at `/WIFIPASS.TXT` on the SD card (loaded by the calling UI layer before being passed as `extra`).
Lines shorter than 8 or longer than 63 characters are silently skipped (WPA passphrase constraint).
Only the winning line is copied onto the heap (`s.into()`); all other line borrows are dropped.

The `tick(i)` closure allows the UI to repaint a progress counter and return `false` to abort.
When a candidate is found both in the crack loop and in `crack_bytes`, the same `tick` protocol applies so the user can interrupt a long run.

### Performance on the LX7

PBKDF2-HMAC-SHA1 with 4096 iterations was deliberately designed to be slow.
On the Xtensa LX7 at 240 MHz (the ESP32-S3 core clock in Echoputer):

- Each HMAC-SHA1 call involves two SHA-1 compressions, each of which runs 80 rounds over a 64-byte block.
- One PBKDF2 call = 4096 × 2 × 80 = 655 360 SHA-1 compression rounds.
- Each round is several 32-bit operations on the LX7's in-order pipeline.

Empirically this yields roughly **10–15 candidates per second** — consistent with the Evil-M5 project's documented ~13 pwd/s on the same silicon.
A 1 000 000-entry wordlist would take approximately 18–28 hours.
The built-in 18-entry list completes in under 2 seconds.

For large wordlists the hashcat `.22000` export and the [[Compute Offload Server]] provide GPU-backed acceleration (hashcat reports ~100 000–1 000 000 c/s on a mid-range GPU for mode 22000).

---

## The hashcat .22000 Format

hashcat [mode 22000](https://hashcat.net/wiki/doku.php?id=hashcat) unifies the former WPA/WPA2 modes 2500 and 16800 into a single text format.
Each line represents one crackable artifact.

**Type 02 (4-way EAPOL):**

```
WPA*02*<MIC>*<APMAC>*<STAMAC>*<ESSID>*<ANONCE>*<EAPOL>*<messagepair>
```

**Type 01 (PMKID):**

```
WPA*01*<PMKID>*<APMAC>*<STAMAC>*<ESSID>***
```

All multi-byte fields are lowercase hex-encoded.
The ESSID is hex-encoded (not quoted).
`messagepair` for a msg1+msg2 passive capture is `00`.

`wpa::to_hc22000` in `src/radio/wpa.rs` (lines 254–283) generates this line:

```rust
pub fn to_hc22000(hs: &Handshake) -> String {
    // PMKID line (type 01)
    if let Some(pmkid) = hs.pmkid {
        s.push_str("WPA*01*");
        hex_push(&mut s, &pmkid);
        // ... AP MAC, STA MAC, ESSID, three empty fields
        return s;
    }
    // 4-way line (type 02)
    s.push_str("WPA*02*");
    hex_push(&mut s, &hs.mic);
    // ... AP MAC, STA MAC, ESSID, ANonce, EAPOL, "00"
    s
}
```

The output string is stored in `HsOutcome.hc22000` and can be written to the SD card for later GPU cracking with:

```
hashcat -m 22000 capture.hc22000 wordlist.txt
```

---

## Capture Paths in mod.rs

Three distinct capture strategies are implemented in `src/radio/mod.rs`, each feeding the same `Handshake` + offline crack pipeline.

### Passive Sniff

`Radio::handshake_crack` → internal `capture_and_crack(mode="sniff")`.

1. WiFi is initialised in Station mode (no association).
2. `handshake_cb` is registered as the promiscuous RX callback via `i.sniffer.set_receive_cb(handshake_cb)`.
3. `set_promiscuous_mode(true)` enables raw frame delivery.
4. The channel is pinned to the target AP's channel **after** enabling promiscuous mode (enabling promiscuous can reset the channel to 1).
5. The callback runs on the WiFi task.
   For each received frame it calls `wpa::parse_eapol`; on success it records the ANonce (msg1/3) or the SNonce+MIC+EAPOL-frame (msg2) into the static `HS: HsCell`.
   Progress flags (`HS_M1`, `HS_M2`, `HS_PMKID`) are separate atomics so the main loop can poll progress without forming a reference into `HS` concurrently with the callback writer (which would be unsound aliasing).
6. The main loop waits for `HS_PMKID || (HS_M1 && HS_M2)` or a ~2 min timeout (600 × 200 ms ticks).
7. Promiscuous mode is disabled; a 30 ms drain wait lets any in-flight callback finish; then `*HS.0.get()` is read safely.
8. The assembled `Handshake` is cracked offline.

Note: raw deauth injection (`esp_wifi_80211_tx` with deauth subtype) is rejected by the ESP-IDF v5.5 blob (`InvalidArguments`), so the passive sniff truly passively waits.
The diagnostic gate `SNIFF_TARGET` (frames involving the target BSSID) lets a developer confirm the radio is parked on the right channel.

### Active PMKID Solicitation

`Radio::pmkid_active`.

Instead of waiting for a third-party client, the firmware associates to the target AP itself using a throwaway password (`"echoputer-pmkid"`).
The AP's response to any association attempt always includes EAPOL msg1 with the PMKID in the Key Data.
The sniffer captures this msg1 off-air while the managed connect runs concurrently via `embassy_futures::block_on(select(c.connect_async(), timeout))`.
The association fails (wrong password), but msg1 has already been received.
Up to 20 rounds of connect+disconnect are attempted.

```rust
let _ = embassy_futures::block_on(embassy_futures::select::select(
    c.connect_async(),
    Deadline { start: Instant::now(), dur: Duration::from_secs(3) },
));
let _ = embassy_futures::block_on(c.disconnect_async());
```

Field note: whether `set_promiscuous_mode(true)` and a managed `connect_async()` can run concurrently is blob-dependent and is the one hardware-gated unknown in this path.
If the blob serialises them, no msg1 is delivered to the sniffer callback during the connect window.

### Evil-Twin Half-Handshake

`Radio::run_evil_twin`.

The firmware brings up a **WPA2-Personal SoftAP** advertising the target SSID and channel with a throwaway password.
When a victim client connects to this rogue AP, it runs the 4-way handshake with its **real** passphrase (it believes it is talking to the legitimate AP).
The firmware captures the client's msg2 — which contains a MIC keyed to the real passphrase — and cracks it offline.

Because the evil twin generates its own EAPOL msg1 (with `EVIL_ANONCE = [0xA5; 32]`, a constant known to the firmware), it does not need to capture the AP's msg1 off-air.
The `inject: Some(EVIL_ANONCE)` parameter to `capture_and_crack` enables a different capture condition: only the client's msg2 is needed (not the air-captured ANonce).
The replay-counter filter (`WANT_REPLAY = INJECT_REPLAY = 1000`) ensures the captured msg2 answers the evil twin's own injected msg1, not a real AP's.

---

## Test Vectors and networktest

The `networktest` feature runs the full crypto stack on-device against published test vectors (no network required):

| Test | Source |
|------|--------|
| `sha1("abc")` | FIPS 180-4 |
| `sha1("")` | FIPS 180-4 |
| `hmac_sha1(0x0b*20, "Hi There")` | RFC 2202 §2 test case 1 |
| `pbkdf2 c=1` | RFC 6070 §2 test case 1 |
| `pbkdf2 c=4096` | RFC 6070 §2 test case 3 |
| `wpa_pmk("password", "IEEE")` | IEEE 802.11i Annex H.4 |
| EAPOL parse roundtrip (msg1+msg2) | Synthetic; verifies byte offsets + sort |
| Wordlist crack (`crack_bytes`) | Synthetic handshake |
| msg1 builder roundtrip | `wifi_frames::eapol_m1` |
| `.22000` export structure | 9 `*`-separated fields, correct lengths |
| PMKID parse/crack/export | Synthetic msg1 with RSN PMKID KDE |

The EAPOL roundtrip test is run in **both** MAC/nonce orderings (AP < STA and AP > STA) to exercise both branches of the `min/max` sort in `check_passphrase`.
A wrong sort would produce the correct PTK for one ordering and a wrong PTK for the other — a subtle bug that the dual-case test catches.

Run on device:

```
cargo build --features networktest --release
espflash flash target/xtensa-esp32s3-none-elf/release/cardputerfirmware
```

Expected serial output:

```
[*] WPA crypto: SHA1 + HMAC + PBKDF2 (no network)...
    wpa crypto: 11 pass, 0 fail
```

---

## References

- [IEEE 802.11i-2004](https://en.wikipedia.org/wiki/IEEE_802.11i-2004) — the standard defining WPA2, the 4-way handshake, PMK, PTK, PRF, and KCK/MIC computation
- [WPA2 — Wikipedia](https://en.wikipedia.org/wiki/WPA2)
- [IEEE 802.1X — Wikipedia](https://en.wikipedia.org/wiki/IEEE_802.1X) — the EAPOL transport standard
- [RFC 2104 — HMAC](https://www.rfc-editor.org/rfc/rfc2104) — the HMAC construction
- [RFC 2202 — HMAC-MD5/SHA1 test vectors](https://www.rfc-editor.org/rfc/rfc2202)
- [RFC 2898 — PKCS#5 / PBKDF2](https://www.rfc-editor.org/rfc/rfc2898)
- [RFC 8018 — PKCS#5 v2.1 (updated PBKDF2 spec)](https://www.rfc-editor.org/rfc/rfc8018)
- [RFC 6070 — PBKDF2 test vectors](https://www.rfc-editor.org/rfc/rfc6070)
- [FIPS PUB 180-4 — SHA-1/SHA-2](https://csrc.nist.gov/publications/detail/fips/180/4/final)
- [PMKID attack announcement — hashcat forum (2018)](https://hashcat.net/forum/thread-7717.html)
- [hashcat mode 22000 documentation](https://hashcat.net/wiki/doku.php?id=hashcat)
- [[Hacking Suite Overview]] — overall architecture of the security toolkit
- [[Evil Twin and Deauth]] — the rogue AP capture path
- [[WiFi Recon and Spam]] — scan, deauth detector, beacon spam, probe flood
- [[Compute Offload Server]] — GPU-backed `.22000` cracking for large wordlists
- [[Networking Internals]] — smoltcp stack, DHCP, raw socket management
