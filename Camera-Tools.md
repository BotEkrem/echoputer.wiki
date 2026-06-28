# Camera Tools

The Camera Tools feature is part of Echoputer's Hacking suite. It combines a concurrent subnet scanner, a multi-signal brand fingerprinter, a two-scheme credential ladder (HTTP Basic and Digest), a validated JPEG snapshot downloader, and an interactive pan-tilt-zoom (PTZ) control screen — all implemented in no_std Rust without any OS networking stack, running directly on top of [smoltcp](https://github.com/smoltcp-rs/smoltcp) and esp-radio 0.18.

Relevant source files:

- `src/radio/camscan.rs` — sweep orchestration, fingerprinting, credential ladder, snapshot, PTZ
- `src/radio/http.rs` — HTTP/1.0 client primitives (`http_head`, `http_get_stream`, `post_body`)
- `src/radio/digest.rs` — embedded MD5, Digest challenge parser, response computation

See also: [[Hacking Suite Overview]], [[LAN Scan and Captive Portal]], [[Compute Offload Server]], [[Networking Internals]], [[WPA Cracking]]

---

## Table of Contents

1. [Overview and entry point](#overview-and-entry-point)
2. [The HTTP client layer](#the-http-client-layer)
3. [Phase 1: DHCP lease](#phase-1-dhcp-lease)
4. [Phase 2: Concurrent connect-probe](#phase-2-concurrent-connect-probe)
5. [Phase 3: Fingerprinting](#phase-3-fingerprinting)
6. [HTTP Basic authentication](#http-basic-authentication)
7. [HTTP Digest authentication](#http-digest-authentication)
8. [Phase 4: Default-credential ladder](#phase-4-default-credential-ladder)
9. [Phase 5: JPEG snapshot to SD](#phase-5-jpeg-snapshot-to-sd)
10. [JPEG SOI validation](#jpeg-soi-validation)
11. [Chunked transfer-encoding decoding](#chunked-transfer-encoding-decoding)
12. [Phase 6: Interactive PTZ control](#phase-6-interactive-ptz-control)
13. [Brand-to-CGI mapping](#brand-to-cgi-mapping)
14. [ONVIF and why it is not used here](#onvif-and-why-it-is-not-used-here)
15. [Self-test coverage](#self-test-coverage)
16. [References](#references)

---

## Overview and entry point

The public entry point is `camscan::sweep(iface_sta, mac, vm, tick)` in `src/radio/camscan.rs`. It accepts an already-associated smoltcp WiFi station interface (the caller joined the target AP through the WPA cracker or an open join), the device MAC address, a `VolumeManager` reference for SD access, and a `tick` closure that repaints the on-device UI and signals abort. The function runs five sequential phases and returns a `CamResult`:

```rust
pub struct CamResult {
    pub got_ip: bool,
    pub ip: [u8; 4],
    pub gw: [u8; 4],
    pub total: usize,   // (host,port) pairs queued
    pub probed: usize,  // probes completed
    pub live: usize,    // HTTP-open endpoints found
    pub hosts: Vec<CamHost>,
    pub phase: &'static str,
    pub wifi_pass: [u8; 24],
    pub wifi_pass_len: usize,
    pub snap_bytes: usize,
    pub snap_ip: [u8; 4],
}
```

Each discovered host is recorded as a `CamHost`:

```rust
pub struct CamHost {
    pub ip: [u8; 4],
    pub port: u16,
    pub status: u16,
    pub server: [u8; 48],       // Server: header value
    pub server_len: usize,
    pub is_camera: bool,
    pub brand: &'static str,
    pub auth_basic: bool,        // Basic 401 seen
    pub auth_digest: bool,       // Digest 401 seen
    pub cred: [u8; 24],          // "user:pass" if cracked
    pub cred_len: usize,
}
```

The two scanned ports are declared as a module constant:

```rust
pub const PORTS: [u16; 2] = [80, 8080];
```

---

## The HTTP client layer

`src/radio/http.rs` provides three primitives that all phases build on. They share a caller-owned smoltcp interface so a single DHCP lease persists across hundreds of sequential requests.

### `http_head`

```
http_head(iface, device, sockets, tcp_h, ip, port, path, auth, local_port, now) -> HttpResp
```

Issues a `GET` and reads only the response head. The request is built by `build_request`, which writes directly into a 768-byte stack buffer without heap allocation:

```
GET /path HTTP/1.0\r\n
Host: A.B.C.D\r\n
User-Agent: echoputer\r\n
Accept: */*\r\n
[Authorization: <value>\r\n]
Connection: close\r\n\r\n
```

The 768-byte buffer is large enough for a full Digest `Authorization` header (realm + nonce + response + opaque + uri). The function has three hard timeouts: 900 ms for the TCP connect, 500 ms to flush the request, 1200 ms to receive the head. Every phase leaves the socket aborted on return, so local ephemeral ports can be reused with minimal TIME_WAIT risk.

The parsed result:

```rust
pub struct HttpResp {
    pub connected: bool,
    pub status: u16,
    pub server: [u8; 48],
    pub server_len: usize,
    pub www_auth: [u8; 200],   // full Digest challenge fits here
    pub www_auth_len: usize,
}
```

`find_header` walks the raw response bytes scanning for `\r\n<name>:` with case-insensitive comparison (`ci_eq`), then trims leading whitespace and terminates at the next `\r`.

### `http_get_stream`

```
http_get_stream(iface, device, sockets, tcp_h, ip, port, path, auth, local_port, now, on_chunk) -> (status, bytes, complete)
```

Issues a `GET` and delivers the body to `on_chunk(&[u8]) -> bool` incrementally — no heap buffering of the body. The body is de-chunked in-flight when `Transfer-Encoding: chunked` is detected. Returns `complete = true` only when the transfer ended cleanly (Content-Length reached, final zero-chunk seen, or the server closed a length-less non-chunked response). This function is used exclusively for the snapshot download.

### `post_body`

Used by the [[Compute Offload Server]] integration; not involved in the camera scan itself.

---

## Phase 1: DHCP lease

After constructing a smoltcp `Interface` from the provided station handle, the sweep adds a `dhcpv4::Socket` and polls the interface in a loop until a `dhcpv4::Event::Configured` arrives or 12 seconds elapse. On success the IP address and default route are installed in the interface's address list and routing table. The smoltcp DHCP socket implements [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) (DHCP) and [RFC 2132](https://www.rfc-editor.org/rfc/rfc2132) (DHCP Options) entirely in software; there is no lwIP or ESP-IDF netif.

```rust
res.phase = "dhcp";
loop {
    iface.poll(now(), &mut device, &mut sockets);
    if let Some(dhcpv4::Event::Configured(c)) =
        sockets.get_mut::<dhcpv4::Socket>(dhcp_h).poll()
    {
        iface.update_ip_addrs(|a| {
            a.clear();
            let _ = a.push(IpCidr::Ipv4(c.address));
        });
        // ...
        break;
    }
    if t0.elapsed() >= Duration::from_secs(12) { return res; }
}
```

---

## Phase 2: Concurrent connect-probe

A sequential TCP probe of 254 hosts × 2 ports = up to 508 attempts would stall for minutes on a subnet where most IPs are dead (every dead IP costs the ARP timeout of ~450 ms). Instead the sweep maintains a pool of 16 concurrent TCP sockets (`const POOL: usize = 16`) and cycles targets through them as slots become free.

The engine is extracted into `probe_concurrent`, a generic function over any `smoltcp::phy::Device` — enabling the loopback self-test described below.

### Socket-state machine

Each pool slot holds `Option<(target_index, Instant)>`. On every poll iteration:

1. **Allocation**: idle slots (`None`) are handed the next target. The socket is reset with `.abort()` then immediately `.connect()`ed to `(ip, port)` from a rotating local port starting at 40000.
2. **Harvest**: finished slots are collected:
   - `Established` → host:port is live; the socket is aborted and the endpoint is pushed to the live list.
   - `Closed` after ≥60 ms → RST received; port is closed on a live host (not interesting).
   - Any other state after ≥450 ms → no SYN-ACK (dead IP, ARP never resolved, or filtered); abort.
3. **Termination**: loop exits when all targets are exhausted and all slots are idle, or after a 60-second safety cap, or when `tick` returns false (abort key).

```rust
const POOL: usize = 16;
const MAX_LIVE: usize = 64;
// rx/tx buffers for probe sockets are 64 bytes each — enough to reach Established
let mut rx_pool = vec![0u8; POOL * 64];
let mut tx_pool = vec![0u8; POOL * 64];
```

The probe buffers are heap-allocated to keep the task stack small (a 16-socket × 64-byte stack would overflow on the Xtensa LX7 default stack). The fingerprint socket uses 512 B rx / 768 B tx to accommodate large Digest `Authorization` headers.

---

## Phase 3: Fingerprinting

For each live `(ip, port)` pair the sweep calls `http_head` on path `/` with no auth, then passes the three signals to `classify`:

```rust
pub fn classify(server: &str, www_auth: &str, status: u16) -> (bool, &'static str)
```

### Signal 1: `Server:` header

The `Server:` response header is defined by [RFC 7231 §7.4.2](https://www.rfc-editor.org/rfc/rfc7231#section-7.4.2). Embedded camera web servers typically identify themselves with a distinctive product token. The classifier checks these substrings case-insensitively:

| Substring | Brand label |
|---|---|
| `hikvision`, `app-webs`, `dnvrs` | `Hikvision` |
| `dahua` | `Dahua` |
| `axis` | `Axis` |
| `reolink` | `Reolink` |
| `uc-httpd` | `Xiongmai/uc-httpd` |
| `goahead` | `GoAhead cam` |
| `boa` | `Boa embedded` |
| `thttpd` | `thttpd embedded` |

GoAhead-Webs is the embedded web server shipped by [GoAhead Software](https://www.embedthis.com/goahead/), used extensively in IP camera firmware. Boa is a discontinued single-threaded HTTP server ([Boa](http://www.boa.org/)) that still appears in many DVR/NVR firmware images. uc-httpd is a minimal server bundled with Xiongmai-based cameras.

A bare `webs` substring is deliberately NOT matched because it collides with the `Webserver` banner common on consumer routers; the GoAhead and Hikvision variants that carry `GoAhead-Webs`/`App-webs` are already caught by the more specific strings.

### Signal 2: `WWW-Authenticate:` realm

When a server returns HTTP 401 it includes a `WWW-Authenticate` header ([RFC 7235 §4.1](https://www.rfc-editor.org/rfc/rfc7235#section-4.1)) with a `realm` parameter. IP camera realms are often self-identifying:

| Realm substring | Label |
|---|---|
| `hikvision` | `Hikvision` |
| `dahua` | `Dahua` |
| `reolink` | `Reolink` |
| `ipcamera`, `ip camera`, `netsurveillance`, `dvr`, `nvr`, `camera` | `camera (realm)` |

The realm path is the only way to identify a camera whose firmware uses a generic web server (e.g. `nginx` or a bare `Webs`) but leaves a camera-specific realm string in its auth challenge.

### Signal 3: Status code + weak server

If none of the above match but the status is 401 and the server is one of the lightweight daemons common in embedded Linux (`mini_httpd`, `lighttpd`, `micro_httpd`), the host is flagged as `device login?` — likely a camera or router with default credentials worth trying.

### Authentication path selection

After fingerprinting, the auth scheme is determined from the `WWW-Authenticate` value:

```rust
host.auth_digest = r.status == 401 && ci_has(r.www_auth_str(), "digest");
host.auth_basic  = r.status == 401 && !host.auth_digest;
```

Digest takes priority because a camera that presents `WWW-Authenticate: Digest ...` will reject a Basic credential outright.

---

## HTTP Basic authentication

[RFC 7617](https://www.rfc-editor.org/rfc/rfc7617) (updated [RFC 2617](https://www.rfc-editor.org/rfc/rfc2617)) defines the Basic scheme. The credential is transmitted as:

```
Authorization: Basic base64("username:password")
```

Base64 encoding uses the standard alphabet defined in [RFC 4648 §4](https://www.rfc-editor.org/rfc/rfc4648#section-4) (`A-Z a-z 0-9 + /` with `=` padding). Echoputer implements this inline in `b64_userpass` — no external crate — processing the `user:pass` bytes 3 at a time into 4-character output groups:

```rust
// 3 input bytes -> 4 output chars
let x = ((raw[i] as u32) << 16) | ((raw[i+1] as u32) << 8) | (raw[i+2] as u32);
out[o]   = A[(x >> 18 & 63) as usize];
out[o+1] = A[(x >> 12 & 63) as usize];
out[o+2] = A[(x >>  6 & 63) as usize];
out[o+3] = A[(x       & 63) as usize];
```

Remainder bytes (1 or 2 trailing) are padded with `=`. The function writes into a 64-byte stack buffer. This is verified in the `networktest` build against five known-answer vectors including the RFC 7617 example (`Aladdin:open sesame` → `QWxhZGRpbjpvcGVuIHNlc2FtZQ==`).

Basic authentication transmits credentials in the clear (only base64-encoded, not encrypted). Since the camera scan targets plaintext HTTP on ports 80/8080, there is no TLS layer. This is inherent to the protocol and target environment.

---

## HTTP Digest authentication

[RFC 7616](https://www.rfc-editor.org/rfc/rfc7616) (superseding [RFC 2617 §3](https://www.rfc-editor.org/rfc/rfc2617)) defines the Digest scheme. Many IP cameras (notably Hikvision) use Digest because it avoids transmitting the password in any recoverable form. The full implementation lives in `src/radio/digest.rs`.

### MD5

The Digest computation at `qop=auth` / `algorithm=MD5` (the overwhelmingly common camera configuration) requires [MD5](https://www.rfc-editor.org/rfc/rfc1321). Echoputer contains a self-contained pure-Rust MD5 implementation with the standard 64-round Feistel structure, the 4 auxiliary functions (F/G/H/I), and the ABCD word rotation schedule. Inputs are padded to a multiple of 512 bits with the `0x80` / zero / bit-length scheme specified in RFC 1321 §3.1. Because credentials and URIs are short, the implementation pads into a heap `Vec` and processes a single 512-bit block in most cases.

The shift constants `S[64]` and additive constants `K[64]` (derived from `floor(abs(sin(i+1)) * 2^32)`) are stored as compile-time arrays. The MD5 implementation is validated against three RFC 1321 known-answer tests in the `networktest` build.

### Challenge parsing

A camera's `WWW-Authenticate: Digest ...` header carries the parameters the client needs to compute its response. The `parse_challenge` function in `digest.rs` extracts:

| Field | Typical content |
|---|---|
| `realm` | `"IPCamera"` (Hikvision), `"Login to DVR"`, etc. |
| `nonce` | Server-generated random value, hex-encoded |
| `qop` | `auth` or `auth,auth-int` |
| `opaque` | Optional opaque server value echoed back verbatim |

`find_value` walks the header byte-by-byte with a case-insensitive key match and a word-boundary check, handling both quoted (`"value"`) and unquoted bare-token values, as well as any ordering of the parameters.

### Response computation

Given the challenge, the `response_hex` function computes the Digest response following RFC 7616 §3.4:

```
HA1 = MD5(username ":" realm ":" password)
HA2 = MD5(method ":" request-uri)

# when qop=auth:
response = MD5(HA1 ":" nonce ":" nc ":" cnonce ":" "auth" ":" HA2)

# when qop absent:
response = MD5(HA1 ":" nonce ":" HA2)
```

The nonce-count `nc` is an 8-hex-digit counter incremented per request against the same nonce. Echoputer uses a fixed cnonce `0a4f113b` (a legitimate random value for session purposes). The `nc_hex` helper in `camscan.rs` formats the counter:

```rust
fn nc_hex(n: u32, buf: &mut [u8; 8]) -> &str {
    const H: &[u8; 16] = b"0123456789abcdef";
    for i in 0..8 { buf[7-i] = H[((n >> (i*4)) & 0xF) as usize]; }
    core::str::from_utf8(buf).unwrap_or("00000001")
}
```

The `build_header` function assembles the final `Authorization` value:

```
Digest username="admin", realm="IPCamera", nonce="<nonce>",
       uri="/", algorithm=MD5, response="<32-hex-chars>",
       qop=auth, nc=00000001, cnonce="0a4f113b"[, opaque="<opaque>"]
```

The full header value (all fields) fits within 512 bytes, which is the size of `authbuf` in `camscan.rs`. The fingerprint socket's tx buffer is 768 bytes to accommodate the Authorization line alongside the request line and fixed headers.

The implementation is validated in `networktest` against the RFC 2617 §3.5 worked example: user `Mufasa`, realm `testrealm@host.com`, password `Circle Of Life`, nonce `dcd98b7102dd2f0e8b11d0f600bfb0c093`, nc `00000001`, cnonce `0a4f113b` → `response = 6629fae49393a05397450978507c4ef1`.

---

## Phase 4: Default-credential ladder

The credential table is a module constant:

```rust
pub const CREDS: &[(&str, &str)] = &[
    ("admin", "admin"),
    ("admin", ""),
    ("admin", "12345"),
    ("admin", "123456"),
    ("admin", "password"),
    ("admin", "admin12345"),
    ("admin", "9999"),
    ("admin", "1111"),
    ("admin", "1234"),
    ("admin", "4321"),
    ("admin", "meinsm"),
    ("root", "root"),
    ("root", "admin"),
    ("root", "12345"),
    ("root", "pass"),
    ("root", "888888"),
    ("service", "service"),
    ("supervisor", "supervisor"),
    ("guest", "guest"),
    ("user", "user"),
];
```

These 20 pairs cover the factory defaults of the major camera brands. The ladder iterates `CREDS` for each 401 host and stops at the first credential that produces a 2xx or 3xx response.

**Basic path**: Each credential is base64-encoded by `b64_userpass` into a stack-local 64-byte token, then prefixed with `Basic ` and passed as the `auth` argument to `http_head`. The request byte layout is:

```
Authorization: Basic YWRtaW46YWRtaW4=\r\n
```

**Digest path**: Because the Digest nonce is single-use (or at minimum the nc must increment), the ladder first issues an unauthenticated `GET /` to obtain a fresh challenge, then iterates `CREDS`. For each credential it calls `response_hex` (which runs two or three MD5 operations), assembles the header with `build_header`, and passes the resulting `Authorization: Digest ...` string to `http_head`. The nonce-count does not reset between credential attempts (the same nonce is reused within one challenge fetch), so `nc` starts at `00000001` for the first attempt and increments if the nonce remains valid.

When a valid credential is found, `store_cred` writes `"user:pass"` into the 24-byte `cred` field of `CamHost`.

The firmware maintains a rotating ephemeral local port counter (`cred_lport`, starting at 61000, cycling back at 64000) to avoid using the same 4-tuple as a recently closed connection that might be in TIME_WAIT.

---

## Phase 5: JPEG snapshot to SD

Once the credential ladder completes, the sweep attempts to pull a JPEG frame from the first accessible camera and write it to `/SNAP.JPG` on the SD card. Only cameras that are both flagged `is_camera` and have a non-empty `cred` are attempted.

### Brand-to-path lookup

`snapshot_candidates(brand)` returns a prioritized list of snapshot CGI paths:

| Brand | Candidate paths (tried in order) |
|---|---|
| `Hikvision` | `/ISAPI/Streaming/channels/101/picture`, `/Streaming/channels/1/picture`, `/onvif-http/snapshot` |
| `Dahua` | `/cgi-bin/snapshot.cgi`, `/cgi-bin/snapshot.cgi?channel=1` |
| `Axis` | `/axis-cgi/jpg/image.cgi`, `/jpg/image.jpg` |
| `Reolink` | `/cgi-bin/api.cgi?cmd=Snap&channel=0&rs=1`, `/snap.jpg` |
| `Xiongmai/uc-httpd` | `/webcapture.jpg?command=snap&channel=0`, `/snapshot.cgi` |
| (generic) | `/snapshot.jpg`, `/cgi-bin/snapshot.cgi`, `/snap.jpg`, `/image/jpeg.cgi`, `/onvif-http/snapshot` |

The Hikvision ISAPI path is the ISAPI REST endpoint (`/ISAPI/Streaming/channels/<channelID>/picture`) documented in Hikvision's ISAPI protocol specification. The Dahua CGI path (`/cgi-bin/snapshot.cgi`) is the standard CGI endpoint on Dahua NVR/DVR/IPC firmware.

For each candidate path, `snap_one` calls `build_get_auth` to construct the correct auth header (Basic base64 or a fresh Digest response, with the nc counter incremented across attempts against the same nonce), then calls `snapshot_to_sd`.

---

## JPEG SOI validation

Before writing any data to the SD card, `snapshot_to_sd` validates that the response is actually a JPEG by checking the [JPEG Start-of-Image (SOI) marker](https://www.w3.org/Graphics/JPEG/itu-t81.pdf). The JPEG standard ([ITU-T T.81](https://www.w3.org/Graphics/JPEG/itu-t81.pdf), also [ISO/IEC 10918-1](https://www.iso.org/standard/18902.html)) defines that every valid JPEG file begins with the two-byte SOI marker `FF D8`, immediately followed by another marker byte that is always `FF`. In practice the first three bytes of any JPEG are `FF D8 FF`.

The firmware accumulates the first three body bytes before deciding:

```rust
let mut hdr = [0u8; 3];
let mut hdr_len = 0usize;
// inside the on_chunk closure:
if !decided {
    let take = (3 - hdr_len).min(chunk.len());
    hdr[hdr_len..hdr_len + take].copy_from_slice(&chunk[..take]);
    hdr_len += take;
    if hdr_len < 3 { return true; } // need more bytes
    decided = true;
    is_jpeg = hdr == [0xFF, 0xD8, 0xFF];
    if !is_jpeg { return false; } // an HTML error page — try next path
    // write the 3-byte header, then continue
}
```

This guards against a camera returning an HTML error page or a redirect on the snapshot path (which would be misinterpreted as image data without the check). Accumulating three bytes before deciding also handles the edge case of the first TCP segment containing fewer than three bytes.

After the SOI check passes, the closure writes each body chunk to the SD file incrementally via `embedded-sdmmc`. A sanity cap of 4 MB (`written < 4_000_000`) prevents runaway writes from a misbehaving camera. The file is only treated as a successful snapshot when `status == 200 && is_jpeg && complete && written > 0` — a truncated transfer (8-second read timeout expired) does not count as success and does not advance the result's `snap_bytes`.

---

## Chunked transfer-encoding decoding

Many embedded camera web servers transmit snapshots with `Transfer-Encoding: chunked` ([RFC 9112 §7.1](https://www.rfc-editor.org/rfc/rfc9112#section-7.1)) because they do not know the Content-Length of the JPEG until after encoding. The `Dechunk` state machine in `http.rs` de-frames chunked data incrementally from arbitrary TCP segment boundaries:

```
<hex-size>[;extension]\r\n
<data bytes>\r\n
...
0\r\n
\r\n      <- optional trailing headers; ignored here
```

State fields:

| Field | Purpose |
|---|---|
| `reading_size` | True while parsing the hex size line |
| `size_val` | Accumulated hex value of current chunk size |
| `size_ext` | True after `;` — extension text is ignored |
| `expect_lf` | Saw `\r`, expecting `\n` to complete the CRLF |
| `size_rem` | Bytes remaining in the current data chunk |
| `post_data` | After a data chunk: consuming the trailing `\r\n` |
| `done` | The zero-length terminator chunk was seen |

The implementation tolerates bare `\n` terminators (some embedded servers omit the `\r`), chunk extensions, and segments that split a chunk at any byte position. Once `done` is set, `http_get_stream` marks `complete = true` and terminates the read. The chunked de-framing means `on_chunk` always receives raw JPEG bytes, never chunk-size lines, so the SOI validator in `snapshot_to_sd` sees the image data directly.

The `Dechunk` implementation is validated in `networktest` by feeding `4\r\nWiki\r\n5;ext=1\r\npedia\r\n0\r\n\r\n` both in one call and byte-by-byte, verifying both yield `Wikipedia`.

---

## Phase 6: Interactive PTZ control

After `sweep` completes, the Hacking UI can launch `camscan::control(iface_sta, mac, ip4, port, brand, basic, digest, user, pass, vm, input)` for an interactive control session against the cracked camera. This function re-runs DHCP on the same station interface, then enters a command loop driven by the `input` closure:

```rust
pub enum CamCmd {
    Idle,
    Move(PtzDir),
    Snap,
    Quit,
}

pub enum PtzDir { Up, Down, Left, Right }
```

The `CamCtl` struct is passed to `input` each tick, carrying the live session state (phase, last PTZ result, bytes of last snapshot, move count). On `CamCmd::Move(dir)`, the firmware calls `ptz_move`; on `CamCmd::Snap`, it calls `snap_one` again to refresh `/SNAP.JPG`.

---

## Brand-to-CGI mapping

IP camera PTZ commands are not standardized at the HTTP CGI level. Each vendor or OEM implements its own CGI interface. Echoputer supports two families:

### Dahua `ptz.cgi`

Dahua NVR/DVR/IPC firmware exposes PTZ control at `/cgi-bin/ptz.cgi`. The command format:

```
GET /cgi-bin/ptz.cgi?action=start&channel=1&code=<Direction>&arg1=0&arg2=2&arg3=0
GET /cgi-bin/ptz.cgi?action=stop&channel=1&code=<Direction>&arg1=0&arg2=2&arg3=0
```

Direction codes are the strings `Up`, `Down`, `Left`, `Right`. Dahua PTZ uses a start/stop model: the start command begins continuous panning; the stop command halts it. The firmware sends start, holds for 250 ms (`Delay::new().delay_millis(250)`), then sends stop. If the stop command fails (stale nonce on a Digest camera, transient error), it retries once after 100 ms to prevent the camera from panning indefinitely:

```rust
let s1 = send(iface, device, sockets, lport, &stop);
if !(200..400).contains(&s1) {
    Delay::new().delay_millis(100);
    let _ = send(iface, device, sockets, lport, &stop);
}
```

Auth for Dahua PTZ is provided via the `Authorization` header (Basic or Digest), not in the query string.

### Foscam-clone `decoder_control.cgi`

A large number of budget IP cameras use firmware derived from Foscam's reference design or the GoAhead-Webs platform. These cameras expose:

```
GET /decoder_control.cgi?command=<N>&onestep=1&user=<user>&pwd=<pass>
```

Command codes: `0`=Up, `2`=Down, `4`=Left, `6`=Right. The `onestep=1` parameter triggers a momentary step nudge — no separate stop command is required. Credentials are embedded in the query string rather than the Authorization header. The firmware uses:

```rust
alloc::format!(
    "/decoder_control.cgi?command={cmd}&onestep=1&user={user}&pwd={pass}",
    cmd = match dir { Up=>0, Down=>2, Left=>4, Right=>6 },
)
```

### Brands where PTZ is not supported

`ptz_supported(brand)` returns false for Hikvision, Axis, Reolink, Boa embedded, Xiongmai/uc-httpd, and the generic realm-based detections. Those brands either require:

- Hikvision: ISAPI REST `PUT` with XML body (`/ISAPI/PTZCtrl/channels/1/continuous`)
- Axis: VAPIX `GET` with a session token obtained via RTSP or a separate auth step
- Reolink: JSON API over a session token

None of these are implemented. The UI displays `ptz: n/a` for these brands rather than attempting a command that will 401 or 404.

---

## ONVIF and why it is not used here

[ONVIF](https://www.onvif.org/) (Open Network Video Interface Forum) is an industry standard for IP camera interoperability, covering device discovery ([WS-Discovery](https://specs.xmlsoap.org/ws/2005/04/discovery/ws-discovery.pdf)), media streaming, PTZ control, and event handling over SOAP/XML ([ONVIF Core Specification](https://www.onvif.org/specs/core/ONVIF-Core-Specification.pdf), [ONVIF PTZ Service Specification](https://www.onvif.org/specs/srv/ptz/ONVIF-PTZ-Service-Spec.pdf)). ONVIF PTZ uses WS-Security SOAP messages — XML payloads with `UsernameToken` authentication or WS-Security SAML tokens. Parsing and generating XML in no_std Rust without an allocator-friendly XML library is prohibitively complex for firmware of this size. The `/onvif-http/snapshot` path appears in the Hikvision snapshot candidates because Hikvision cameras expose a plain HTTP GET snapshot endpoint at that path even when they otherwise speak ONVIF, so no SOAP is required for snapshot retrieval.

---

## Self-test coverage

The `networktest` feature (`src/apps/networktest.rs`) exercises the camera tooling on-device without a real network or AP:

| Test | What it covers |
|---|---|
| `classify_selftest` | 12 canned `(server, www_auth, status)` → `(is_camera, brand)` vectors including Hikvision App-webs, Dahua, GoAhead, uc-httpd, Boa, thttpd, realm-based, lighttpd 401, nginx negative, Apache negative, IIS negative |
| `b64_selftest` | 5 known-answer Basic base64 vectors |
| `snapshot_path_selftest` | All brand labels → non-empty candidate lists, each path absolute; unknown brand hits generic fallback |
| `ptz_selftest` | Brand capability gate; Dahua start/stop pair with direction codes; generic `decoder_control.cgi` onestep URL; unsupported brands yield `None` |
| `digest::selftest` | 3 MD5 known-answer tests (RFC 1321); RFC 2617 §3.5 worked example; challenge parse of a full `Digest realm=... nonce=... qop=... opaque=...` string |
| `http::networktest` (A5) | Chunked decoder: whole-feed and byte-by-byte both yield `Wikipedia` from `Wiki`+`pedia` chunks with extension |
| `probe_loopback_test` | Full `probe_concurrent` engine against smoltcp loopback: open (`:80`), closed RST (`:8080`), dead (ARP unresolved) — all three states classified correctly without WiFi |
| `loopback_roundtrip` | Full TCP round-trip (connect → GET → 401 parse) against a temporary in-firmware server socket on smoltcp loopback |

All tests run on-device. Only the WiFi association and DHCP steps require a real AP and are validated in the `selftest` build interactively.

---

## References

- [RFC 7617 — The 'Basic' HTTP Authentication Scheme](https://www.rfc-editor.org/rfc/rfc7617)
- [RFC 7616 — HTTP Digest Access Authentication](https://www.rfc-editor.org/rfc/rfc7616)
- [RFC 2617 — HTTP Authentication: Basic and Digest Access Authentication](https://www.rfc-editor.org/rfc/rfc2617) (original; superseded by RFC 7617/7616 but the §3.5 worked example is the canonical Digest test vector)
- [RFC 1321 — The MD5 Message-Digest Algorithm](https://www.rfc-editor.org/rfc/rfc1321)
- [RFC 7235 — Hypertext Transfer Protocol (HTTP/1.1): Authentication](https://www.rfc-editor.org/rfc/rfc7235)
- [RFC 7231 — HTTP/1.1 Semantics and Content (§7.4.2 Server header)](https://www.rfc-editor.org/rfc/rfc7231#section-7.4.2)
- [RFC 9112 §7.1 — HTTP/1.1 Transfer-Encoding: chunked](https://www.rfc-editor.org/rfc/rfc9112#section-7.1)
- [RFC 4648 — The Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648)
- [RFC 2131 — Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 2132 — DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132)
- [ITU-T T.81 / ISO/IEC 10918-1 — JPEG standard (SOI marker definition)](https://www.w3.org/Graphics/JPEG/itu-t81.pdf)
- [Wikipedia — JPEG (file format, marker structure)](https://en.wikipedia.org/wiki/JPEG)
- [ONVIF Core Specification](https://www.onvif.org/specs/core/ONVIF-Core-Specification.pdf)
- [ONVIF PTZ Service Specification](https://www.onvif.org/specs/srv/ptz/ONVIF-PTZ-Service-Spec.pdf)
- [smoltcp — no_std TCP/IP stack used by Echoputer](https://github.com/smoltcp-rs/smoltcp)
- [GoAhead Embedded Web Server](https://www.embedthis.com/goahead/)
- [Boa HTTP Server](http://www.boa.org/)
- [Wikipedia — MD5](https://en.wikipedia.org/wiki/MD5)
- [Wikipedia — Pan–tilt–zoom camera](https://en.wikipedia.org/wiki/Pan%E2%80%93tilt%E2%80%93zoom_camera)
