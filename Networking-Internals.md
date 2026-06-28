# Networking Internals

Echoputer implements its own complete TCP/IP networking layer from raw WiFi frames to application-level HTTP — with no operating system, no POSIX sockets, and no heap allocator in the critical path. This page explains every layer of that stack, from the smoltcp no-alloc foundation through the hand-rolled HTTP client, HTTP Digest authentication, base64, and the captive portal's embedded DHCP and DNS servers.

## Background: Why a Hand-Rolled Stack?

Standard embedded network libraries (lwIP, OpenThread, etc.) assume an RTOS and a heap. Echoputer runs on [esp-hal](https://github.com/esp-rs/esp-hal) (a bare-metal ESP32-S3 HAL) with no ESP-IDF app framework, so no lwIP instance is available. The firmware uses [smoltcp](https://github.com/smoltcp-rs/smoltcp), an allocation-free Rust TCP/IP stack designed explicitly for constrained embedded systems. smoltcp is allocation-free by design: every buffer is a caller-provided `&mut [u8]` slice, every socket lives in a caller-provided `SocketSet`, and the stack does not call `malloc` at any point.

The underlying WiFi radio is driven by [esp-radio](https://github.com/esp-rs/esp-radio) (version 0.18), which exposes a raw Ethernet-frame interface (`WifiRxToken` / `WifiTxToken`) for both Station (STA) and Access Point (AP) modes. smoltcp consumes that interface via its `phy::Device` trait.

**Key external references:**

- [smoltcp — embedded-grade TCP/IP stack](https://github.com/smoltcp-rs/smoltcp)
- [RFC 9112 — HTTP/1.1 Message Syntax and Routing](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 2617 — HTTP Authentication: Basic and Digest Access Authentication](https://www.rfc-editor.org/rfc/rfc2617)
- [RFC 1321 — The MD5 Message-Digest Algorithm](https://www.rfc-editor.org/rfc/rfc1321)
- [RFC 4648 — The Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648)
- [RFC 2131 — Dynamic Host Configuration Protocol (DHCP)](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 1035 — Domain Names — Implementation and Specification (DNS)](https://www.rfc-editor.org/rfc/rfc1035)

---

## The smoltcp Socket Model

smoltcp's design constraint is that it performs **zero heap allocation**. Everything is expressed in terms of fixed-size slices provided by the caller at construction time. Understanding this constraint explains every sizing decision in the firmware.

### phy::Device — The WiFi Adapter

smoltcp communicates with the physical layer through its [`phy::Device`](https://docs.rs/smoltcp/latest/smoltcp/phy/trait.Device.html) trait. The trait requires two associated token types: `RxToken` and `TxToken`. The adapter is defined in `src/radio/portal.rs`:

```rust
pub(crate) struct WifiPhy {
    iface: WifiIface<'static>,
}

impl Device for WifiPhy {
    type RxToken<'a> = RxTok where Self: 'a;
    type TxToken<'a> = TxTok where Self: 'a;

    fn receive(&mut self, _t: SmolInstant) -> Option<(RxTok, TxTok)> {
        self.iface.receive().map(|(r, t)| (RxTok(r), TxTok(t)))
    }
    fn transmit(&mut self, _t: SmolInstant) -> Option<TxTok> {
        self.iface.transmit().map(TxTok)
    }
    fn capabilities(&self) -> DeviceCapabilities {
        let mut c = DeviceCapabilities::default();
        c.medium = Medium::Ethernet;
        c.max_transmission_unit = MTU; // 1492
        c
    }
}
```

The MTU is capped at **1492 bytes** — the esp-radio WiFi MTU. esp-radio's TX path internally copies each frame into a `[u8; MTU]` and then slices `[..len]`. If smoltcp were configured with a larger MTU, a full-size TCP segment would cause a slice-index panic mid-send. `WifiPhy` is shared between the portal (AP mode) and the LAN scanner (STA mode): both modules import `WifiPhy` from `src/radio/portal.rs` via `crate::radio::portal::WifiPhy`.

### Interface Construction and IP Assignment

Once a `WifiPhy` is constructed, building the smoltcp `Interface` follows a standard pattern used identically in both the portal and the LAN scanner:

```rust
let mut cfg = Config::new(HardwareAddress::Ethernet(EthernetAddress(mac)));
cfg.random_seed = t0.duration_since_epoch().as_micros() | 1; // nonzero TCP ISN seed
let mut iface = Interface::new(cfg, &mut device, now());
iface.update_ip_addrs(|a| {
    let _ = a.push(IpCidr::new(IpAddress::Ipv4(gw_ip()), 24));
});
```

The `random_seed` is derived from the hardware clock at startup; the `| 1` ensures it is never zero (which smoltcp treats as a degenerate seed and warns about). This seed feeds TCP's Initial Sequence Number (ISN) generation.

### SocketSet and Fixed Buffers

smoltcp's `SocketSet` holds all active sockets and requires a caller-owned `[SocketStorage; N]` array. Each socket also owns its RX and TX ring buffers as caller-provided slices. All sizing is done at compile time:

```rust
let mut storage = [SocketStorage::EMPTY; 4];
let mut sockets = SocketSet::new(&mut storage[..]);

// TCP socket with fixed 4 KiB RX and TX buffers
let mut http_rx = [0u8; 4096];
let mut http_tx = [0u8; 4096];
let mut http_sock = tcp::Socket::new(
    tcp::SocketBuffer::new(&mut http_rx[..]),
    tcp::SocketBuffer::new(&mut http_tx[..]),
);
```

The `SocketHandle` returned by `sockets.add(sock)` is a stable token used to retrieve the socket for any subsequent operation. Because all buffers are stack-allocated slices, there is no fragmentation and no GC pause.

### The Poll Loop

smoltcp is a fully cooperative, single-threaded stack. It does **not** use interrupts. The caller drives it by calling `iface.poll(now, &mut device, &mut sockets)` in a tight loop. Each call processes all queued incoming frames (ARP/IP/TCP/UDP), sends any queued outgoing frames, runs TCP timers (retransmission, keepalive, TIME_WAIT), and updates socket states. Between calls, the caller checks socket readiness (`can_recv()`, `can_send()`, `state()`). The clock is passed as a `SmolInstant` (milliseconds since an arbitrary epoch), derived from `esp_hal::time::Instant::now()`.

---

## HTTP Client (`src/radio/http.rs`)

The HTTP client is the core primitive shared by the LAN scanner, Camera Finder, credential ladder, snapshot streamer, and crack-server offload. It operates on a **caller-owned** smoltcp interface, device, and socket set, so the same DHCP-leased station can be reused for many sequential requests without re-associating with the AP.

### Request Builders

All HTTP requests are serialized into a fixed stack buffer using a zero-allocation `Buf` writer that implements `core::fmt::Write`:

```rust
struct Buf<'a> {
    b: &'a mut [u8],
    n: usize,
    overflow: bool,
}
impl core::fmt::Write for Buf<'_> {
    fn write_str(&mut self, s: &str) -> core::fmt::Result {
        let bytes = s.as_bytes();
        let take = core::cmp::min(bytes.len(), self.b.len().saturating_sub(self.n));
        self.b[self.n..self.n + take].copy_from_slice(&bytes[..take]);
        self.n += take;
        if take < bytes.len() { self.overflow = true; }
        Ok(())
    }
}
```

The `overflow` flag lets the POST builder detect when the request body was silently truncated and signal the caller with an empty slice, preventing a corrupt Content-Length mismatch from hanging the server.

**GET request format** (from `build_request`):

```
GET {path} HTTP/1.0\r\n
Host: {ip}\r\n
User-Agent: echoputer\r\n
Accept: */*\r\n
[Authorization: {auth}\r\n]
Connection: close\r\n
\r\n
```

The request is HTTP/1.0 rather than HTTP/1.1 because HTTP/1.0 servers respond on every IP camera and embedded DVR regardless of firmware age, and because HTTP/1.0 clients do not need to handle `Transfer-Encoding: chunked` as a baseline expectation (though the firmware handles it anyway — see below). The buffer is sized 768 bytes, large enough to hold a full Digest `Authorization` header (which includes `realm`, `nonce`, `uri`, `response`, `opaque`, `nc`, and `cnonce` fields).

**POST request format** (from `build_post`, used for crack-server offload):

```
POST {path} HTTP/1.0\r\n
Host: {ip}\r\n
User-Agent: echoputer\r\n
[X-Offload-Sig: {hmac-sha256-hex}\r\n]
Content-Type: text/plain\r\n
Content-Length: {len}\r\n
Connection: close\r\n
\r\n
{body}
```

When a PSK key is configured, the request is signed with `X-Offload-Sig: HMAC-SHA256(psk, body)` as a 64-character lowercase hex string. The PSK is never placed on the wire; a passive sniffer sees only the HMAC tag and cannot recover the secret. The crack server verifies the tag before processing the `.22000` line. See [[Compute Offload Server]] for the server side.

### Three-Phase Blocking Protocol

All three request functions (`http_head`, `http_get_stream`, `post_body`) share the same three-phase blocking structure, with hard per-phase timeouts:

| Phase | Timeout | Failure action |
|---|---|---|
| TCP connect (SYN → Established) | 900 ms | `s.abort(); return` |
| RST/refused fast-path (Closed within 80 ms of SYN) | 80 ms | `return` immediately |
| Send request | 500 ms | `s.abort(); return` |
| Read response head | 1200 ms | abort; parse what arrived |
| Read response body (`http_get_stream`) | 8 s | `complete = false` |
| Read crack response (`post_body`) | 90 s | user tick() can abort |

The connect phase polls `iface.poll()` in a tight loop watching the socket state machine:

```rust
loop {
    iface.poll(now(), device, sockets);
    let st = sockets.get_mut::<tcp::Socket>(tcp_h).state();
    if st == tcp::State::Established { break; }
    if st == tcp::State::Closed && t.elapsed() >= Duration::from_millis(80) {
        return resp; // RST received
    }
    if t.elapsed() >= Duration::from_millis(900) {
        sockets.get_mut::<tcp::Socket>(tcp_h).abort();
        return resp;
    }
}
```

The 80 ms fast-exit on `Closed` covers the RST/refused case (TCP state goes `SynSent → Closed` when the server sends RST). Without this check, the 900 ms timeout would be hit for every closed port, making the /24 camera sweep impractically slow.

### Response Head Parsing

`HttpResp` captures the parsed response head into fixed-size stack buffers:

```rust
pub struct HttpResp {
    pub connected: bool,
    pub status: u16,          // parsed HTTP status code
    pub server: [u8; 48],     // Server: header value
    pub server_len: usize,
    pub www_auth: [u8; 200],  // WWW-Authenticate: full value
    pub www_auth_len: usize,
}
```

The `www_auth` buffer is 200 bytes — sized to hold a full Digest challenge including `realm`, `nonce`, `qop`, and `opaque` fields. `parse_head` scans for the status line by matching `HTTP/1.` at offset 0 and reading exactly three ASCII decimal digits at offsets 9–11. `find_header` performs a case-insensitive search for header names by scanning CRLF boundaries:

```rust
fn find_header<'a>(buf: &'a [u8], name: &[u8]) -> Option<&'a [u8]> {
    let mut i = 0;
    while i + 2 < buf.len() {
        if buf[i] == b'\r' && buf[i + 1] == b'\n' {
            let start = i + 2;
            if start + name.len() < buf.len()
                && ci_eq(&buf[start..start + name.len()], name)
                && buf[start + name.len()] == b':'
            {
                // skip optional whitespace after ':'
                let mut v = start + name.len() + 1;
                while v < buf.len() && (buf[v] == b' ' || buf[v] == b'\t') { v += 1; }
                let mut e = v;
                while e < buf.len() && buf[e] != b'\r' { e += 1; }
                return Some(&buf[v..e]);
            }
        }
        i += 1;
    }
    None
}
```

This correctly handles lowercase header names (many embedded HTTP servers send `server:` or `content-length:`), tab after the colon (seen on Dahua devices), and response buffers truncated mid-value.

### Streaming Body and Chunked Transfer Decoding

`http_get_stream` is used for large responses (camera snapshots) that must be streamed to SD without buffering the whole body in RAM. It accepts a closure `on_chunk: impl FnMut(&[u8]) -> bool` which is called with each decoded body slice. Returning `false` from the closure aborts the transfer.

HTTP/1.1 introduced [Transfer-Encoding: chunked](https://www.rfc-editor.org/rfc/rfc9112#section-7.1) to allow a server to stream a body without knowing its total length in advance. Many IP cameras use chunked encoding for JPEG snapshots. The wire format is:

```
{hex-size}[;extension]\r\n
{data bytes of that size}\r\n
...repeated...
0\r\n
\r\n     <- terminating empty chunk
```

The firmware implements an incremental `Dechunk` state machine that handles arbitrary TCP segment boundaries — a segment may arrive in the middle of a size line, in the middle of a data run, or straddling the CRLF trailer:

```rust
struct Dechunk {
    size_rem: usize,    // data bytes remaining in current chunk
    reading_size: bool, // currently parsing the hex size line
    size_val: usize,    // accumulated hex value
    size_ext: bool,     // inside a chunk extension (after ';') — ignore until CRLF
    expect_lf: bool,    // consumed '\r', now expecting '\n'
    post_data: u8,      // after chunk data: expecting trailing CRLF (2=CR, 1=LF)
    pub done: bool,     // saw the terminating 0-length chunk
}
```

The `Dechunk::feed` method processes one segment at a time and calls the `emit` closure with each decoded data run. It tolerates bare `\n` line endings and chunk extensions (`5;ext=1\r\npedia\r\n`). The `parse_status_clen` function reads `Content-Length` and detects `Transfer-Encoding: chunked`, with the rule that chunked overrides any Content-Length header (which is technically illegal per [RFC 9112 §6.1](https://www.rfc-editor.org/rfc/rfc9112#section-6.1) but appears on some cameras).

The head/body split within `http_get_stream` is detected by scanning for `\r\n\r\n` using `find_crlfcrlf`. Any body bytes that arrived in the same TCP segment as the header tail are extracted from the `head` buffer and fed through `feed_body` before switching to the streaming receive path:

```rust
if let Some(p) = find_crlfcrlf(&head[..head_len]) {
    header_done = true;
    parse_status_clen(&head[..p], &mut status, &mut content_len, &mut chunked);
    let body0 = p + 4;
    if body0 < head_len {
        let m = head_len - body0;
        buf[..m].copy_from_slice(&head[body0..head_len]);
        if !feed_body(chunked, &mut dech, &buf[..m], &mut body_total, &mut on_chunk) { break; }
    }
}
```

---

## HTTP Digest Authentication (`src/radio/digest.rs`)

Many IP cameras, particularly Hikvision and some Dahua/Axis models, use HTTP Digest access authentication ([RFC 2617](https://www.rfc-editor.org/rfc/rfc2617)) rather than HTTP Basic. Basic authentication would be silently rejected by these cameras with a fresh 401. Digest authentication is a challenge-response scheme: the server sends a nonce in the `WWW-Authenticate` header, and the client must prove knowledge of the password by hashing it together with the nonce without transmitting the password itself.

### Self-Contained MD5

Digest authentication requires [MD5](https://en.wikipedia.org/wiki/MD5) ([RFC 1321](https://www.rfc-editor.org/rfc/rfc1321)). Rather than pulling in a cryptographic library, `src/radio/digest.rs` implements MD5 directly in about 50 lines, operating only on credential-sized inputs. The implementation follows the RFC 1321 algorithm exactly:

1. **Padding**: append `0x80`, then zero bytes, then the 64-bit little-endian bit-length, until the total length is a multiple of 64 bytes.
2. **Initialisation**: `(a0, b0, c0, d0) = (0x67452301, 0xEFCDAB89, 0x98BADCFE, 0x10325476)`.
3. **Compression**: for each 64-byte block, run 64 rounds using the pre-computed shift table `S[64]` and the sine-derived constant table `K[64]`, with four auxiliary functions covering rounds 0–15 (F), 16–31 (G), 32–47 (H), 48–63 (I).
4. **Output**: concatenate `a0..d0` in little-endian byte order to produce the 16-byte digest.

```rust
const S: [u32; 64] = [7,12,17,22, 7,12,17,22, ...]; // per-round left-rotate amounts
const K: [u32; 64] = [0xd76aa478, 0xe8c7b756, ...]; // floor(abs(sin(i+1)) * 2^32)

pub fn md5(msg: &[u8]) -> [u8; 16] {
    let mut data: Vec<u8> = Vec::with_capacity(msg.len() + 72);
    data.extend_from_slice(msg);
    let bit_len = (msg.len() as u64).wrapping_mul(8);
    data.push(0x80);
    while data.len() % 64 != 56 { data.push(0); }
    data.extend_from_slice(&bit_len.to_le_bytes());

    let (mut a0, mut b0, mut c0, mut d0) =
        (0x67452301u32, 0xefcdab89u32, 0x98badcfeu32, 0x10325476u32);
    for chunk in data.chunks_exact(64) { /* ... 64-round compression ... */ }
    // assemble output in little-endian
}
```

Note: the `Vec<u8>` here (from the `alloc` crate) is used only for the padding buffer, because MD5 block processing requires a contiguous padded message. The `alloc` crate is available in the firmware through a custom global allocator backed by the ESP32-S3's PSRAM.

### Digest Challenge Parsing

When a camera responds `401 Unauthorized`, the `WWW-Authenticate` header contains a Digest challenge of the form:

```
Digest realm="IPCamera", nonce="dcd98b7102dd2f0e8b11d0f600bfb0c093",
       qop="auth", opaque="5ccc069c403ebaf9f0171e9517f40e41"
```

`parse_challenge` extracts `realm`, `nonce`, `opaque`, and `qop` into the `Challenge` struct:

```rust
pub struct Challenge {
    pub is_digest: bool,
    pub qop_auth: bool,
    pub realm: [u8; 64],  pub realm_len: usize,
    pub nonce: [u8; 96],  pub nonce_len: usize,
    pub opaque: [u8; 64], pub opaque_len: usize,
}
```

The `find_value` helper scans the raw header bytes for `key=value` pairs. It handles both quoted values (`realm="IPCamera"`) and unquoted tokens, with a word-boundary check before the key so `opaque=` does not accidentally match a suffix of a longer field name. `qop_auth` is set if the `qop` value contains the substring `"auth"` (matching both `qop="auth"` and `qop="auth,auth-int"`).

### Response Computation

The RFC 2617 §3.2.2 Digest response is computed as follows (for `qop=auth`):

```
HA1 = MD5(username : realm : password)
HA2 = MD5(method : uri)
response = MD5(HA1 : nonce : nc : cnonce : "auth" : HA2)
```

Where `nc` is the nonce count (hexadecimal, e.g. `00000001`) and `cnonce` is a client-generated nonce. Without `qop`:

```
response = MD5(HA1 : nonce : HA2)
```

The firmware uses `nc="00000001"` and a fixed `cnonce="echoputer1"` (sufficient for single-shot credential attempts where nonce reuse is not a concern). The `response_hex` function computes this via `md5_hex_join`, which concatenates parts with `:` separators and returns the result as 32 lowercase hex characters:

```rust
pub fn response_hex(user, realm, pass, method, uri, nonce, qop_auth, nc, cnonce, out) {
    let mut ha1 = [0u8; 32];
    md5_hex_join(&[user.as_bytes(), realm.as_bytes(), pass.as_bytes()], &mut ha1);
    let mut ha2 = [0u8; 32];
    md5_hex_join(&[method.as_bytes(), uri.as_bytes()], &mut ha2);
    if qop_auth {
        md5_hex_join(&[&ha1, nonce.as_bytes(), nc.as_bytes(), cnonce.as_bytes(), b"auth", &ha2], out);
    } else {
        md5_hex_join(&[&ha1, nonce.as_bytes(), &ha2], out);
    }
}
```

The `selftest` function (compiled under the `networktest` feature) verifies this against the worked example from RFC 2617 §3.5:
- User `Mufasa`, password `Circle Of Life`, realm `testrealm@host.com`
- Nonce `dcd98b7102dd2f0e8b11d0f600bfb0c093`, nc `00000001`, cnonce `0a4f113b`
- Expected response: `6629fae49393a05397450978507c4ef1`

### Building the Authorization Header

`build_header` formats the full `Authorization: Digest ...` value (the part after `"Authorization: "`) into a caller-provided buffer:

```
Digest username="{user}", realm="{realm}", nonce="{nonce}", uri="{uri}",
       algorithm=MD5, response="{response}"[, qop=auth, nc={nc}, cnonce="{cnonce}"]
       [, opaque="{opaque}"]
```

This string is then passed as the `auth` parameter to `http_head`, which emits it as the `Authorization:` header value. See [[Camera Tools]] for how the credential ladder iterates over user/password pairs.

---

## Base64 (`src/radio/http.rs` via `netscan`/`camscan`)

HTTP Basic authentication ([RFC 2617 §2](https://www.rfc-editor.org/rfc/rfc2617#section-2)) encodes credentials as `Base64(username:password)` per [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648). The Base64 alphabet uses characters `A–Z`, `a–z`, `0–9`, `+`, `/`, with `=` padding. The encoding groups input bytes into 6-bit sextets and maps each to a character in the 64-character alphabet, producing 4 output characters for every 3 input bytes.

The firmware pre-computes Base64 strings for the 20-entry default credential list at build time (or uses a fixed `b64encode` helper at runtime in `src/radio/camscan.rs`). The resulting string is passed directly to `http_head` as `auth = Some("Basic dXNlcjpwYXNz")`. The `networktest` suite validates 5 Base64 encoding cases including edge cases for 1-byte and 2-byte inputs (the `=` and `==` padding cases). See [[Camera Tools]] and [[LAN Scan and Captive Portal]] for the full credential ladder logic.

---

## Captive Portal: DHCP and DNS Servers (`src/radio/portal.rs`)

The Evil Twin / Captive Portal tool runs Echoputer as a WiFi SoftAP (access point) and serves every connecting client an IP address via DHCP, redirects all DNS queries to itself, and serves a credential-harvesting login page over HTTP. All three servers are hand-rolled because smoltcp ships only DHCP and DNS **clients**, not servers.

The portal operates with two fixed addresses:

```rust
const GW: [u8; 4]    = [192, 168, 4, 1];   // gateway / portal IP (self)
const LEASE: [u8; 4] = [192, 168, 4, 100]; // the single address leased to clients
```

The `run` function sets up the smoltcp interface in AP mode, allocates three sockets on the stack, and drives a poll loop calling each service handler:

```rust
loop {
    iface.poll(now(), &mut device, &mut sockets);
    dhcp_service(sockets.get_mut::<udp::Socket>(dhcp_h), &mut stats);
    dns_service(sockets.get_mut::<udp::Socket>(dns_h), &mut stats);
    http_service(sockets.get_mut::<tcp::Socket>(http_h), &mut stats);
    // tick every 120 ms for UI repaint
}
```

### DHCP Server (UDP port 67)

[DHCP](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) ([RFC 2131](https://www.rfc-editor.org/rfc/rfc2131)) is built on top of [BOOTP](https://en.wikipedia.org/wiki/Bootstrap_Protocol) ([RFC 951](https://www.rfc-editor.org/rfc/rfc951)). A client broadcasts a `DHCPDISCOVER` on UDP port 67 (server) from port 68 (client). The server replies with a `DHCPOFFER`, the client confirms with a `DHCPREQUEST`, and the server finalises with a `DHCPACK`.

The BOOTP/DHCP packet header is at least 236 bytes. The first 4 bytes of the options field are the DHCP magic cookie `0x63825363`. The DHCP message type is option code 53. The firmware's `dhcp_parse` function validates the magic cookie and extracts the transaction ID (`xid`, bytes 4–7), flags (bytes 10–11), and client hardware address (`chaddr`, bytes 28–43), then walks the options TLV list to find option 53:

```rust
fn dhcp_parse(buf: &[u8]) -> Option<(u8, [u8; 4], [u8; 2], [u8; 16])> {
    if buf.len() < 240 || buf[0] != 1 || buf[236..240] != DHCP_MAGIC { return None; }
    // extract xid, flags, chaddr
    let mut i = 240;
    while i + 1 < buf.len() {
        let code = buf[i];
        if code == 255 { break; }         // END option
        if code == 0   { i += 1; continue; } // PAD option
        let len = buf[i + 1] as usize;
        if code == 53 && len >= 1 { kind = buf[i + 2]; }
        i += 2 + len;
    }
    Some((kind, xid, flags, chaddr))
}
```

`dhcp_build` constructs the BOOTREPLY packet: `op=2` (BOOTREPLY), `htype=1` (Ethernet), `hlen=6`, the echoed `xid`, `yiaddr` (the leased address 192.168.4.100), `siaddr` (the server/gateway), and the options:

| Option code | Meaning | Value |
|---|---|---|
| 53 | DHCP Message Type | 2 (OFFER) or 5 (ACK) |
| 54 | Server Identifier | 192.168.4.1 |
| 51 | Lease Time | 3600 seconds |
| 1  | Subnet Mask | 255.255.255.0 |
| 3  | Router | 192.168.4.1 |
| 6  | DNS Server | 192.168.4.1 |
| 255 | END | — |

The response is broadcast to `255.255.255.255:68` (the standard DHCP client broadcast address), which reaches the connecting client before it has an IP address. Options 3 and 6 both point to the portal itself, ensuring that all traffic — including DNS — is directed through the firmware.

### DNS Responder (UDP port 53)

[DNS](https://en.wikipedia.org/wiki/Domain_Name_System) ([RFC 1035](https://www.rfc-editor.org/rfc/rfc1035)) uses a binary message format. A query begins with a 12-byte header containing the transaction ID, flags, and question/answer counts, followed by one or more questions in `QNAME` (label-encoded) + `QTYPE` + `QCLASS` format. A response copies the header and question section, sets the `QR` bit (byte 2 bit 7) to indicate a response, sets `RA=1` (recursion available), and appends answer records.

The firmware's `dns_build` function handles this minimally and correctly:

1. Validate that the packet is at least 12 bytes and has at least one question (`QDCOUNT > 0`).
2. Walk the first `QNAME` to find its end: read label-length bytes, skip that many bytes, until a zero-length label.
3. Skip 4 bytes (`QTYPE` + `QCLASS`).
4. Copy the entire question section verbatim from query to response (including the `QNAME`), set response flags in bytes 2–3, set `ANCOUNT=1`.
5. Append the answer record using a name pointer (`0xC00C` = pointer to byte offset 12, the start of the question section) to avoid repeating the domain name, followed by:

```
0xC0, 0x0C,              // name: pointer to question offset 12
0x00, 0x01,              // TYPE: A (host address)
0x00, 0x01,              // CLASS: IN (Internet)
0x00, 0x00, 0x00, 0x3C,  // TTL: 60 seconds
0x00, 0x04,              // RDLENGTH: 4 bytes
GW[0], GW[1], GW[2], GW[3] // RDATA: 192.168.4.1
```

The result is that **every DNS A query for any domain** resolves to `192.168.4.1` — the portal itself. This is the standard [DNS spoofing](https://en.wikipedia.org/wiki/DNS_spoofing) technique used in captive portals and evil twin attacks. When a client OS performs a captive portal detection request (e.g. `GET http://connectivitycheck.gstatic.com/generate_204`), the DNS lookup resolves to the portal, the TCP connection hits the firmware's HTTP server, and the portal issues a `302 Found` redirect to `http://192.168.4.1/` to show the login page.

### HTTP Server (TCP port 80)

The portal's HTTP server is driven by the `http_service` function. It re-arms the listener whenever the socket is idle (not open):

```rust
fn http_service(sock: &mut tcp::Socket, stats: &mut Stats) {
    if !sock.is_open() { let _ = sock.listen(80); return; }
    if sock.can_recv() {
        let mut buf = [0u8; 2048];
        let n = sock.recv_slice(&mut buf).unwrap_or(0);
        if n > 0 {
            let resp = http_handle(&buf[..n], stats);
            if sock.can_send() { let _ = sock.send_slice(resp); }
            sock.close();
        }
    }
    if sock.state() == tcp::State::CloseWait { sock.close(); }
}
```

The 2 KiB receive buffer is sized to hold the largest possible `POST` body (a typical browser submits credentials with very few form fields). `http_handle` dispatches on the HTTP method:

- **GET / HEAD to any non-probe path**: serve the `LOGIN_PAGE` HTML (a dark-themed WiFi login form with `user` and `pass` fields).
- **GET to a probe path** (e.g. `/generate_204`, `/hotspot-detect.html`, `/ncsi.txt`): serve a `302 Found` redirect to `http://192.168.4.1/`. These are the [captive portal detection](https://en.wikipedia.org/wiki/Captive_portal#Detection) URLs used by Android, iOS, macOS, and Windows. By redirecting them rather than answering with the expected probe response, the OS marks the portal as "captive" and automatically shows the portal UI.
- **POST /**: parse the form body as `application/x-www-form-urlencoded`. Extract the `user` and `pass` fields via `form_field`, URL-decode them (handling `%XX` percent-encoding and `+` as space), capture them into `Stats`, and log to serial. Return `DONE_PAGE` (a "connecting..." stub).

URL decoding is implemented inline in `url_decode`:

```rust
fn url_decode(src: &[u8], out: &mut [u8]) -> usize {
    // '+' -> ' '
    // '%HH' -> byte HH (hex)
    // otherwise literal
}
```

This is necessary because browsers encode non-ASCII characters and special characters in form submissions as `%XX` sequences per [RFC 3986 §2.1](https://www.rfc-editor.org/rfc/rfc3986#section-2.1).

---

## LAN Scanner DHCP Client (`src/radio/netscan.rs`)

The LAN scanner (`src/radio/netscan.rs`) uses smoltcp's built-in `dhcpv4::Socket` as a DHCP **client** to obtain a lease from the real AP after associating in station mode. This is the inverse of the portal's DHCP server: here the firmware is the client. The smoltcp `dhcpv4::Socket` handles DISCOVER/OFFER/REQUEST/ACK automatically; the caller just polls it and watches for a `dhcpv4::Event::Configured` event:

```rust
let dhcp_h = sockets.add(dhcpv4::Socket::new());
loop {
    iface.poll(now(), &mut device, &mut sockets);
    if let Some(ev) = sockets.get_mut::<dhcpv4::Socket>(dhcp_h).poll() {
        if let dhcpv4::Event::Configured(c) = ev {
            iface.update_ip_addrs(|a| {
                a.clear();
                let _ = a.push(IpCidr::Ipv4(c.address));
            });
            if let Some(r) = c.router {
                let _ = iface.routes_mut().add_default_ipv4_route(r);
            }
            break;
        }
    }
}
```

Once a lease is obtained (up to 12-second timeout), the interface has a routable IP address and the scanner proceeds to TCP connect-scan the gateway on 12 common ports:

```rust
pub const PORTS: [u16; 12] = [21, 22, 23, 53, 80, 139, 443, 445, 3389, 7547, 8080, 8443];
```

For each open HTTP port (80 or 8080), `http_head` is called to grab the `Server:` banner for camera/DVR fingerprinting. The ephemeral source port increments per probe (`49152 + i`) to avoid port reuse collisions within the TCP TIME_WAIT window.

---

## Network Self-Test (`networktest` feature)

All networking internals are validated by an on-device deterministic test suite compiled under the `networktest` cargo feature, without requiring a real WiFi connection. The test suite (`src/radio/http.rs::networktest` and `src/radio/digest.rs::selftest`) covers:

| Test | Vectors |
|---|---|
| HTTP response head parser | 15 real-world camera server replies |
| GET request builder | basic + `Authorization` header + tiny-buffer overflow |
| POST builder + HMAC-SHA256 offload sig | byte-exact HMAC match vs. openssl reference |
| Response body extraction | 3 cases including empty body |
| Chunked transfer decoder | "Wiki"+"pedia" fed whole and byte-by-byte |
| MD5 known-answer | empty string, `"abc"`, the quick-brown-fox sentence |
| HTTP Digest response | RFC 2617 §3.5 Mufasa example |
| Digest challenge parse | realm/nonce/qop/opaque extraction |
| Base64 encode | 5 cases including 1-byte and 2-byte padding |
| Loopback TCP round-trip | temporary in-firmware server on smoltcp loopback device |

The loopback test (`loopback_roundtrip`) constructs two sockets on a `smoltcp::phy::Loopback` device — a server listening on port 80 and a client connecting to it — runs a real HTTP exchange through the TCP state machine, and verifies that `parse_head` extracts the correct status code, `Server:` header, and Digest realm from the response. This validates the entire connect → send → receive → parse pipeline without any hardware dependency.

The `#[inline(never)]` attribute on `networktest` and `loopback_roundtrip` keeps their large function bodies out of the monomorphised `main`, which would otherwise overflow the Xtensa LX7's [l32r literal range](https://www.espressif.com/sites/default/files/documentation/xtensa_lx7_microprocessor_ds_en.pdf) (32 KiB window for literal pool references).

---

## Data Flow Summary

```
WiFi radio (esp-radio 0.18)
        |  WifiRxToken / WifiTxToken
        v
    WifiPhy  (phy::Device impl, src/radio/portal.rs)
        |  Ethernet frames (MTU 1492)
        v
  smoltcp Interface::poll()
        |  ARP / IPv4 / TCP / UDP
        +---> udp::Socket :67  -> dhcp_service  (DHCP server, portal mode)
        +---> udp::Socket :53  -> dns_service   (DNS wildcard, portal mode)
        +---> tcp::Socket :80  -> http_service  (HTTP server, portal mode)
        +---> dhcpv4::Socket   -> DHCP client   (STA mode, netscan)
        +---> tcp::Socket      -> http_head / http_get_stream / post_body
                                    |
                        digest.rs: parse_challenge / response_hex / build_header
                        (MD5 + RFC 2617 Digest response)
                        base64 (for Basic auth)
                        sha256.rs: hmac_sha256_hex (for offload PSK signing)
```

---

## References

- [smoltcp — embedded-grade TCP/IP stack (GitHub)](https://github.com/smoltcp-rs/smoltcp)
- [RFC 9112 — HTTP/1.1 Message Syntax](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 2617 — HTTP Digest Access Authentication](https://www.rfc-editor.org/rfc/rfc2617)
- [RFC 1321 — The MD5 Message-Digest Algorithm](https://www.rfc-editor.org/rfc/rfc1321)
- [RFC 4648 — Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648)
- [RFC 2131 — Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 951 — Bootstrap Protocol (BOOTP)](https://www.rfc-editor.org/rfc/rfc951)
- [RFC 1035 — Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 3986 §2.1 — Percent-Encoding](https://www.rfc-editor.org/rfc/rfc3986#section-2.1)
- [MD5 — Wikipedia](https://en.wikipedia.org/wiki/MD5)
- [DNS spoofing — Wikipedia](https://en.wikipedia.org/wiki/DNS_spoofing)
- [Captive portal — Wikipedia](https://en.wikipedia.org/wiki/Captive_portal)
- [Transfer-Encoding: chunked — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Transfer-Encoding)
- [Espressif Xtensa LX7 Microprocessor Datasheet](https://www.espressif.com/sites/default/files/documentation/xtensa_lx7_microprocessor_ds_en.pdf)
