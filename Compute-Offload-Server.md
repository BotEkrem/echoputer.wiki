# Compute Offload Server

The Compute Offload Server is the PC-side companion to Echoputer's WPA cracking pipeline. It exists because the ESP32-S3's Xtensa LX7 cores can evaluate only a handful of PBKDF2-HMAC-SHA1 guesses per second, while a desktop CPU or GPU can test millions. After an on-device crack attempt exhausts the firmware's small SD wordlist, the device can associate with a configured uplink WiFi network, sign and POST the captured handshake to this HTTP service, and receive the recovered passphrase in the response body.

See also: [[WPA Cracking]], [[Networking Internals]], [[Hacking Suite Overview]]

---

## Why offload is necessary: PBKDF2 and the LX7 speed wall

### WPA2 key derivation

WPA2 derives the Pairwise Master Key (PMK) from the passphrase via [PBKDF2](https://www.rfc-editor.org/rfc/rfc8018) (Password-Based Key Derivation Function 2, [RFC 8018](https://www.rfc-editor.org/rfc/rfc8018), formerly [RFC 2898](https://www.rfc-editor.org/rfc/rfc2898)):

```
PMK = PBKDF2(HMAC-SHA1, passphrase, SSID, 4096, 32)
```

`4096` is the mandatory iteration count mandated by [IEEE 802.11-2020](https://ieeexplore.ieee.org/document/9363693). Each candidate password therefore requires 4096 HMAC-SHA1 evaluations, each of which internally runs two SHA-1 block-compress passes. SHA-1 compresses a 64-byte block in roughly 80 rounds of 32-bit arithmetic. On the LX7 at 240 MHz, without hardware acceleration for SHA-1 or HMAC, this bottoms out at a few guesses per second — insufficient for any realistic dictionary. For the 4-way handshake capture format (`.22000`, hashcat mode 22000), the full verification also requires constructing the PTK from the PMK via a PRF-384 expansion and checking the MIC, adding further overhead per candidate.

The [hashcat](https://hashcat.net/hashcat/) tool, running on a desktop GPU, evaluates WPA2 at hundreds of thousands to tens of millions of guesses per second by parallelising the PBKDF2 computation across thousands of shader cores. On a mid-range CPU without a GPU, hashcat still achieves tens of thousands of guesses per second via SIMD and multi-threading — still three to four orders of magnitude faster than the LX7.

### The tiered crack architecture

Echoputer's cracking pipeline has three tiers:

| Tier | Location | Tool | Speed |
|------|----------|------|-------|
| 1 | On-device | Firmware PBKDF2 check (a few candidates) | ~5 guesses/s |
| 2 | SD wordlist | On-device walk of `WORDLIST.TXT` | ~5 guesses/s, file-limited |
| 3 | Offload server | `crack-server` wrapping `hashcat` | 10k–10M guesses/s |

Tier 3 is what this page documents. The other two tiers are covered in [[WPA Cracking]].

---

## The .22000 capture format

Hashcat mode 22000 ([hc22000](https://hashcat.net/forum/thread-10253.html)) is a unified capture format that encodes either a full WPA2 4-way handshake (message type `WPA*02*`) or a PMKID (message type `WPA*01*`) as a single ASCII line. The firmware writes this to `HS22000.TXT` on the SD card after a successful passive capture or PMKID association, and posts the same line to the offload server.

```
# 4-way handshake line
WPA*02*<mic>*<ap_mac>*<sta_mac>*<essid_hex>*<anonce>*<eapol_hex>*00

# PMKID line
WPA*01*<pmkid>*<ap_mac>*<sta_mac>*<essid_hex>***
```

All fields are lowercase hex. The `essid_hex` field is the SSID bytes hex-encoded — the server logs it as-is for identification. Because the line is pure ASCII and under 1 KB, it fits comfortably in the firmware's 1024-byte `build_post` request buffer (`src/radio/http.rs`).

---

## Device-side flow

The offload client lives in `src/radio/offload.rs`. Its public entry point is:

```rust
pub fn submit(
    iface_sta: WifiIface<'static>,
    mac: [u8; 6],
    server: Ipv4Address,
    port: u16,
    body: &str,
    psk: Option<&str>,
    mut tick: impl FnMut(&OffloadResult) -> bool,
) -> OffloadResult
```

The caller (the WPA Cracking app) has already associated the STA radio with the configured uplink WiFi SSID. `submit` owns the DHCP negotiation and the single HTTP transaction. It never touches DNS — the server host must be a dotted IPv4 address, parsed by:

```rust
pub fn parse_ipv4(s: &str) -> Option<Ipv4Address>
```

This restriction is intentional: the firmware has no DNS resolver, and requiring a dotted IP avoids any dependency on a potentially absent or compromised resolver on the lab LAN.

### Phase 1: DHCP lease (up to 12 s)

`submit` creates a fresh smoltcp `Interface` and `SocketSet` using the associated `WifiIface`, adds a `dhcpv4::Socket`, and polls the interface in a loop. When the DHCP socket fires a `dhcpv4::Event::Configured` event, the firmware installs the offered address and default route:

```rust
iface.update_ip_addrs(|a| {
    a.clear();
    let _ = a.push(IpCidr::Ipv4(c.address));
});
if let Some(r) = c.router {
    let _ = iface.routes_mut().add_default_ipv4_route(r);
}
```

The lease wait is hard-capped at 12 seconds. If no lease arrives, `OffloadResult::phase` is set to `"no lease"` and the function returns immediately. The caller's `tick` closure is invoked on every poll iteration; returning `false` from it aborts the entire operation and sets `phase = "aborted"`.

### Phase 2: POST /crack (up to 90 s)

Once the IP is configured, `submit` adds a `tcp::Socket` to the same socket set and delegates to `radio::http::post_body`. The smoltcp TCP socket is given:

- RX buffer: 512 bytes (enough for the response headers + passphrase)
- TX buffer: 2048 bytes (enough for the POST request with the HMAC header)

`post_body` calls the internal `build_post` function, which assembles the full HTTP/1.0 POST into a 1024-byte stack buffer:

```rust
fn build_post<'a>(buf: &'a mut [u8], path: &str, ip: Ipv4Address, body: &str, key: Option<&str>) -> &'a [u8]
```

If `key` is `Some(psk)`, the request signature is computed and injected as a header before the body is written. If the assembled request does not fit the 1024-byte buffer (the `Buf` writer sets `overflow = true`), `build_post` returns an empty slice and `post_body` returns `(0, None)` immediately — the server never receives a truncated or mis-framed request.

The server may take an arbitrarily long time to run hashcat synchronously before replying. The response read loop waits up to 90 seconds, calling `tick()` on each poll to allow the UI to repaint and the user to abort.

### OffloadResult

```rust
pub struct OffloadResult {
    pub phase: &'static str,   // "dhcp" | "no lease" | "aborted" | "post" | "done" | "no reply"
    pub got_ip: bool,
    pub ip: [u8; 4],
    pub status: u16,           // HTTP status (0 = no reply / aborted / request too big)
    pub recovered: Option<String>,
}
```

A `200` with a non-empty body means the server cracked the passphrase. A `200` with an empty body means the passphrase was not in the wordlist. `403` means the HMAC signature was rejected. `503` means the server is busy with another crack (the concurrency cap is 2 simultaneous hashcat processes).

---

## Request authentication: HMAC-SHA256 and the X-Offload-Sig header

The shared secret (PSK) must never appear in clear text on the wire, since the transport is plain HTTP with no TLS. The firmware authenticates each POST using a message authentication code:

```
X-Offload-Sig: HMAC-SHA256(PSK, body)
```

where the value is a 64-character lowercase hexadecimal string.

### Why this protects the PSK

[HMAC](https://www.rfc-editor.org/rfc/rfc2104) ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)) is a construction that derives a MAC from a hash function and a secret key, defined as:

```
HMAC(K, m) = H( (K ⊕ opad) || H( (K ⊕ ipad) || m ) )
```

where `ipad = 0x36 repeated` and `opad = 0x5c repeated`. An adversary who captures the request sees only `H(...)` — a one-way image of the PSK. They cannot reverse the hash to recover the key, and they cannot forge a valid signature for a different body without knowing the key (existential unforgeability under chosen-message attack, assuming SHA-256 is a secure PRF). A captured `(body, HMAC)` pair is valid only for that exact body — replay on a different `.22000` line is blocked.

The server rejects any request that carries a missing or incorrect `X-Offload-Sig` with HTTP 403. The comparison is constant-time (`ct_eq` in `main.rs`) to prevent timing side-channels from leaking the expected length or a correct prefix.

### SHA-256 implementation

Both the firmware (`src/radio/sha256.rs`) and the server (`offload/crack-server/src/main.rs`) contain byte-identical hand-written SHA-256 and HMAC-SHA256 implementations in Rust with no external crates. The firmware version is `no_std` (using `alloc`); the server version uses `std`. They are identical in logic and constants.

[SHA-256](https://csrc.nist.gov/publications/detail/fips/180/4/final) is specified in [FIPS 180-4](https://csrc.nist.gov/publications/detail/fips/180/4/final) (Secure Hash Standard). It operates on 512-bit (64-byte) message blocks, maintains eight 32-bit working variables (`a`–`h`), and applies 64 rounds of a compression function using a schedule of 64 round constants `K[0..63]` derived from the fractional parts of the cube roots of the first 64 primes.

The implementation in `sha256.rs` follows the standard directly. The initial hash values (the fractional parts of the square roots of the first 8 primes):

```rust
let mut h: [u32; 8] = [
    0x6a09e667, 0xbb67ae85, 0x3c6ef372, 0xa54ff53a,
    0x510e527f, 0x9b05688c, 0x1f83d9ab, 0x5be0cd19,
];
```

Message padding appends a `0x80` byte, zero-padding to 56 bytes mod 64, then the 64-bit big-endian message bit-length. The message schedule extends the 16 initial 32-bit words to 64 using the σ0 and σ1 functions:

```rust
let s0 = w[i-15].rotate_right(7) ^ w[i-15].rotate_right(18) ^ (w[i-15] >> 3);
let s1 = w[i-2].rotate_right(17) ^ w[i-2].rotate_right(19) ^ (w[i-2] >> 10);
w[i] = w[i-16].wrapping_add(s0).wrapping_add(w[i-7]).wrapping_add(s1);
```

The compression function uses the Σ0, Σ1, Ch (choice), and Maj (majority) auxiliary functions per FIPS 180-4 §4.1.2.

### HMAC-SHA256 implementation

`hmac_sha256` in `sha256.rs` implements [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) verbatim:

```rust
pub fn hmac_sha256(key: &[u8], msg: &[u8]) -> [u8; 32] {
    let mut k = [0u8; 64];
    if key.len() > 64 {
        k[..32].copy_from_slice(&sha256(key)); // pre-hash long keys per RFC 2104 §2
    } else {
        k[..key.len()].copy_from_slice(key);
    }
    let mut ipad = [0x36u8; 64];
    let mut opad = [0x5cu8; 64];
    for i in 0..64 { ipad[i] ^= k[i]; opad[i] ^= k[i]; }
    let ih = sha256(&[&ipad[..], msg].concat());
    sha256(&[&opad[..], &ih[..]].concat())
}
```

Keys shorter than the block size (64 bytes) are zero-padded. Keys longer than 64 bytes are first hashed to 32 bytes and then zero-padded — the path taken for a PSK longer than 64 characters.

`hmac_sha256_hex` serialises the 32-byte MAC as 64 lowercase hex characters using a lookup table, producing exactly the string that goes into the `X-Offload-Sig` header.

### Test vector anchoring

Both implementations are validated against published reference vectors:

| Test | Source | Input | Expected digest |
|------|--------|-------|-----------------|
| `sha256(b"abc")` | NIST FIPS 180-4 | `"abc"` | `ba7816bf…015ad` |
| `sha256(b"")` | NIST FIPS 180-4 | empty | `e3b0c442…b855` |
| `hmac(0x0b×20, "Hi There")` | [RFC 4231](https://www.rfc-editor.org/rfc/rfc4231) TC1 | — | `b0344c61…cff7` |
| `hmac("Jefe", "what do ya want for nothing?")` | [RFC 4231](https://www.rfc-editor.org/rfc/rfc4231) TC2 | — | `5bdcc146…3843` |
| `hmac(0xaa×131, long data)` | [RFC 4231](https://www.rfc-editor.org/rfc/rfc4231) TC7 | — | `60e43159…f54` |
| `hmac_hex("sekret", "WPA*02*ab")` | Cross-check | — | `9ad9f3d9…01d` |

The cross-check vector is anchored across three independent implementations:
1. **Firmware** `networktest` build (on-device, `src/radio/sha256.rs::networktest`)
2. **Server** `cargo test` (`offload/crack-server/src/main.rs::tests::hmac_hex_matches_firmware_shape`)
3. **OpenSSL** command line: `printf '%s' 'WPA*02*ab' | openssl dgst -sha256 -hmac 'sekret'`

All three must produce `9ad9f3d9c28b43a2dfb4cb03c7ee98d469df879ed0e5bb6b9de399218310f01d`. The firmware `networktest` build asserts this at boot; the server has it as a `#[test]`. If the device and server ever diverge on a signature, the root cause is detectable by running this vector against both sides independently.

---

## The crack-server: design and implementation

`offload/crack-server/src/main.rs` is a single-file, std-only Rust HTTP server with no external crate dependencies (`Cargo.toml` has only `[package]` — the SHA-256 and HMAC implementations are inlined verbatim from the firmware). It wraps `hashcat` as a subprocess.

### Startup and binding

```
Usage:  crack-server [WORDLIST] [PORT]   (defaults: rockyou.txt, 8080)
Env:    OFFLOAD_KEY=<psk>  BIND=0.0.0.0
```

The server enforces a hard binding policy based on whether a PSK is configured:

```rust
let bind = match &key {
    None    => "127.0.0.1".to_string(),
    Some(_) => std::env::var("BIND").unwrap_or_else(|_| "0.0.0.0".into()),
};
```

Without a PSK the server refuses to bind to anything but loopback. This ensures that a default deployment or a misconfiguration can never accidentally expose an unauthenticated cracker to the network. Setting `OFFLOAD_KEY` explicitly opts the operator in to LAN exposure and simultaneously mandates signature verification on every request.

### Per-connection handling

Each accepted TCP connection is dispatched to a `std::thread::spawn` thread. The handler function `handle` proceeds through these steps in order:

**1. Read timeout.** `set_read_timeout(10 s)` is applied before any I/O. This bounds thread lifetime against slow-loris-style connections that trickle bytes indefinitely.

**2. Header framing check.** The server reads until `\r\n\r\n` and rejects:
- A `Content-Length` header appearing more than once (HTTP request-smuggling vector)
- An `X-Offload-Sig` header appearing more than once (signature-duplication injection)
- Any `Transfer-Encoding` header (chunked encoding would complicate body-length determination)

```rust
if header_count(&head, "content-length") > 1
    || header_count(&head, "x-offload-sig") > 1
    || header_value(&head, "transfer-encoding").is_some()
{
    return respond(s, 400, b"bad framing\n");
}
```

**3. Body size cap.** `Content-Length` values over 64 KB are rejected immediately. A real `.22000` line is under 1 KB; a 64 KB body is already an anomaly.

**4. Body is read before auth is checked.** The HMAC is computed over the full body bytes, so the body must be fully buffered before `hmac_sha256_hex` is called. The server reads exactly `Content-Length` bytes after the header boundary, rejecting truncated bodies.

**5. Signature verification (when PSK is set).**

```rust
let expect = hmac_sha256_hex(want.as_bytes(), body_bytes);
if !ct_eq(got.as_bytes(), expect.as_bytes()) {
    return respond(s, 403, b"forbidden\n");
}
```

The constant-time comparison `ct_eq` XORs all byte pairs and tests for zero, preventing timing oracles that would otherwise reveal how many bytes of the submitted signature matched the expected value.

**6. Concurrency cap.**

```rust
static ACTIVE: AtomicUsize = AtomicUsize::new(0);
const MAX_CONCURRENT: usize = 2;
```

An atomic counter caps simultaneous hashcat invocations at 2. Excess requests receive `503 Service Unavailable` immediately. The counter is decremented via a RAII `Guard` struct that implements `Drop`, so a panic or early return from `handle` cannot leak the counter.

**7. Hashcat invocation.**

```rust
fn crack(line: &str, wordlist: &str) -> String {
    let dir = std::env::temp_dir().join(format!("ecp-{}-{:?}", std::process::id(), std::thread::current().id()));
    std::fs::create_dir_all(&dir)?;
    let hashfile = dir.join("hs.22000");
    let potfile  = dir.join("out.pot");

    std::fs::write(&hashfile, format!("{line}\n"))?;
    let _ = Command::new("hashcat")
        .args(["-m", "22000", &hf, wordlist, "--quiet", "--potfile-path", &pot])
        .output()?;
    let shown = Command::new("hashcat")
        .args(["-m", "22000", &hf, "--show", "--quiet", "--potfile-path", &pot])
        .output()?;
    // parse passphrase from the last ':'-delimited field
    ...
}
```

Each crack runs in a private temp directory so that multiple concurrent jobs have isolated hash files and potfiles. The two-pass approach (crack then `--show`) is the standard hashcat idiom for extracting the result from a potfile. The temp directory is removed after each run. The passphrase is extracted from the last `:` field in the `--show` output.

**8. Response.** `200 OK` with the passphrase as a plain-text body (empty body = not found). The connection is always `Connection: close`.

### GET /

A plain GET to any path returns:

```
200 OK
echoputer crack-offload server: POST a .22000 line to /crack
```

This allows easy smoke-testing with a browser or `curl` to confirm the server is running.

---

## Wire format: complete HTTP exchange

The request assembled by `build_post` in `src/radio/http.rs`:

```
POST /crack HTTP/1.0\r\n
Host: 192.168.1.50\r\n
User-Agent: echoputer\r\n
X-Offload-Sig: 9ad9f3d9c28b43a2dfb4cb03c7ee98d469df879ed0e5bb6b9de399218310f01d\r\n
Content-Type: text/plain\r\n
Content-Length: 89\r\n
Connection: close\r\n
\r\n
WPA*02*<mic>*<ap>*<sta>*<essid>*<anonce>*<eapol>*00
```

The server's response on a successful crack:

```
HTTP/1.1 200 OK\r\n
Content-Type: text/plain\r\n
Content-Length: 8\r\n
Connection: close\r\n
\r\n
passw0rd
```

The response on wordlist exhaustion:

```
HTTP/1.1 200 OK\r\n
Content-Type: text/plain\r\n
Content-Length: 0\r\n
Connection: close\r\n
\r\n
```

The firmware distinguishes these by checking `recovered.is_some()` after `post_body` trims the body and wraps it in `Option`.

---

## Server installation

### One-line installer (recommended for lab use)

```bash
curl -fsSL https://github.com/BotEkrem/echoputer/releases/latest/download/server-install.sh | sudo bash
```

`offload/server-install.sh` performs these steps:

1. **Dependency install** — `hashcat` + `curl` via `apt-get` or `dnf`. Errors out if neither is available.
2. **Service account** — creates a `offload` system user with no login shell and home `$WORKDIR = /opt/echoputer-offload`.
3. **Binary download + SHA256 verification** — downloads `crack-server-x86_64-linux` and its `.sha256` sidecar from the GitHub release, verifies with `sha256sum -c` before installing. Refuses to install on checksum mismatch.
4. **Wordlist** — prefers `/usr/share/wordlists/rockyou.txt` (present on Kali and many security distros) and falls back to downloading from the `brannondorsey/naive-hashcat` release mirror.
5. **PSK generation** — generates a 48-hex-character random PSK:
   ```bash
   PSK="$(head -c 24 /dev/urandom | od -An -tx1 | tr -d ' \n')"
   ```
6. **Hardened systemd unit** — writes `/etc/systemd/system/echoputer-offload.service`:

```ini
[Service]
Environment=OFFLOAD_KEY=${PSK}
Environment=BIND=0.0.0.0
ExecStart=/usr/local/bin/crack-server /opt/echoputer-offload/rockyou.txt 8080
User=offload
Restart=always
RestartSec=2
StartLimitIntervalSec=60
StartLimitBurst=5
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/opt/echoputer-offload
```

`NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, and `PrivateTmp` are systemd hardening directives that prevent the service from gaining new capabilities, writing to the root filesystem, or accessing user home directories. Even if hashcat or the server binary were compromised, the blast radius is limited to the `ReadWritePaths` directory.

7. **Prints the PSK once** in red. The operator must copy it into the device's Offload settings (Settings menu or [[Web UI]]).

### Build from source

```bash
cd offload
./offload-install.sh   # installs hashcat, fixes the Cargo target for the host, builds

# run manually:
OFFLOAD_KEY=<psk> BIND=0.0.0.0 \
  crack-server/target/<host-triple>/release/crack-server rockyou.txt 8080
```

The firmware's root `Cargo.toml` pins Cargo's `build-std` for the Xtensa target. Because Cargo merges `build-std` arrays from parent and child `.cargo/config.toml` files rather than overriding them, `offload/crack-server/.cargo/config.toml` overrides `build.target` back to the host triple and adds `std` to the `build-std` list (which Cargo's array-join means the host `std` is also compiled from source on first build, taking about 30 seconds). The installer regenerates `config.toml` for the operator's machine; the committed default targets `aarch64-apple-darwin`.

---

## Manual use (no server required)

If the lab has no server or internet connectivity, the operator can pull the SD card after a capture and run hashcat directly on any PC:

```bash
hashcat -m 22000 HS22000.TXT rockyou.txt
```

The firmware writes captured handshakes as `HS22000.TXT` in the SD root. Both 4-way (`WPA*02*`) and PMKID (`WPA*01*`) lines are written in the same file. The server's `crack` function uses identical hashcat flags.

To test the server's authentication without a device, replicate the device's signing:

```bash
BODY=$(tr -d '\r\n' < HS22000.TXT)
SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$PSK" | sed 's/^.*= //')
curl -s -H "X-Offload-Sig: $SIG" --data-binary "$BODY" http://<server-ip>:8080/crack ; echo
```

This is the exact workflow from `offload/README.md` and `server-install.sh`'s printed test command.

---

## Security properties and limitations

| Property | Provided? | Notes |
|----------|-----------|-------|
| PSK confidentiality | Yes | PSK never transmitted; only `HMAC(PSK, body)` is on the wire |
| Body integrity | Yes | Signature covers the full body; a modified `.22000` line changes the MAC |
| Replay attack on same body | No | HMAC is deterministic — same body = same signature; there is no nonce |
| Replay attack on different body | Yes | Blocked by binding the MAC to the body content |
| Transport confidentiality | No | Plain HTTP; the `.22000` line and cracked passphrase are in clear |
| Timing side-channel on auth | Yes, mitigated | `ct_eq` constant-time comparison |
| Fork-bomb / resource exhaustion | Yes, mitigated | `MAX_CONCURRENT = 2` cap with atomic counter |
| Slow-loris | Yes, mitigated | 10-second read timeout per connection |
| Request smuggling | Yes, mitigated | Duplicate `Content-Length` / `X-Offload-Sig` / `Transfer-Encoding` rejected |

The plain-HTTP transport means the `.22000` line and the recovered passphrase are visible to anyone who can sniff the lab LAN. The HMAC protects the PSK and prevents forgery, but does not encrypt the payload. The `server-install.sh` script explicitly warns about this and recommends firewall rules to limit access to the lab subnet.

---

## Configuration on the device

The offload server is configured through the Settings menu or the [[Web UI]]:

| Setting | Description |
|---------|-------------|
| Offload server IP | Dotted IPv4 (no hostname) of the crack-server |
| Port | Default 8080 |
| PSK | The shared secret printed by `server-install.sh` |
| Uplink SSID / password | The WiFi network to associate with for the POST (may differ from the target network being cracked) |

When all four are set and an on-device crack misses, the WPA Cracking app associates the radio to the uplink SSID, calls `offload::submit`, displays the `OffloadResult.phase` progression on screen (`dhcp` → `post` → `done` / `no reply`), and shows the recovered passphrase on success.

---

## References

- [FIPS 180-4: Secure Hash Standard (SHA-256)](https://csrc.nist.gov/publications/detail/fips/180/4/final) — National Institute of Standards and Technology
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, 1997
- [RFC 4231: Identifiers and Test Vectors for HMAC-SHA-224, SHA-256, SHA-384, SHA-512](https://www.rfc-editor.org/rfc/rfc4231) — M. Nystrom, 2005
- [RFC 8018: PKCS #5: Password-Based Cryptography Specification Version 2.1](https://www.rfc-editor.org/rfc/rfc8018) — K. Moriarty, B. Kaliski, A. Rusch, 2017
- [RFC 2898: PKCS #5: Password-Based Cryptography Specification Version 2.0](https://www.rfc-editor.org/rfc/rfc2898) — B. Kaliski, 2000 (original PBKDF2 specification)
- [IEEE 802.11-2020](https://ieeexplore.ieee.org/document/9363693) — IEEE Standard for Information Technology — Wireless LAN MAC and PHY Specifications (mandates 4096 PBKDF2 iterations for WPA2)
- [hashcat: advanced password recovery](https://hashcat.net/hashcat/) — open-source GPU-accelerated password cracker; mode 22000 for WPA-PBKDF2
- [hashcat forum: new WPA cracking format hc22000](https://hashcat.net/forum/thread-10253.html) — the `.22000` format specification
- [HMAC — Wikipedia](https://en.wikipedia.org/wiki/HMAC) — background on the HMAC construction
- [SHA-2 — Wikipedia](https://en.wikipedia.org/wiki/SHA-2) — background on SHA-256
- [PBKDF2 — Wikipedia](https://en.wikipedia.org/wiki/PBKDF2) — background on the key derivation function used by WPA2
- [smoltcp: a TCP/IP stack for embedded systems](https://github.com/smoltcp-rs/smoltcp) — the network stack used by the firmware's offload client
- [systemd.exec — systemd hardening directives](https://www.freedesktop.org/software/systemd/man/systemd.exec.html) — `NoNewPrivileges`, `ProtectSystem`, `PrivateTmp` used by the service unit
