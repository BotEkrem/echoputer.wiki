# Web UI

The Web UI is Echoputer's built-in file-management and system-monitoring dashboard.
It turns the Cardputer into an HTTP server on your local WiFi: you connect from any
browser on the same LAN and get a dark-themed, self-contained web page that lets you
browse the SD card, upload files (including drag-and-drop), download, delete,
create folders, and view live system metrics.  A secondary form lets you configure
the [[Compute Offload Server]] for WPA cracking.

The feature spans two source files:

| File | Role |
|---|---|
| `src/apps/webui.rs` | UI half — WiFi scanner, password entry, status screen |
| `src/radio/webui.rs` | Network half — DHCP, HTTP server, SD filesystem, sidecar index |

The static page the server sends is compiled into the binary as a `const` byte slice
via `include_bytes!("webui_dashboard.html")` at the bottom of `src/radio/webui.rs`.

---

## Background: HTTP, TCP, and a no_std server

### HTTP/1.1 in brief

[HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) is an ASCII-text-framed
request/response protocol carried over TCP.  A client sends a **request**:

```
GET /fs?path=%2FECHO HTTP/1.1\r\n
Host: 192.168.1.42\r\n
\r\n
```

The server reads bytes until it sees the double-CRLF (`\r\n\r\n`) that terminates
the header block, parses the method and path, then sends a **response** with its own
header block followed by a body:

```
HTTP/1.1 200 OK\r\n
Content-Type: application/json\r\n
Content-Length: 83\r\n
Connection: close\r\n
\r\n
{"path":"","entries":[...]}
```

`Connection: close` tells the browser the server will close the TCP connection after
each response; the browser then opens a new connection for the next request.  This
is the HTTP/1.0 style of operation and removes the need for keepalive state.

Echoputer sends `Connection: close` on every response (see the `send_headers`
function in `src/radio/webui.rs`) and explicitly calls `tcp::Socket::close()` after
`handle_request` returns.

### TCP in smoltcp

Echoputer does not use ESP-IDF's socket layer at all — it drives the WiFi silicon
directly through the `esp-radio` HAL, then runs
[smoltcp](https://github.com/smoltcp-rs/smoltcp) (a `no_std` embedded TCP/IP stack)
on top of the raw 802.11 frames.

The `WifiPhy` adapter (defined in `src/radio/portal.rs`) implements smoltcp's
`Device` trait, bridging between smoltcp and the `esp_radio::wifi::Interface` frame
queue.  The same adapter is used by the [[LAN Scan and Captive Portal]].

### Why one socket

The server creates a single `tcp::Socket` (4 KB RX + 4 KB TX buffers, heap-allocated
to avoid overflowing the task stack) and listens on port 80.  After each response the
socket is closed and immediately re-armed:

```rust
let _ = sockets.get_mut::<tcp::Socket>(http_h).listen(80);
```

A browser that issues two requests in quick succession may hit the socket in the
`TIME_WAIT` or `CloseWait` state.  The dashboard JavaScript handles this with a retry
loop (`getJSON` retries up to 6 times with 180 ms gaps) so sequential fetches — list
→ delete → list — always succeed.

---

## Architecture: two-module split

The feature is deliberately split at the network boundary.

### `src/apps/webui.rs` — UI state machine

This module contains only `embedded-graphics` drawing calls; it never touches
smoltcp or the SD card.  It is a plain Rust struct (`WebUi`) with three internal
views controlled by the `View` enum:

```rust
enum View { Scan, Password, Status }
```

`main.rs` owns the single `WebUi` instance and drives it through the following
lifecycle:

1. `webui.enter(&mut fbuf)` — clears the screen, shows "Scanning WiFi…"
2. `Radio::scan()` → `webui.begin_scan()` + `webui.push_ap(…)` per AP
3. `webui.show_list(&mut fbuf)` — interactive AP picker (up to 24 networks, 5 rows
   visible, scrollable)
4. If the selected network is secured, `View::Password` is shown with a clear-text
   field (backspace, caps-toggle via G0)
5. On `Action::Connect`, `main` calls `Radio::connect_sta()` then
   `Radio::serve_webui()`, feeding status back through a tick closure that calls
   `webui.draw_status()` at 150 ms intervals

**Remembered credentials.** Up to 8 previously-connected SSIDs are kept in
`/ECHO/DATA/WIFI.BIN` (a compact binary format described below).  At launch,
`radio::webui::load_creds()` reads them and `webui.add_known()` stores them in the
`[Cred; MAX_KNOWN]` array.  When the user selects a known SSID and it is secured,
the password field is pre-filled; the user can still edit it if the passphrase
changed.

### `src/radio/webui.rs` — network and SD layer

The public API surface is:

| Function | Called by |
|---|---|
| `serve(sta, mac, vm, sys, tick)` | `Radio::serve_webui` |
| `dhcp_only(sta, mac, tick)` | global internet-connect flow |
| `load_creds(vm, push)` | `main` on Web UI entry |
| `save_cred(vm, ssid, pw)` | `main` after a successful association |
| `read_root_file(vm, name, buf)` | WPA cracker (reads `WIFIPASS.TXT`) |
| `write_root_file(vm, name, bytes)` | WPA cracker (writes `HS22000.TXT`) |

`serve()` is marked `#[inline(never)]` to keep the `.text.main` section within the
Xtensa LX7's l32r literal-range limit (a 256 KB constraint on relative literal loads
in Xtensa ISA).

---

## Connection flow

### STA-mode association

The Web UI joins an existing infrastructure network as a station
([IEEE 802.11](https://en.wikipedia.org/wiki/IEEE_802.11) STA mode), not as a
SoftAP.  This is the opposite of the [[Evil Twin and Deauth]] and
[[LAN Scan and Captive Portal]] features, which create their own access points.

`Radio::connect_sta()` (in `src/radio/mod.rs`) calls `esp_radio`'s async
`connect_async()` with a 15-second deadline.  On success the global STA link state
is updated (shown in the topbar indicator across all apps).

### DHCP lease

[DHCP](https://www.rfc-editor.org/rfc/rfc2131) (Dynamic Host Configuration
Protocol) is how the device requests an IPv4 address from the router.

`serve()` boots a smoltcp `dhcpv4::Socket` on the fresh interface, then polls
`iface.poll()` in a tight loop until `dhcpv4::Event::Configured` arrives — at which
point the socket delivers the leased `IpCidr` (address + prefix length) and the
default gateway (router).  Both are applied to the smoltcp interface:

```rust
iface.update_ip_addrs(|a| { a.clear(); let _ = a.push(IpCidr::Ipv4(c.address)); });
if let Some(r) = c.router { let _ = iface.routes_mut().add_default_ipv4_route(r); }
```

The DHCP socket is then **removed** from the socket set (`sockets.remove(dhcp_h)`).
The lease is not renewed — the server is intended to run for a single session while
the user is watching, and on typical home routers a DHCP lease lasts 24 hours.

The timeout is 12 seconds.  If no lease arrives, `serve()` returns
`Phase::NoLease`.

Once DHCP completes, `main` reads the leased IP octets from `st.ip` and paints
`http://<ip>` in the accent colour on the Cardputer's screen.

---

## HTTP server internals

### Request parsing

`handle_request()` accumulates bytes from the TCP socket into a 1 KB heap-allocated
buffer until it finds the `\r\n\r\n` end-of-headers marker (`find4`).  If the
buffer fills up or 10 seconds pass without a complete header block, a 400 Bad Request
is returned.

The request line is parsed manually (no regex, no alloc per token):

```
METHOD SP PATH[?QUERY] SP HTTP-VERSION\r\n
```

Fields extracted:

- `is_post` — true if the line starts with `POST`
- `path` — byte slice up to the `?` or the trailing space
- `query` — byte slice after the `?`
- `content_len` — from the `Content-Length:` header (`header_usize`, case-insensitive)
- `fname` — from the custom `X-Filename:` header (`header_value`), used for uploads

### Routing table

| Method | Path | Handler |
|---|---|---|
| GET | `/` or `/index.html` | send static dashboard HTML |
| GET | `/api/sys` | `send_sys` — JSON system snapshot |
| GET | `/fs?path=…` | `send_listing` — JSON directory listing |
| GET | `/download?path=…` | `send_file` — streamed binary |
| GET | `/offload` | `send_offload_form` — HTML config form |
| POST | `/upload?path=…` | `recv_to_file` — streamed write to SD |
| POST | `/delete?path=…` | `fs_delete` |
| POST | `/mkdir?path=…` | `fs_mkdir` |
| POST | `/offload` | `save_offload` — URL-encoded form, save to SD |

Everything else returns 404.

### Response helpers

`send_headers()` emits the response status line and a fixed set of headers:

```
HTTP/1.1 200 OK\r\n
Content-Type: <type>\r\n
Content-Length: <n>\r\n
Connection: close\r\n
Access-Control-Allow-Origin: *\r\n
\r\n
```

`Access-Control-Allow-Origin: *` is included so that the dashboard JavaScript
(which runs in the browser's origin and targets the device's IP) is not blocked by
[CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS).

`send_all()` writes a byte slice in a loop, calling `iface.poll()` between writes
so smoltcp actually drains the socket buffer into the WiFi frame queue.  Without
inter-chunk polls the TX buffer would stall; large responses (the dashboard HTML,
file downloads) would never flush.

### Canned responses

Short, constant responses are stored as `&[u8]` literals:

```rust
const RESP_OK:  &[u8] = b"HTTP/1.1 200 OK\r\nContent-Length: 2\r\nConnection: close\r\nAccess-Control-Allow-Origin: *\r\n\r\nok";
const RESP_400: &[u8] = b"HTTP/1.1 400 Bad Request\r\nContent-Length: 0\r\nConnection: close\r\n\r\n";
const RESP_404: &[u8] = b"HTTP/1.1 404 Not Found\r\nContent-Length: 0\r\nConnection: close\r\n\r\n";
const RESP_500: &[u8] = b"HTTP/1.1 500 Error\r\nContent-Length: 0\r\nConnection: close\r\n\r\n";
```

---

## Dashboard: the static single-page app

The entire front-end is a single HTML file (`src/radio/webui_dashboard.html`)
compiled into the firmware as a `const DASHBOARD: &[u8] = include_bytes!(...)` array
— no web server infrastructure, no CDN, no external assets.

The browser receives it once per visit as a `text/html` response to `GET /`.  From
that point it drives the device entirely with `fetch()` calls (JSON APIs for listing
and mutations, a direct link for downloads).

### System stats panel

On load and every 10 seconds the JS calls `GET /api/sys`, which returns:

```json
{
  "heap_free": 123456, "heap_used": 78910, "heap_total": 202366,
  "uptime": 4321, "batt": 87,
  "mac": "AA:BB:CC:DD:EE:FF", "chip": "ESP32-S3"
}
```

The `SysSnapshot` struct is populated by `main.rs` before calling `serve()`, reading
heap metrics, uptime, and battery percentage from the HAL — the serve loop never
calls HAL functions directly, avoiding concurrency issues.

The panel renders five stat cards: **Heap** (with a proportional progress bar),
**Uptime** (HH:MM:SS), **Battery** (% or "USB"), **MAC address**, and **Chip**.

### File manager

The file manager starts at the SD root (`path = ""`).  Each folder navigation calls
`GET /fs?path=<encoded>`, which returns:

```json
{
  "path": "ECHO/DATA",
  "entries": [
    { "name": "WIFI.BIN", "long": "WIFI.BIN", "size": 210, "dir": false },
    { "name": "NAMES.IDX", "long": "NAMES.IDX", "size": 512, "dir": false }
  ]
}
```

The `name` field is always the 8.3 FAT short name (what is actually stored on the
card); `long` is the display name from the sidecar index (explained below), falling
back to `name` if no mapping exists.

Clicking a directory calls `enter(name)` in JS, appending to the `path` variable
and reloading.  The "↑ up one level" row pops the last component.

Clicking a file name triggers `GET /download?path=…`, which `send_file()` serves in
512-byte chunks, re-opening and seeking the file for each chunk (a simplification
that avoids holding a borrow across poll calls).

**Delete** sends `POST /delete?path=…`, **Create** sends
`POST /mkdir?path=<current>/<name>`, both followed by a directory reload.

### File upload

Upload uses the browser `Fetch` API with a `POST` to `/upload?path=<current-dir>`:

```javascript
await fetch("/upload?path=" + encodeURIComponent(path), {
  method: "POST",
  headers: { "X-Filename": f.name },
  body: f              // the File object is the raw body
});
```

The file's bytes are the **raw POST body** — not `multipart/form-data`.
The original filename is communicated separately in the custom `X-Filename` header.
This is simpler than multipart for an embedded parser: no boundary scanning, no
part headers, just `Content-Length` bytes of file data starting after the
`\r\n\r\n`.  See the section on multipart below for why that encoding was avoided.

Drag-and-drop is also supported: the page listens for `dragover` / `drop` events on
`window`, intercepts the first file from `e.dataTransfer.files`, and calls the same
`uploadFile(f)` function.  While a file is being dragged over the window, a full-
screen overlay (CSS `body.drag::after { content: "Drop to upload here" }`) provides
visual feedback.

On the server side, `recv_to_file()` writes the body in 1 KB chunks, polling smoltcp
between each chunk.  The timeout is 120 seconds to accommodate large files over a
slow connection.  On success it calls `index_append()` to record the 8.3 → long-name
mapping.

### URL encoding

Path parameters are [percent-encoded](https://www.rfc-editor.org/rfc/rfc3986#section-2.1)
by the JS (`encodeURIComponent`) and decoded on the server by `url_decode()`, which
handles `%HH` hex sequences and `+` → space.  The `PathIter` struct iterates
`/`-separated path components, skipping `.` and `..` to prevent directory traversal.

---

## The 8.3 / LFN problem and the sidecar index

### FAT filesystem and 8.3 names

The FAT filesystem — originally [FAT12](https://en.wikipedia.org/wiki/File_Allocation_Table#FAT12)
on early DOS, later [FAT16](https://en.wikipedia.org/wiki/File_Allocation_Table#FAT16)
and [FAT32](https://en.wikipedia.org/wiki/File_Allocation_Table#FAT32) — stores
filenames in directory entries of exactly 11 bytes: 8 bytes for the base name and
3 bytes for the extension, both uppercase ASCII, no spaces, no Unicode.  This is
known as the **8.3 short name** format.  The constraint dates to MS-DOS 1.0 (1981).

Microsoft introduced **Long File Name (LFN)** support in Windows 95 via a
backward-compatible extension ([VFAT](https://en.wikipedia.org/wiki/VFAT)): long
names are stored in extra "LFN directory entries" that precede the real 8.3 entry
and are invisble to old FAT drivers that don't understand them.  Each LFN entry
stores 13 UTF-16 characters; a name of up to 255 characters needs up to 20 LFN
entries.  The LFN spec is documented in the
[Microsoft Extensible Firmware Initiative FAT32 File System Specification](https://download.microsoft.com/download/1/6/1/161ba512-40e2-4cc9-843a-923143f3456c/fatgen103.doc).

### The embedded-sdmmc limitation

Echoputer uses
[embedded-sdmmc](https://crates.io/crates/embedded-sdmmc) 0.9 as its SD card
driver.  This crate reads LFN entries so it can display long names when iterating
a directory, but it **cannot create** LFN entries — any new file or directory it
creates gets only an 8.3 short name.  This is documented in the crate and is a
deliberate scope choice for the embedded use-case.

The consequence: when a user uploads `holiday_photo_2025.jpg`, the file must be
stored as something like `HOLIDAY_.JPG` on the card.

### The `coerce_83` function

`recv_to_file()` calls `coerce_83(fname, &mut nm)` to produce a valid 8.3 name from
the original:

```rust
fn coerce_83(src: &[u8], out: &mut [u8]) -> usize {
    let dot = src.iter().rposition(|&b| b == b'.');
    let (base, ext) = match dot { Some(d) => (&src[..d], &src[d+1..]), None => (src, &[]) };
    let mut n = 0;
    for &b in base.iter().filter(|&&b| b.is_ascii_alphanumeric()).take(8) {
        out[n] = b.to_ascii_uppercase(); n += 1;
    }
    if n == 0 { out[0] = b'F'; n = 1; }   // ensure non-empty base
    if !ext.is_empty() {
        out[n] = b'.'; n += 1;
        for &b in ext.iter().filter(|&&b| b.is_ascii_alphanumeric()).take(3) {
            out[n] = b.to_ascii_uppercase(); n += 1;
        }
    }
    n
}
```

Rules applied:

1. Find the last `.` to split base and extension.
2. Keep only ASCII alphanumeric characters, truncating the base to 8 and extension
   to 3 characters.
3. Convert to uppercase (FAT directory entries are uppercase by convention).
4. If the base would be empty after filtering, substitute `F`.

This means two files with the same base truncation would collide — the implementation
does not generate the `~1` / `~2` numeric tails that Windows uses.  For the Web UI
use-case (educational lab files with deliberately distinct names) this is acceptable.

### `NAMES.IDX` — the sidecar index

After writing the file, `index_append()` appends a tab-separated line to
`/ECHO/DATA/NAMES.IDX`:

```
SHORT83 <TAB> Original long name.ext <LF>
```

For example:

```
HOLIDAY_.JPG	holiday_photo_2025.jpg
PRESNTTN.PPT	Presentation - Final v3.pptx
```

When `send_listing()` responds to `GET /fs`, it:

1. Calls `index_load()` to read the entire `NAMES.IDX` file into a 2 KB heap buffer.
2. For each directory entry, calls `index_lookup(idx_buf, short_name)` to scan the
   buffer line by line for a matching short name.
3. Emits both `"name"` (the 8.3 short name, used for download/delete URLs) and
   `"long"` (the display name) in the JSON.

The browser always uses the 8.3 `name` for API calls (`/download`, `/delete`), so
round-trips through the server always use the name the card actually stores.  Only
the displayed label in the `<a>` and `<td>` elements uses the long name.

The index is append-only and lives entirely in `/ECHO/DATA/` on the card, which is
the application's private data directory.  A PC that inserts the card sees only the
8.3 names in the root and subdirectories, and the `ECHO/DATA/NAMES.IDX` text file
— the card remains a standard FAT volume.

Other parts of the firmware (e.g., the [[Game Boy Emulator]] ROM scanner) enumerate
by 8.3 name too, so the index has no effect on them.

---

## Why not multipart/form-data?

[RFC 2046 multipart/form-data](https://www.rfc-editor.org/rfc/rfc2388) (as used by
browser `<form enctype="multipart/form-data">`) wraps each field in a MIME part with
its own headers, separated by a boundary string chosen by the browser:

```
--boundary7ma4YWxkTrZu0gW\r\n
Content-Disposition: form-data; name="file"; filename="holiday.jpg"\r\n
Content-Type: image/jpeg\r\n
\r\n
<binary data>
--boundary7ma4YWxkTrZu0gW--\r\n
```

Parsing this on an embedded system in `no_std` requires:

- Extracting the boundary token from the `Content-Type` request header.
- Scanning the binary body for boundary occurrences (which could collide with the
  file's actual bytes if implemented incorrectly without `--` prefix matching).
- Parsing part-level `Content-Disposition` headers to recover the filename.
- Handling the epilogue `--boundary--` terminator.

Echoputer sidesteps all of this by using a plain binary POST body (the file bytes
verbatim) and conveying the filename in the separate `X-Filename` header.  The
server reads `Content-Length` bytes from the socket and writes them directly to SD
with no re-framing.  This saves several hundred bytes of code and eliminates an
entire class of parsing edge-cases.

---

## Offload configuration form

`GET /offload` serves a small HTML form pre-populated from the current
`OffloadCfg` (read from `/OFFLOAD.CFG` on the SD card, a `key=value` text file).
The form fields map to:

| Field | OffloadCfg field | Purpose |
|---|---|---|
| `host` | `host` | IP of the crack server |
| `port` | `port` | TCP port (default 9000) |
| `psk` | `psk` | HMAC-SHA256 shared key |
| `uplink` | `uplink_ssid` | WiFi SSID for reaching the server |
| `upass` | `uplink_pass` | WiFi password for the uplink |

`POST /offload` reads the `application/x-www-form-urlencoded` body (`form_value()`
handles `%`-decoding and `+` → space), calls the `OffloadCfg` setters, and saves
back to SD with a `303 See Other` redirect to `GET /offload`.

Stored values are HTML-escaped through `html_attr()` before interpolation into the
`value="…"` attributes, preventing a stored quote or angle-bracket from breaking the
form structure on re-open (stored-value XSS is a real class of vulnerability even
in local-only tools — see [OWASP: Cross-site Scripting](https://owasp.org/www-community/attacks/xss/)).

---

## Saved WiFi credentials: `WIFI.BIN`

Credentials are stored at `/ECHO/DATA/WIFI.BIN` in a compact binary format.
Records are concatenated with no separator:

```
ssid_len (1 byte) | ssid bytes | pw_len (1 byte) | pw bytes
```

The file holds up to approximately 10 networks within the 1200-byte buffer
(`CRED_BUF`).  On a successful connection `save_cred()` reads the existing file,
drops the entry for the same SSID if present, appends the new entry at the end, and
rewrites the entire file — this keeps entries in most-recently-used order.

This format is invisible to FAT-aware tools (it is just a binary blob) and the file
is in the `ECHO/DATA` directory, not the root.

---

## Memory management and stack discipline

The ESP32-S3's esp-rtos gives the radio task a stack of roughly 51 KB on the
RAM-tight `emugbc` build (which co-resides with the Game Boy Color emulator).  The
serve path is the deepest Rust call chain in the firmware:

```
serve() → handle_request() → send_listing() / recv_to_file() / …
```

Several arrays that would naturally live on the stack are instead heap-allocated to
avoid overflows:

- `http_rx` / `http_tx` (4 KB each) — TCP socket ring buffers, `Box<[u8]>`
- `head` (1 KB) — request header accumulation buffer, `Box<[u8]>`
- `names` / `nlens` / `sizes` / `dirs` (≈ 1.2 KB) — per-entry listing tables,
  `Box<[…]>`
- `idxbuf` (2 KB) — sidecar index load buffer, `Box<[u8]>`

The `#[inline(never)]` attribute on `serve()` keeps the function as a separate
symbol in `.text`, preventing the Xtensa linker from folding its literal pool into
`.text.main` and breaking the l32r range limit.

---

## Tick callback and UI repaint

`serve()` accepts a `tick: impl FnMut(&ServeState) -> bool` closure.  Every 150 ms
it calls `tick(&st)`; if the closure returns `false`, the serve loop exits and the
TCP socket is aborted.

`main.rs` provides the closure, which:

1. Checks whether the user pressed G0 (abort key).
2. Calls `webui.draw_status(&mut fbuf, phase)` to repaint the on-device screen.

The `ServeState` carries `phase` (`Dhcp` / `Serving` / `NoLease`), the leased IP
as `[u8; 4]`, and a `hits: u32` request counter displayed on the status screen.

During `Phase::Serving` the Cardputer shows the dashboard URL in the accent colour,
e.g. `http://192.168.1.42`, plus the current request count.

---

## `PathIter` and directory traversal safety

`PathIter` splits a path on `/` and yields non-empty, non-dot, non-dotdot
components as `&str` slices.  It skips `.` and `..` silently:

```rust
if s == "." || s == ".." { return self.next(); }
```

This prevents requests like `/download?path=/../../../etc/passwd` from escaping the
SD card's root directory — all `cd` calls go strictly forward into subdirectories.
There is no `..` navigation on the server side; the browser does its own up-navigation
by popping the JS `path` string and re-fetching.

---

## References

- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — HTTP message syntax and routing
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — status codes, headers, methods
- [RFC 2131 — DHCP](https://www.rfc-editor.org/rfc/rfc2131) — Dynamic Host Configuration Protocol
- [RFC 3986 — URI Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — percent-encoding (§ 2.1), query component (§ 3.4)
- [RFC 2388 — multipart/form-data](https://www.rfc-editor.org/rfc/rfc2388) — browser file-upload encoding (used as contrast, not implemented)
- [RFC 3875 — The Common Gateway Interface](https://www.rfc-editor.org/rfc/rfc3875) — `application/x-www-form-urlencoded` field encoding
- [Microsoft FAT32 File System Specification](https://download.microsoft.com/download/1/6/1/161ba512-40e2-4cc9-843a-923143f3456c/fatgen103.doc) — 8.3 short names and VFAT LFN extension
- [Wikipedia — File Allocation Table](https://en.wikipedia.org/wiki/File_Allocation_Table) — history of FAT12/16/32 and the 8.3 format
- [Wikipedia — VFAT](https://en.wikipedia.org/wiki/VFAT) — Long File Name extension mechanism
- [Wikipedia — IEEE 802.11 (Wi-Fi)](https://en.wikipedia.org/wiki/IEEE_802.11) — station (STA) vs. access point (AP) modes
- [smoltcp documentation](https://docs.rs/smoltcp) — `no_std` TCP/IP stack used by Echoputer
- [embedded-sdmmc crate](https://crates.io/crates/embedded-sdmmc) — FAT SD card driver (0.9, read-LFN, write-8.3-only)
- [OWASP: Cross-site Scripting (XSS)](https://owasp.org/www-community/attacks/xss/) — background on the stored-value XSS class mitigated by `html_attr()`
- [MDN Web Docs — CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — why `Access-Control-Allow-Origin: *` is needed for cross-origin `fetch()`
