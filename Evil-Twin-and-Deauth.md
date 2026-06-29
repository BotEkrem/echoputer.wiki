# Evil Twin and Deauth

The Echoputer hacking suite contains two conceptually related but mechanically distinct attack
classes: **deauthentication flooding** (a Layer-2 denial-of-service against a target BSS) and
**evil-twin capture** (a rogue access point that lures clients into completing a WPA2 4-way
handshake whose MIC can be cracked offline). Both are implemented in
`src/radio/mod.rs`; the raw 802.11 frame builders live in `src/radio/wifi_frames.rs`.

---

## Deauthentication: Protocol, Exploit, and Limitations

### 802.11 Management Frames

The IEEE 802.11 standard ([IEEE Std 802.11-2020](https://standards.ieee.org/ieee/802.11/7028/))
defines three frame categories: management, control, and data. Management frames handle
station lifecycle — association, authentication, and, critically for this topic,
**deauthentication** and **disassociation**.

A deauthentication frame (management subtype 12, FC byte `0xC0`) tells a station that it is
no longer authenticated to the BSS; the station must re-authenticate before sending data.
A disassociation frame (subtype 10, FC byte `0xA0`) is weaker — the station remains
authenticated but must re-associate. Both carry a single 16-bit **reason code** in the body.

In the classic 802.11 security model, management frames carry **no authentication of their
own**. There is nothing cryptographic tying a deauth frame to the AP that purportedly sent it.
Any station that can transmit on the same channel can forge one.

### The Deauth Flood Attack

The [Wi-Fi deauthentication attack](https://en.wikipedia.org/wiki/Wi-Fi_deauthentication_attack)
exploits this by injecting a stream of deauth or disassociation frames spoofed from the
target AP's BSSID to the broadcast address `FF:FF:FF:FF:FF:FF`. Every associated client
receives the broadcast and tears down its link, producing a denial-of-service. Because
clients automatically re-associate, they must re-run the 4-way handshake — which is the
capture opportunity exploited by passive sniff tools (see [[WPA Cracking]]).

### Frame Structure (as built by `wifi_frames.rs`)

The `deauth` and `disassoc` builders in `src/radio/wifi_frames.rs` produce a minimal 26-byte
frame:

```
Offset  Len  Field
------  ---  -----
 0       1   FC byte 0    0xC0 (deauth) | 0xA0 (disassoc) — subtype in high nibble
 1       1   FC byte 1    0x00 — no flags (no To/FromDS, no protection, no retry)
 2       2   Duration     0x0000
 4       6   Address 1    Destination — BROADCAST (FF:FF:FF:FF:FF:FF) or unicast client
10       6   Address 2    Transmitter — spoofed BSSID of the target AP
16       6   Address 3    BSSID — same as Address 2
22       2   Seq Control  0x0000 (hardware rewrites on real TX)
24       2   Reason Code  little-endian 16-bit; firmware uses 7 ("class-3 frame from
                           nonassociated STA", the canonical deauth reason)
```

The radio appends a 4-byte FCS automatically; the builder's output is 26 bytes
(`DEAUTH_LEN = 26`).

### Deauth Flood: Blocked by Default, Unlockable via the `deauth` Feature

> **Honest disclosure.** In the **default build** the Deauth Flood tool **sends zero effective
> frames** on production hardware — the blob rejects them (explained below) and the Done screen
> says so. The opt-in **`deauth` feature** overrides the blob check so the frames transmit; this
> section documents both the restriction and the override.

The ESP32-S3 WiFi stack is provided as a closed binary blob (`esp-wifi` / `libphy.a` from
Espressif). Frame injection rides on `esp_wifi_80211_tx`, exposed in esp-radio 0.18 via
`Sniffer::send_raw_frame`. The blob enforces a **whitelist of injectable frame subtypes** and
rejects management deauth/disassociation frames with error code `0x102` (decimal 258),
which maps to `ESP_ERR_INVALID_ARG` (`InvalidArguments`).

```rust
// src/radio/mod.rs — Radio::deauth()
let n = wifi_frames::deauth(&mut buf, wifi_frames::BROADCAST, bssid, 7);
if ifs.sniffer.send_raw_frame(true, &buf[..n], true).is_ok() {
    sent += 1;
}
// send_raw_frame returns Err for subtype 0xC0 — `sent` stays 0.
```

The source comment reads: *"This IDF v5.5 blob rejects the deauth subtype
(esp_wifi_80211_tx returns InvalidArguments), so `sent` stays 0 on hardware."*

Non-QoS **data** frames (FC type `0x08`) are accepted. That is why `eapol_m1` — the injected
EAPOL msg1 used by the evil twin — is a data frame, not a management frame, and injection
succeeds.

### Unlocking deauth: the `deauth` feature

The blob's whitelist check lives in a single function, `ieee80211_raw_frame_sanity_check`,
inside `libnet80211.a` (object `ieee80211_output.o` — the same object that defines
`esp_wifi_80211_tx`). `esp_wifi_80211_tx` reaches it through a relocatable global symbol, so a
program can **override** it — the long-standing ESP32 technique used by
[ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder), Bruce, and the Arduino
Evil-Cardputer. Building with `--features deauth` compiles a strong Rust definition that
returns `0` (OK):

```rust
#[cfg(feature = "deauth")]
#[no_mangle]
pub extern "C" fn ieee80211_raw_frame_sanity_check(_typ: i32, _arg: i32, _len: i32) -> i32 { 0 }
```

Because the blob's symbol is itself *strong* (not weak) and shares an object file with
`esp_wifi_80211_tx` (which must be linked), a plain definition would be a duplicate-symbol
error; `build.rs` adds `-Wl,--allow-multiple-definition` under the feature so the linker keeps
the firmware's definition (seen first). With the override in place, `esp_wifi_80211_tx` accepts
subtype `0xC0`: the Deauth Flood tool transmits, and **Handshake Capture gains a deauth-assist**
— every ~3 s it broadcasts a deauth from the target BSSID to knock clients off, so they
re-associate and the 4-way is captured immediately instead of after a wait of up to two minutes
for a natural re-association. The feature is off by default; the default build keeps the honest
"deauth blocked" behaviour, and the deauth-assist code is a harmless no-op there (the rejected
`send_raw_frame` simply returns `Err`).

### 802.11w / Protected Management Frames (PMF)

Even with the `deauth` override, modern deployments defend against deauth floods with
[802.11w Protected Management Frames](https://en.wikipedia.org/wiki/IEEE_802.11w-2009).
Standardised in 2009 and folded into IEEE 802.11-2012, PMF adds cryptographic integrity to
unicast management frames (deauth, disassoc, action) using the same PTK that protects data
traffic. Broadcast deauth is protected via the **Broadcast/Multicast Integrity Protocol (BIP)**
with a group MIC called MMIE.

WPA3 mandates PMF as required. WPA2 exposes PMF capability in bits 6–7 of the RSN
Capabilities field: bit 7 = "PMF capable" (optional); bit 6 = "PMF required". When PMF is
active, a forged deauth is dropped at the receiver silently — it fails the MIC check.
Networks advertising `PMF=Required` in their RSN IE are fully immune to this class of attack.

Detection of deauth floods is available in Echoputer's **Deauth Detector** tool, which runs
a promiscuous scan across channels 1–13 and counts FC bytes `0xC0` and `0xA0` via
`detector_cb` in `src/radio/mod.rs`.

---

## Evil Twin: Rogue AP Capture

### Concept

An [evil-twin attack](https://en.wikipedia.org/wiki/Evil_twin_(wireless_networks)) stands up
a rogue access point advertising the same SSID as a legitimate network. Clients configured to
auto-join that SSID may associate with the attacker's AP — especially if the rogue signal is
stronger, or if the legitimate AP has been silenced. The rogue AP's goal is narrow:
**force the client through the WPA2 4-way handshake** so its EAPOL msg2 — which contains a
MIC derived from the real passphrase — is captured and cracked offline.

### The WPA2 4-Way Handshake

WPA2-Personal uses PBKDF2-HMAC-SHA1 to derive a 256-bit **Pairwise Master Key (PMK)** from
the passphrase and SSID ([IEEE 802.11i-2004, §8.5.1.3](https://standards.ieee.org/ieee/802.11i/3127/);
test vectors per [RFC 6070](https://www.rfc-editor.org/rfc/rfc6070)):

```
PMK = PBKDF2-HMAC-SHA1(passphrase, ssid, iterations=4096, dkLen=32)
```

Neither side transmits the PMK. Instead they negotiate a per-session **Pairwise Transient Key
(PTK)** via the [4-way handshake](https://en.wikipedia.org/wiki/IEEE_802.11i-2004#The_four-way_handshake):

| Msg | Direction | Key Material | Purpose |
|-----|-----------|--------------|---------|
| 1   | AP → STA  | ANonce       | AP sends its random nonce; no MIC |
| 2   | STA → AP  | SNonce + MIC | STA generates SNonce, derives PTK, sends MIC of this frame |
| 3   | AP → STA  | GTK + MIC    | AP confirms PTK, sends Group Transient Key |
| 4   | STA → AP  | MIC only     | STA acknowledges; session keys now active |

The PTK is derived via PRF-512 (iterative HMAC-SHA1) over the PMK, both MACs, and both
nonces:

```
PTK = PRF-512(PMK, "Pairwise key expansion",
              min(AA,SA) || max(AA,SA) ||
              min(ANonce,SNonce) || max(ANonce,SNonce))
```

The implementation lives in `wpa::prf512` (`src/radio/wpa.rs`). The first 16 bytes of the
PTK form the **Key Confirmation Key (KCK)**. The msg2 MIC is:

```
MIC = HMAC-SHA1(KCK, EAPOL-msg2-frame-with-MIC-field-zeroed)[0..16]
```

An attacker who captures the ANonce, SNonce, both MACs, and the MIC-zeroed msg2 EAPOL frame
has everything needed to test passphrases **offline**: pick a candidate → derive PMK → derive
PTK → compute MIC → compare. This is exactly what `wpa::check_passphrase` does.

### The Self-TX / ANonce-Invisible Problem

Running a rogue AP and a promiscuous sniffer on the same radio exposes a fundamental
constraint: **the device cannot sniff its own transmissions**. The blob's promiscuous mode
delivers frames received over the air; frames the local radio sends are not looped back into
the RX path.

When the rogue AP sends EAPOL msg1 to a connecting client, `handshake_cb` never sees it.
Without msg1, the ANonce is unknown. Without the ANonce, the PTK cannot be derived even if
msg2 is captured — the crack cannot proceed. The firmware resolves this with the
**msg1 injection fix**.

### The Msg1 Injection Fix

Instead of relying on the blob to deliver the AP's own msg1, the firmware **injects a
synthetic EAPOL msg1 carrying a known ANonce** at each connected client. The client — believing
it is talking to the real AP — derives its PTK using the injected ANonce and sends msg2 whose
MIC is keyed to an ANonce **the firmware already knows**:

```rust
// src/radio/mod.rs — constants
const EVIL_ANONCE: [u8; 32] = [0xA5; 32];   // fixed, known to the cracker
const INJECT_REPLAY: u32 = 1000;             // high counter: above the AP's organic ~1

// In capture_and_crack() evil-twin branch:
if let Some(anonce) = inject {
    if HS_CLIENT_RDY.load(Ordering::Relaxed) {
        let client = [ /* reconstructed from HS_CLIENT_HI / _LO atomics */ ];
        let n = wifi_frames::eapol_m1(&mut m1buf, client, bssid, &anonce, INJECT_REPLAY as u64);
        let _ = i.sniffer.send_raw_frame(false, &m1buf[..n], true);
    }
}
```

The injected frame is a **non-QoS data frame** (FC `0x0802`, FromDS) carrying LLC/SNAP +
EAPOL ethertype `0x888E` — a subtype accepted by `esp_wifi_80211_tx`, unlike management
deauth. Built by `wifi_frames::eapol_m1`:

```
Offset  Len  Field
------  ---  -----
 0       2   FC 0x0802 — data, FromDS
 2       2   Duration 0x0000
 4       6   Address 1 — client (DA)
10       6   Address 2 — rogue AP (BSSID/SA)
16       6   Address 3 — rogue AP
22       2   Seq Control
24       8   LLC/SNAP + EAPOL ethertype: AA AA 03 00 00 00 88 8E
32       1   802.1X version 0x02
33       1   802.1X type 0x03 (EAPOL-Key)
34       2   Body length 95
36       1   Descriptor type 0x02 (RSN)
37       2   Key Info 0x008A — ver2 | Pairwise | ACK (msg1 flags, no MIC)
39       2   Key Length 0x0010 (16)
41       8   Replay Counter = INJECT_REPLAY (1000) big-endian
49      32   Key Nonce = EVIL_ANONCE (0xA5 × 32)
81      16   Key IV — zeroed
97       8   Key RSC — zeroed
105      8   Reserved — zeroed
113     16   Key MIC — zeroed (msg1 carries no MIC)
129      2   Key Data Length 0x0000
```

The replay counter is set to `1000`, well above any organic AP replay counter (~1), so the
client's RSN supplicant accepts the injected msg1 as the most-recent offer from the AP.

### Capturing Only the Right Msg2

The firmware sets `WANT_REPLAY = INJECT_REPLAY` before enabling the sniffer.
`handshake_cb` filters msg2 frames by their echoed replay counter:

```rust
// src/radio/mod.rs — handshake_cb, msg2 branch
let want = WANT_REPLAY.load(Ordering::Relaxed);
if want == 0 || (k.replay as u32) == want {
    // this msg2 echoes our injected msg1 — accept it
    st.snonce = k.nonce;
    st.mic    = k.mic;
    // copy EAPOL frame, zero MIC field at bytes 81..97
    st.have_m2 = true;
    HS_M2.store(true, Ordering::Relaxed);
}
```

A msg2 answering an organic AP msg1 (replay counter ~1) is discarded. In passive sniff mode
(`WANT_REPLAY = 0`), any msg2 from the target BSS is accepted and the ANonce comes from the
captured msg1.

### Rogue AP Setup

`Radio::run_evil_twin` brings up a **WPA2-Personal softAP** via
`esp_radio::wifi::ap::AccessPointConfig` with a throwaway password. The password is
irrelevant — the firmware never verifies the client's credentials:

```rust
let ap_cfg = AccessPointConfig::default()
    .with_ssid(ssid)
    .with_channel(channel)
    .with_auth_method(AuthenticationMethod::Wpa2Personal)
    .with_password(throwaway.into())   // irrelevant — only msg2 MIC is needed
    .with_max_connections(4u16);
```

After the AP is up, `run_evil_twin` calls `capture_and_crack` with the rogue AP's own BSSID
as the target and `inject = Some(EVIL_ANONCE)`. Because the evil-twin supplies the ANonce,
`capture_and_crack` exits on `HS_M2` alone — no msg1 from the air is required:

```rust
let got = if inject.is_some() {
    HS_M2.load(Ordering::Relaxed)          // msg2 alone is sufficient
} else {
    HS_PMKID.load(Ordering::Relaxed)
        || (HS_M1.load(Ordering::Relaxed) && HS_M2.load(Ordering::Relaxed))
};
```

### Client Discovery via the Sniffer

The firmware discovers which client to inject msg1 at by watching every frame whose Address 1
matches the rogue BSSID. A frame from a non-BSSID source stores the client MAC in two atomics
to avoid aliasing the callback's mutable borrow of `HS`:

```rust
// src/radio/mod.rs — handshake_cb
if (d[0] & 0x0C) != 0x04 && d[4..10] == target && d[10..16] != target {
    let c = &d[10..16]; // Address 2 = client
    HS_CLIENT_HI.store(((c[0] as u32) << 8) | c[1] as u32, Ordering::Relaxed);
    HS_CLIENT_LO.store( /* c[2..6] packed */ ,              Ordering::Relaxed);
    HS_CLIENT_RDY.store(true, Ordering::Relaxed);
}
```

Two `u32` atomics + a ready flag avoid forming a reference into `HS` while the callback may
be writing it concurrently on the WiFi task — forming such a reference would be undefined
behaviour under `-O3`/LTO.

### Offline Crack

Once `have_m2` is true, `capture_and_crack` assembles a `wpa::Handshake` struct. For the
evil-twin path, the ANonce is the `EVIL_ANONCE` the firmware injected:

```rust
hs.anonce = inject.unwrap_or(snap.anonce); // evil-twin: EVIL_ANONCE
hs.snonce = snap.snonce;
hs.mic    = snap.mic;
// hs.eapol[] = msg2 frame with MIC field zeroed at bytes 81..97
```

Candidate passphrases are tested via `wpa::check_passphrase`:

1. Derive PMK: `PBKDF2-HMAC-SHA1(candidate, ssid, 4096, 32)`
2. Derive PTK: `PRF-512(PMK, "Pairwise key expansion", B)` where B is the lexicographic concatenation of the two MACs and two nonces.
3. KCK = `PTK[0..16]`
4. Compute MIC: `HMAC-SHA1(KCK, eapol_zeroed)[0..16]`
5. Compare to `snap.mic` — a match confirms the passphrase.

The built-in `WIFI_PASSWORDS` list (18 common weak passwords) is tried first. An optional SD
wordlist (`extra: Option<&[u8]>`) is streamed line-by-line via `wpa::crack_bytes`. If no
match is found on-device, the handshake is exported as a hashcat **WPA mode 22000**
(`.hc22000`) line via `wpa::to_hc22000` for offload — see [[Compute Offload Server]].

### EAPOL Parse Path (`wpa::parse_eapol`)

`parse_eapol` in `src/radio/wpa.rs` locates the EAPOL frame body by scanning for the
LLC/SNAP shim (`AA AA 03 ... 88 8E`) starting at byte 24:

```
EAPOL-Key body offsets (from body start = after the 802.1X 4-byte header):
  0   descriptor type (0x02 = RSN)
  1   key info high byte
  2   key info low byte  — ver (bits 2:0), Pairwise (3), ACK (7), MIC (8), Secure (9)
  3   key length (2)
  5   replay counter (8)
 13   key nonce (32)      — ANonce in msg1/3, SNonce in msg2/4
 45   key IV (16)
 61   key RSC (8)
 69   reserved (8)
 77   key MIC (16)        — captured as `mic`; zeroed at frame offset 81..97 for verify
 93   key data length (2)
 95   key data (variable) — RSN KDEs; msg1 may carry PMKID KDE (DD 14 00-0F-AC 04 <16B>)
```

Message number is inferred from the key-info bit pattern:

| ACK | MIC | Secure | Msg |
|-----|-----|--------|-----|
|  1  |  0  |  any   |  1  |
|  0  |  1  |  0     |  2  |
|  1  |  1  |  any   |  3  |
|  0  |  1  |  1     |  4  |

The MIC field at body offset 77–93 (frame offset 81–97) is **zeroed in the stored copy** so
that `check_passphrase` can recompute it directly against the correct value.

### Capture Diagnostics

Five atomic counters provide capture telemetry on the serial console (controlled by
`HS_DIAG: bool = false` — flip to `true` for bring-up):

| Atomic | Meaning | If stuck at 0 |
|--------|---------|---------------|
| `SNIFF_TOTAL` | Every promiscuous frame delivered by the blob | Promiscuous mode not delivering at all |
| `SNIFF_DATA` | 802.11 data frames (type bits `0b10`) | Only management frames arriving; no EAPOL possible |
| `SNIFF_TARGET` | Frames involving the target BSSID in any address field | Radio on wrong channel |
| `SNIFF_EAPOL_ETH` | Frames with LLC/SNAP + ethertype `0x888E` (loose pre-parse) | No EAPOL on this channel |
| `EAPOL_COUNT` | Frames accepted by `parse_eapol` matched to the target | `parse_eapol` rejecting real frames; check `DBG_FRAME` |

`DBG_FRAME` (a static 80-byte cell) holds the raw bytes of the first EAPOL-ethertype frame
seen, for offline inspection when `SNIFF_EAPOL_ETH` climbs while `EAPOL_COUNT` stays zero.

---

## Passive Sniff vs Evil Twin: Comparison

| Aspect | Passive Sniff | Evil Twin |
|--------|--------------|-----------|
| Deauth to force reconnect? | Nominally yes; blob rejects deauth TX so waits for organic reconnect | Not needed — client associates to our AP |
| ANonce source | Captured off-air from target AP's msg1 | `EVIL_ANONCE` (known constant) injected by firmware |
| Msgs needed | msg1 **and** msg2 from target BSS (or PMKID from msg1) | msg2 only — injected msg1 supplies the ANonce |
| Client must reconnect to real AP? | Yes | No — client joins our rogue AP |
| 5 GHz capable target | Sniffer stays on 2.4 GHz; misses 5 GHz associations | Forces client to our 2.4 GHz AP — bypasses band |
| Teardown on exit | No AP to tear down | `deinit_wifi()` called in `run_evil_twin` |

---

## Related Pages

- [[WPA Cracking]] — offline PBKDF2 crack, PMKID clientless capture, hashcat `.22000` export
- [[WiFi Recon and Spam]] — beacon spam, probe flood, deauth detector
- [[Compute Offload Server]] — sending the `.22000` line to a server-side hashcat instance
- [[Hacking Suite Overview]] — tool launcher, labelled tool categories, lab scenario
- [[Networking Internals]] — smoltcp stack, DHCP, raw frame injection constraints
- [[Camera Tools]] — Camera Finder, default-cred ladder, PTZ control

---

## References

1. [IEEE Std 802.11-2020](https://standards.ieee.org/ieee/802.11/7028/) — Base 802.11 standard; management frame subtypes §9.3.3
2. [IEEE 802.11i-2004](https://standards.ieee.org/ieee/802.11i/3127/) — RSN amendment; 4-way handshake §8.5; PTK derivation §8.5.1; PBKDF2-based PSK §H.4
3. [IEEE 802.11w-2009](https://standards.ieee.org/ieee/802.11w/3633/) — Protected Management Frames; incorporated into 802.11-2012
4. [Wikipedia — Wi-Fi deauthentication attack](https://en.wikipedia.org/wiki/Wi-Fi_deauthentication_attack)
5. [Wikipedia — IEEE 802.11w-2009](https://en.wikipedia.org/wiki/IEEE_802.11w-2009) — PMF overview and BIP
6. [Wikipedia — Evil twin (wireless networks)](https://en.wikipedia.org/wiki/Evil_twin_(wireless_networks))
7. [Wikipedia — IEEE 802.11i-2004: The four-way handshake](https://en.wikipedia.org/wiki/IEEE_802.11i-2004#The_four-way_handshake)
8. [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) — HMAC: Keyed-Hashing for Message Authentication
9. [RFC 6070](https://www.rfc-editor.org/rfc/rfc6070) — PKCS#5 PBKDF2 test vectors (used by `wpa::networktest`)
10. [RFC 4764](https://www.rfc-editor.org/rfc/rfc4764) — The EAP-PSK Protocol
11. [Espressif ESP-IDF `esp_wifi_80211_tx`](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/network/esp_wifi.html) — raw frame injection API; subtype whitelist behaviour
12. [hashcat WPA mode 22000 specification](https://hashcat.net/wiki/doku.php?id=hashcat) — `.hc22000` line format

---

**Design notes on the rendered page:** Dark terminal palette (`#0f1117` base, `#4c9eff` spectrum-blue accent, `#e05c5c` warning red for the honest deauth disclosure). Sticky sidebar nav with scroll-tracking active state. Byte-layout tables use a monospace variant with a darker background to visually separate them from prose tables. No decorative elements — the structure is pure information hierarchy. The warning callout for the non-functional deauth tool is placed immediately after the frame-structure section so a reader cannot miss it.
