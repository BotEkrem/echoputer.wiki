# Hacking Suite Overview

The Hacking suite is Echoputer's built-in wireless security toolkit — a collection of 15 WiFi and BLE tools covering passive reconnaissance, active frame injection, WPA capture and offline cracking, captive portals, camera enumeration, and wardriving. Every tool runs entirely on-device in a no_std Rust environment without an OS, kernel sockets, or libpcap. The implementation is split across `src/apps/hacking.rs` (UI state machine), `src/apps/wiki.rs` (bilingual inline help), and the `src/radio/` family of modules (radio orchestration and protocol logic).

---

## Table of Contents

1. [Design Philosophy](#design-philosophy)
2. [The Radio Layer: esp-radio 0.18](#the-radio-layer-esp-radio-018)
3. [Hard Constraints That Shape Everything](#hard-constraints-that-shape-everything)
4. [The Difficulty Tier System](#the-difficulty-tier-system)
5. [Per-Tool Page Structure](#per-tool-page-structure)
6. [The Offensive-Confirmation Gate](#the-offensive-confirmation-gate)
7. [The Live Radar UI](#the-live-radar-ui)
8. [Tool Map](#tool-map)
9. [Heap Budget and Radio Mutual Exclusion](#heap-budget-and-radio-mutual-exclusion)
10. [References](#references)

---

## Design Philosophy

The suite was designed around three goals that pull in different directions:

**Educational scaffolding.** Tools are grouped by difficulty and each carries a bilingual built-in wiki so a student sees the theory before choosing to run anything. The difficulty colour (green/orange/red) mirrors the real-world risk profile: passive observation versus active noise versus disruptive or credential-capturing attacks.

**Honest capability.** Where the underlying platform has a hard limit — for example, the IDF blob rejecting deauth frame injection — the firmware surfaces that honestly in the on-screen result and in the per-tool wiki, rather than silently claiming success. The `sent` counter on the Deauth Done screen stays `0` on real hardware for exactly this reason.

**Self-containment.** The device carries its own wordlist, its own WPA crack engine (PBKDF2-HMAC-SHA1 → PTK → MIC verification), its own HTTP/1.0 client and camera fingerprinter, and its own captive-portal DNS+HTTP server. An external laptop is never required, though an optional [[Compute Offload Server]] exists for heavy hash workloads.

---

## The Radio Layer: esp-radio 0.18

### Physical Hardware

The M5Stack Cardputer ADV carries an [ESP32-S3](https://www.espressif.com/en/products/socs/esp32-s3) (Xtensa LX7 dual-core, 240 MHz). Its RF front-end covers **2.4 GHz only** — the single-band constraint discussed below. WiFi and Bluetooth 5 share the same antenna via a co-existence arbiter baked into the Espressif binary blob (the "IDF blob").

### The `Radio` Struct

All radio peripherals are owned by one `Radio` value in `src/radio/mod.rs`:

```rust
pub struct Radio {
    wifi_periph: Option<esp_hal::peripherals::WIFI<'static>>,
    wifi_ctrl:   Option<esp_radio::wifi::WifiController<'static>>,
    wifi_ifaces: Option<esp_radio::wifi::Interfaces<'static>>,
    ble_periph:  Option<esp_hal::peripherals::BT<'static>>,
    ble_conn:    Option<esp_radio::ble::controller::BleConnector<'static>>,
}
```

The `Option` fields reflect a key invariant: **WiFi and BLE cannot be active simultaneously**. `ensure_wifi()` tears down BLE before bringing WiFi up; `ensure_ble()` does the reverse. After a `deinit_wifi()` or `deinit_ble()` the peripheral handle is dropped (freeing its heap allocation), and on the next `ensure_*()` call the singleton peripheral is re-acquired with `unsafe { esp_hal::peripherals::WIFI::steal() }`. This is sound because the singleton is a global hardware resource — there is only one radio, and `Radio` is the sole owner.

### WiFi Bring-Up

WiFi starts in Station (STA) mode by default. The bring-up sequence inside `ensure_wifi()` calls `wifi::new(periph, Default::default())` returning `(WifiController, Interfaces)`, then `set_config(&Config::Station(StationConfig::default()))` which internally calls `esp_wifi_start()`. For active-AP tools (Evil Twin, Evil Portal) the mode is switched to `Config::AccessPoint(...)` and the controller is completely torn down and re-built because esp-radio's `set_config` panics on a dirty controller after a failed connect.

### Promiscuous Mode and the Sniffer

`esp_radio::wifi::sniffer::Sniffer` wraps the IDF function `esp_wifi_set_promiscuous(true)` ([ESP-IDF Programming Guide — Wi-Fi](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-guides/wifi.html)). In promiscuous mode every 802.11 frame the radio receives — regardless of BSSID — is delivered to a registered callback:

```rust
i.sniffer.set_receive_cb(detector_cb);
i.sniffer.set_promiscuous_mode(true)?;
```

The callback is a bare `fn` (no captured environment) because it is called from the WiFi task at interrupt priority. State is passed through `AtomicU32`/`AtomicBool` statics. Two separate callbacks are defined:

- `detector_cb` — parses the first byte (802.11 frame-control) to classify deauth (`0xC0`), disassoc (`0xA0`), and beacon (`0x80`) management frames and increments four atomic counters.
- `handshake_cb` — identifies EAPOL frames by their LLC/SNAP header (`0xAA 0xAA 0x03 … 0x88 0x8E`) and parses 4-way handshake messages (msg1–msg4), storing `ANonce`, `SNonce`, `MIC`, and optional PMKID into a static `HsState` cell.

### Raw Frame Injection

Raw TX rides on `Sniffer::send_raw_frame`, which wraps `esp_wifi_80211_tx`. The radio must be in promiscuous mode for the injection path to be active — that is why `arm_tx()` enables promiscuous mode even for tools that do not need promiscuous RX. Frame builders live in `src/radio/wifi_frames.rs` and produce correctly-formatted [IEEE 802.11-2020](https://standards.ieee.org/ieee/802.11/7028/) management frames:

```
Beacon:      FC=0x0080, DA=FF:FF:FF:FF:FF:FF, SA=fake_mac, BSSID=fake_mac
             Fixed params (timestamp, beacon interval, capability)
             SSID IE (tag 0, length, bytes)
             DSSS Parameter Set IE (tag 3, channel)

Probe Req:   FC=0x0040, DA=FF:FF:FF:FF:FF:FF, SA=random, BSSID=FF:…
             SSID IE, Supported Rates IE

Deauth:      FC=0x00C0, DA=FF:FF:FF:FF:FF:FF, SA=bssid, BSSID=bssid
             Reason code (2 bytes, LE)
```

A fake MAC for beacon spam and probe floods is derived deterministically from a sequence counter, producing plausible locally-administered unicast addresses.

### BLE

BLE is driven over a raw HCI transport through `BleConnector`, not through any GATT/profile stack. Passive scanning uses the standard HCI LE sequence:

```
HCI_Reset
HCI_LE_Set_Scan_Parameters  (passive scan, 60 ms interval, 60 ms window)
HCI_LE_Set_Scan_Enable      (enable, no duplicate filtering)
  ... collect LE_Advertising_Report events for 4 s ...
HCI_LE_Set_Scan_Enable      (disable)
```

Advertising names are extracted from the AD structure (type `0x09` = Complete Local Name, `0x08` = Shortened Local Name) inside `parse_ble_name()`. BLE spam rotates a fresh random MAC and a mode-specific payload on each advertisement burst, using `AdvNonconnInd` (non-connectable undirected) so no association attempt can succeed.

---

## Hard Constraints That Shape Everything

### 1. The IDF Blob Rejects Deauth Injection

The most important constraint is documented inline in `Radio::deauth()`:

```rust
// count only ACCEPTED injections. This IDF v5.5 blob rejects the deauth
// subtype (esp_wifi_80211_tx returns InvalidArguments), so `sent` stays 0
// on hardware — surfaced honestly on the Done screen + wiki.
if ifs.sniffer.send_raw_frame(true, &buf[..n], true).is_ok() {
    sent += 1;
}
```

`esp_wifi_80211_tx` validates the frame subtype before transmitting. Management frames of subtype `0xC0` (deauth) are blocked and the function returns `ESP_ERR_INVALID_ARG`. Disassociation frames (`0xA0`) are blocked by the same path. This is a deliberate blob-level restriction; it is not a software bug and cannot be worked around without replacing the binary WiFi blob.

**Consequence**: the Deauth tool displays an honest `sent: 0` result and the wiki explains this. All attacks that need clients to reconnect use **passive waiting** (the handshake sniffer waits for an organic reassociation) or **substitutes** that do not require deauth (the Evil Twin runs an access point that clients connect to voluntarily; PMKID Active solicits `msg1` by attempting a real association with a throwaway password).

The handshake capture function is annotated:

```rust
/// Capture a WPA 4-way handshake for `bssid`/`channel` (PASSIVE sniff — raw deauth
/// TX is rejected by this blob, so it waits for a client to (re)associate)
pub fn handshake_crack(...) -> Option<HsOutcome> {
```

### 2. The ESP32-S3 Is 2.4 GHz Only

Modern dual-band routers band-steer capable phones to their 5 GHz radio (IEEE 802.11ac/ax, channels 36–165). The Cardputer's radio cannot see or hear those frequencies. This has several practical consequences:

- **WiFi Scanner** shows only 2.4 GHz APs (channels 1–13 in the 2.4 GHz ISM band).
- **Evil Twin** runs on 2.4 GHz. A phone already associated to the 5 GHz BSSID of the same network will not see the rogue AP unless the real 5 GHz goes down, or unless the network does not broadcast on 2.4 GHz at all.
- **Handshake Capture** is limited to 2.4 GHz clients. In a lab environment this constraint is addressed by using 2.4 GHz-only clients (IoT devices, older laptops without band-steering configured).

The wiki text for each affected tool notes this limitation in both English and Turkish.

### 3. The Heap Budget

The ESP32-S3 has 512 KB of internal SRAM (of which the firmware itself, stack, and the Rust runtime consume a significant portion) plus external PSRAM on the Cardputer ADV. The WiFi blob and its buffers consume roughly 100–150 KB of heap when initialised; the BLE connector adds a similar allocation.

Because WiFi and BLE cannot coexist, the `Radio` struct enforces mutual exclusion through `ensure_wifi()`/`ensure_ble()`, each of which tears the other radio down first. When the user switches from BLE Spam to a WiFi tool (or vice versa), the old radio heap is freed before the new one is allocated.

Heavy apps (Game Boy emulator, audio Player) need the radio heap for their own buffers. `Radio::shutdown()` provides a clean teardown path:

```rust
pub fn shutdown(&mut self) {
    self.deinit_wifi();
    self.deinit_ble();
}
```

`main` calls this before launching the emulator or Player, and the radio re-initialises lazily when the Hacking suite is next entered.

---

## The Difficulty Tier System

Every tool is tagged with one of three difficulty levels defined in the `Diff` enum and the `Tool::difficulty()` method:

| Tier | Colour | Enum | Tools |
|---|---|---|---|
| Basic | Green (`#1D5E18` approx.) | `Diff::Basic` | WiFi Scanner, WiFi Analyzer, BLE Scanner, Deauth Detector, Wardrive |
| Intermediate | Orange | `Diff::Inter` | Beacon Spam, Probe Flood, BLE Spam, Evil Twin |
| Advanced | Red (`theme::DESTRUCTIVE`) | `Diff::Adv` | Deauth Flood, Handshake Capture, PMKID Active, Evil Portal, LAN Scan, Camera Finder |

The list view renders a coloured 4×4 pixel dot beside each tool name and a coloured section header (e.g. "Basic") above each group. Offensive tools (anything that transmits frames or connects to networks) show a red `ATK` badge on the right. The `Tool::offensive()` predicate returns `false` only for the five passive tools (`WifiScan`, `WifiAnalyze`, `BleScan`, `Detector`, `Wardrive`) — those bypass the confirmation gate.

The tier ordering is intentional: a student who starts at the top of the list encounters only read operations (scan, detect) before progressing to active noise (spam, flood) and finally to disruptive or credential-related operations.

---

## Per-Tool Page Structure

Selecting a tool from the list opens its **detail page**, which always presents two or three options:

```
[ Use   ]   → runs the tool (or opens the confirmation gate for offensive tools)
[ Wiki  ]   → inline bilingual help (scrollable, pre-wrapped for 240 px)
[ Settings] → per-tool configuration (hidden when the tool has none)
```

This three-option layout is hardcoded as `DETAIL_OPTS = 3` in `hacking.rs`. The `has_settings()` predicate reduces the count to 2 when a tool has no configurable state:

```rust
fn has_settings(self) -> bool {
    matches!(self, Tool::BeaconSpam | Tool::ProbeFlood | Tool::BleSpam | Tool::EvilPortal)
}
```

### Settings Screens

Tools with settings expose a `ToolCfg` view. The configurable rows are defined by `cfg_rows()`:

| Tool | Settings |
|---|---|
| Beacon Spam / Probe Flood | SSID name source (Random EN / Random TR / Custom), custom SSID prefix (16 B) |
| BLE Spam | Mode (Apple, Google, Microsoft, Samsung, etc. — cycled through `ble_spam::Mode::ALL`) |
| Evil Portal | AP name (24 B) |

Text fields use an inline `TextInput` view with a caps-toggle (`Aa` key cycles upper/lower) and backspace support. The WiFi password entry for Camera Finder and LAN Scan is a special case of the same text input, where `TAB` sets `wifi_crack = true` (attack mode: run the weak-password ladder) instead of joining with the typed password.

### The Inline Wiki

`src/apps/wiki.rs` exposes a single `get(t: Tool) -> &'static str` function that calls into the i18n system:

```rust
pub fn get(t: Tool) -> &'static str {
    match t {
        Tool::WifiScan  => i18n::t(wiki::WIFI_SCAN),
        Tool::Handshake => i18n::t(wiki::HANDSHAKE),
        // ... one arm per tool
    }
}
```

Each string is pre-wrapped to approximately 30 characters per line (the 240 px display at 6 px/character). The Wiki view scrolls the string line by line; the scroll state is stored in `Hacking::wiki_scroll`. The language switch (`i18n::t`) returns either the English or Turkish variant of the same string constant depending on the global language setting.

---

## The Offensive-Confirmation Gate

Any tool where `Tool::offensive()` returns `true` must pass through the `Confirm` view before `main` is told to execute it. The flow:

```
List → Detail → [Use selected] → Confirm screen → ENTER → dispatch() → Action::*
                                               ↘ any other key → stay on Confirm
```

The `Confirm` view renders the tool name, the word "ACTIVE ATTACK" in red, and the hint `ENTER: start   ESC: cancel`. There is no countdown or multi-key combination; a single ENTER press is enough. This is an intentional friction point, not a hard safety lock — the device is an educational tool and users are expected to understand what they are doing.

The dispatch result is one of the `Action` variants defined in `hacking.rs`:

```rust
pub enum Action {
    None,
    Redraw,
    Run(Tool),        // single-phase tools: scan, spam, detect
    ScanTargets,      // needs an AP picker first
    Deauth,
    EvilTwin,
    Handshake,
    NetScan,
    CamScan,
    CamCtl,
    Wardrive,
    Pmkid,
    Portal,
    BleSpam(ble_spam::Mode),
}
```

`main` receives an `Action` from `Hacking::on_key()` and drives the actual radio call (`Radio::deauth()`, `Radio::handshake_crack()`, etc.). The UI module has no direct access to the radio — it is pure state machine and drawing code.

---

## The Live Radar UI

The WiFi Scanner, BLE Scanner, and target-picker screens all use an animated radar display rather than a plain scrollable list. The radar runs at approximately 25 Hz driven by `Hacking::tick()`, which is called by `main`'s animation loop on every frame when the current view is `WifiList`, `BleList`, or `Targets`.

### Layout

The screen (240×135 px) is split:

- **Left half** (~90 px wide): the circular radar field, centred at `(RADAR_CX, RADAR_CY)`.
- **Right panel** (`PANEL_X` onward): text information for the currently-highlighted device (SSID/name, RSSI, estimated distance, channel/auth).

### Sweep Animation

Each tick increments `self.frame` (a `u32` wrapping counter). The sweep angle is `(frame * 6) % 360` degrees, producing one full rotation every 60 frames (~2.4 s at 25 Hz). `radar_frame()` draws the disc background, the range rings, and the sweep line.

### Blip Positioning

Each AP or BLE device is plotted in polar coordinates:

```rust
let (x, y) = polar(RADAR_CX, RADAR_CY,
                   rssi_frac(ap.rssi) * RADAR_R as f32,
                   addr_angle(&ap.bssid) + self.heading);
```

- **Angle** is derived from the BSSID/MAC address bytes (`addr_angle`) — a deterministic hash so the same device always appears in the same angular sector. This gives the radar a stable visual layout even as RSSI fluctuates.
- **Radius** is derived from RSSI via `rssi_frac()`, mapping the range −30 dBm (near centre) to −100 dBm (near edge) linearly. The estimated metric distance shown in the panel uses a free-space path loss approximation at 2.4 GHz.

### Gyro Rotation

When the BMI270 IMU is present (it is, on the Cardputer ADV — see [[Hardware and Pinout]]), the Z-axis gyroscope reading is integrated into a `heading` field each tick:

```rust
if libm::fabsf(yaw) > 5.0 {  // deadzone kills still-bias drift
    self.heading += yaw * 0.04; // dt ~= 40 ms
}
```

`heading` is added to every blip's angle, so rotating the physical device rotates the radar field to match. This lets the user point the device at a suspected source and read the nearest blips from the top of the radar.

### Staleness / `[OFF]`

On scanner views that continuously merge new scan results (`merge_ap()`, `merge_ble()`), every device's `age` counter is incremented at the start of each rescan (`begin_wifi_merge()`, `begin_ble_merge()`). Any device seen in the current scan has its `age` reset to 0. A device that has not been seen for `STALE_AGE = 3` consecutive full rescans is drawn as a dim single-pixel blip, and the info panel appends `[OFF]` to the RSSI readout.

---

## Tool Map

The full ordered list as displayed on the Hacking menu (from `LIST` in `hacking.rs`):

### Basic — Passive Reconnaissance

| Tool | `Tool` variant | Sibling page |
|---|---|---|
| WiFi Scanner | `WifiScan` | [[WiFi Recon and Spam]] |
| WiFi Analyzer | `WifiAnalyze` | [[WiFi Recon and Spam]] |
| BLE Scanner | `BleScan` | [[WiFi Recon and Spam]] |
| Deauth Detector | `Detector` | [[WiFi Recon and Spam]] |
| Wardrive | `Wardrive` | [[WiFi Recon and Spam]] |

**WiFi Scanner** calls `Radio::scan()` → `WifiController::scan_async()` with up to 64 results, sorted by RSSI. Results feed the radar.

**WiFi Analyzer** performs the same scan then renders a bar chart of per-channel AP count across channels 1–13. Channels 1, 6, and 11 (the three non-overlapping 802.11b/g channels as defined in [IEEE 802.11-2020 §17](https://standards.ieee.org/ieee/802.11/7028/)) are highlighted.

**BLE Scanner** switches the radio to BLE (`ensure_ble()`), runs a 4-second passive scan via HCI, and deduplicates results by 48-bit Bluetooth address. Named devices (those broadcasting an AD type `0x09` or `0x08` record) are highlighted in green on the radar.

**Deauth Detector** enables promiscuous mode and rotates through channels 1–13 (250 ms per channel, ~3.25 s total), counting deauth, disassoc, and beacon frames seen. A high deauth/disassoc count relative to beacons is a signal that another device may be running a deauth attack on this frequency band. The detector itself does not inject any frames.

**Wardrive** calls `Radio::run_wardrive()`, which loops: WiFi full scan → append new BSSIDs to `WARDRIVE.CSV` on SD; every third round it switches to BLE (`ble_scan()`), appends new BLE addresses, then switches back to WiFi. Each SD row contains BSSID/MAC, SSID/name, RSSI, channel/type, and timestamp.

### Intermediate — Active Noise and Lures

| Tool | `Tool` variant | Sibling page |
|---|---|---|
| Beacon Spam | `BeaconSpam` | [[WiFi Recon and Spam]] |
| Probe Flood | `ProbeFlood` | [[WiFi Recon and Spam]] |
| BLE Spam | `BleSpam` | [[WiFi Recon and Spam]] |
| Evil Twin | `EvilTwin` | [[Evil Twin and Deauth]] |

**Beacon Spam** calls `Radio::beacon_spam()` with the configured SSID list (16 hardcoded English or Turkish fakes, or a custom prefix) on a chosen channel. Each beacon uses a deterministic fake BSSID derived from a sequence counter. Beacon frames are accepted by `send_raw_frame` — unlike deauth, they are not blocked by the blob.

**Probe Flood** calls `Radio::probe_flood()`, sending probe-request frames with fake source MACs for each SSID in the list. Probe requests prompt nearby APs to respond with probe responses, generating management-frame noise and (in principle) coaxing hidden SSIDs out of access points that respond to directed probes ([IEEE 802.11-2020 §11.1.4](https://standards.ieee.org/ieee/802.11/7028/)).

**BLE Spam** calls `Radio::ble_spam(mode)` and continuously rotates random MACs while advertising in `AdvNonconnInd` mode. The selectable modes produce different advertising payloads that emulate specific vendor advertisement formats (Apple Continuity, Google Fast Pair, Microsoft Swift Pair, Samsung ADV, etc.), which may trigger popup notifications on nearby phones.

**Evil Twin** calls `Radio::run_evil_twin()`, which stands up a WPA2-PSK SoftAP with the cloned SSID on the same channel as the real AP. A throwaway password is used because the goal is to receive the connecting client's `msg2` EAPOL frame (which contains a MIC derived from the real passphrase), not to actually authenticate the client. The sniffer captures `msg2`; offline cracking then uses the known ANonce (injected as `EVIL_ANONCE = [0xA5; 32]`) to verify candidate passphrases without waiting for `msg1` from the real AP. See [[Evil Twin and Deauth]].

### Advanced — Disruptive, Capture, and Intrusion

| Tool | `Tool` variant | Sibling page |
|---|---|---|
| Deauth Flood | `Deauth` | [[Evil Twin and Deauth]] |
| Handshake Capture | `Handshake` | [[WPA Cracking]] |
| PMKID Active | `Pmkid` | [[WPA Cracking]] |
| Evil Portal | `EvilPortal` | [[LAN Scan and Captive Portal]] |
| LAN Scan | `NetScan` | [[LAN Scan and Captive Portal]] |
| Camera Finder | `CamScan` | [[Camera Tools]] |

**Deauth Flood** (`Radio::deauth()`) attempts to send deauth and disassociation frames in a 12-frame burst every tick. As noted above, the IDF blob rejects these subtypes and the injection count stays 0. The tool is included because it is educationally important to demonstrate the attack concept and to make the hardware constraint visible.

**Handshake Capture** (`Radio::handshake_crack()`) is a passive sniffer that parks on the target AP's channel and waits (up to ~2 minutes) for a client to run the [IEEE 802.11i](https://standards.ieee.org/ieee/802.11i/3127/) / [IETF RFC 4764](https://www.rfc-editor.org/rfc/rfc4764) 4-way EAPOL handshake. When `msg1 + msg2` are captured, offline cracking runs PBKDF2-HMAC-SHA1 (4096 iterations, as specified in [RFC 2898](https://www.rfc-editor.org/rfc/rfc2898)) over the built-in 18-entry weak-password list and optionally an SD-card wordlist. The MIC verification uses HMAC-SHA1 or HMAC-SHA256 depending on `key_ver`. A captured handshake is also serialised to hashcat `.hc22000` format for export to a [[Compute Offload Server]]. See [[WPA Cracking]].

**PMKID Active** (`Radio::pmkid_active()`) is a clientless WPA capture technique. Instead of waiting for a third-party client to connect, the device associates to the target AP with a throwaway password. The AP sends `msg1` of the 4-way handshake before the authentication fails, and `msg1` (when the AP includes it) carries an RSN PMKID in its RSN IE. The PMKID is defined as `HMAC-SHA1-128(PMK, "PMK Name" || AP_MAC || STA_MAC)` ([IEEE 802.11i §8.5.1.2](https://standards.ieee.org/ieee/802.11i/3127/)). Cracking only requires testing `HMAC-SHA1-128(PBKDF2(candidate, SSID), ...)` against the captured value, with no timing dependency on a second message. See [[WPA Cracking]].

**Evil Portal** (`Radio::run_portal()`) brings up an open SoftAP, serves a minimal DHCP response and a DNS server that resolves every name to the device IP, and then serves an HTTP page that accepts a username/password form submission — the classic captive-portal credential-harvest pattern. All components are implemented from scratch in `src/radio/portal.rs` using [smoltcp](https://github.com/smoltcp-rs/smoltcp) for the IP stack. See [[LAN Scan and Captive Portal]].

**LAN Scan** (`Radio::run_netscan()`) joins the target network (with a known password or via the 18-entry online-dictionary ladder), obtains a DHCP lease, then port-scans the detected gateway address. See [[LAN Scan and Captive Portal]] and [[Networking Internals]].

**Camera Finder** (`Radio::run_camscan()`) joins the target network, then concurrently sweeps the entire `/24` subnet with 16 simultaneous TCP connections, fingerprinting each responding host via HTTP Server headers and URI patterns. Recognised brands (Hikvision, Dahua, Foscam, Axis, etc.) are classified by `classify()` in `src/radio/camscan.rs`. Default credentials are tried using both HTTP Basic auth and Digest auth (with a hand-rolled MD5 + RFC 2617 implementation in `src/radio/digest.rs`). A JPEG snapshot is pulled to SD (`SNAP.JPG`) from the first camera that responds to a known snapshot URI. From the Done screen the user can press `C` to enter an interactive PTZ control mode (`run_camctl()`). See [[Camera Tools]].

---

## Heap Budget and Radio Mutual Exclusion

The `Radio` struct enforces a strict at-most-one radio policy. The call graph looks like this when a BLE tool follows a WiFi tool:

```
ensure_ble()
  └─ deinit_wifi()
       ├─ wifi_ifaces = None   (drops Interfaces, frees smoltcp + RX buffers)
       ├─ wifi_ctrl = None     (drops WifiController → esp_wifi_deinit → blob heap freed)
       └─ clear_link()         (clears the topbar connectivity indicator)
  └─ BleConnector::new(bt, ...)
```

And back to WiFi:

```
ensure_wifi()
  └─ deinit_ble()
       └─ ble_conn = None      (drops BleConnector → ble_deinit → HCI buffers freed)
  └─ wifi::new(WIFI::steal(), ...)
  └─ set_config(Station)
```

The `WIFI::steal()` and `BT::steal()` calls are sound because the `Radio` struct is the sole owner of these peripherals for the lifetime of the firmware, and `steal()` is only called after `deinit_*` has confirmed the previous driver is fully dropped.

The `wifi_connected()` global (`static WIFI_LINK: AtomicBool`) is the single point of truth for the topbar indicator. Every WiFi teardown path routes through `deinit_wifi()`, which calls `clear_link()` — there is no way for the indicator to show connected when the link is actually gone.

---

## References

- [IEEE 802.11-2020 — Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7028/)
- [IEEE 802.11i-2004 — Amendment 6: Medium Access Control (MAC) Security Enhancements](https://standards.ieee.org/ieee/802.11i/3127/)
- [RFC 4764 — The EAP-PSK Protocol](https://www.rfc-editor.org/rfc/rfc4764)
- [RFC 2898 — PKCS #5: Password-Based Cryptography Specification Version 2.0 (PBKDF2)](https://www.rfc-editor.org/rfc/rfc2898)
- [RFC 2104 — HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104)
- [RFC 2617 — HTTP Authentication: Basic and Digest Access Authentication](https://www.rfc-editor.org/rfc/rfc2617)
- [Wikipedia — Monitor mode](https://en.wikipedia.org/wiki/Monitor_mode)
- [Wikipedia — IEEE 802.11 frame types](https://en.wikipedia.org/wiki/802.11_Frame_Types)
- [Wikipedia — PBKDF2](https://en.wikipedia.org/wiki/PBKDF2)
- [Wikipedia — PMKID (Pairwise Master Key Identifier)](https://en.wikipedia.org/wiki/PMK-ID)
- [Wikipedia — Evil twin (wireless networks)](https://en.wikipedia.org/wiki/Evil_twin_(wireless_networks))
- [Wikipedia — Captive portal](https://en.wikipedia.org/wiki/Captive_portal)
- [Espressif ESP32-S3 Technical Reference Manual](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf)
- [Espressif ESP-IDF Programming Guide — Wi-Fi Driver](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-guides/wifi.html)
- [esp-radio crate (esp-rs)](https://github.com/esp-rs/esp-hal/tree/main/esp-radio)
- [smoltcp — a small TCP/IP stack](https://github.com/smoltcp-rs/smoltcp)
