# WiFi Recon and Spam

This page covers every passive-recon and active-noise tool that operates at the 802.11 management-frame and BLE advertising layers in Echoputer. Together they form the bottom rung of the [[Hacking Suite Overview]]: observe the RF environment, build an inventory, then optionally fill the air with synthetic traffic for educational demonstrations.

All code lives under `src/radio/` and is orchestrated through the single `Radio` struct defined in `src/radio/mod.rs`. The `Radio` value owns the `WIFI` and `BT` peripheral tokens and enforces the hardware constraint that the two radios are mutually exclusive: `ensure_wifi()` calls `deinit_ble()` first, and vice versa.

---

## Background: the 802.11 Management Plane

The [IEEE 802.11 standard](https://en.wikipedia.org/wiki/IEEE_802.11) divides frames into three types distinguished by the two-bit **Type** field in byte 0 of the Frame Control word:

| Type bits | Name | Purpose |
|-----------|------|---------|
| `00` | Management | Network discovery, association, authentication, disconnection |
| `01` | Control | ACKs, RTS/CTS, PS-Poll |
| `10` | Data | Payload carrying LLC/SNAP frames (IP, EAPOL, …) |

Management frames are never encrypted by the base standard (802.11w/PMF adds optional protection, but it is rare on consumer gear). Every node in range receives and processes them, which makes them both useful for passive sensing and dangerous for spoofing.

A standard management frame header is 24 bytes:

```
Offset  Len  Field
0       1    FC byte 0: type/subtype (top 4 bits = subtype, bits[3:2] = type 0b00)
1       1    FC byte 1: flags (ToDS, FromDS, retry, power-mgmt, …)
2       2    Duration / ID
4       6    Address 1 — Receiver (DA)
10      6    Address 2 — Transmitter (SA)
16      6    Address 3 — BSSID
22      2    Sequence Control (fragment + sequence number)
24      …    Frame body (type-specific)
(tail)  4    FCS — appended by hardware; not visible to the driver
```

Echoputer's `src/radio/wifi_frames.rs` implements a zero-allocation cursor builder (`Cur`) that writes exactly this layout. The `header()` helper sets bytes 0–23; each frame-type function then appends its own body.

---

## Passive Recon

### WiFi Scan — AP Inventory by RSSI

**Standard: active scan.** A station transmits a [Probe Request](https://en.wikipedia.org/wiki/IEEE_802.11#Management_frames) on each channel, waits for Probe Responses from APs, then collects Beacon frames already in the air. The result is a list of BSSIDs with SSID, channel, security mode, and RSSI.

**Implementation.** `Radio::scan()` delegates to `scan_cfg()` with a `ScanConfig` requesting up to 64 APs:

```rust
pub fn scan(&mut self) -> Option<Vec<ScannedAp>> {
    use esp_radio::wifi::scan::ScanConfig;
    self.scan_cfg(ScanConfig::default().with_max(64))
}
```

`scan_cfg()` calls `embassy_futures::block_on(c.scan_async(&cfg))`, which drives the IDF scan state machine inside the esp-radio 0.18 blob. Results are sorted by `signal_strength` (descending) so the strongest AP is first — directly useful for radar distance ranking.

The returned `ScannedAp` struct carries:

```rust
pub struct ScannedAp {
    pub ssid: String,
    pub bssid: [u8; 6],
    pub rssi: i8,       // dBm, negative; closer to 0 = stronger
    pub channel: u8,    // 1–13 (2.4 GHz) on this hardware
    pub auth: &'static str, // "open", "WEP", "WPA", "WPA2", "WPA3", …
}
```

The `auth` field is produced by `auth_label()`, which maps `esp_radio::wifi::AuthenticationMethod` variants to human-readable strings. The radar uses a faster variant, `scan_channel(ch)`, which scans a single channel in ~150 ms versus the full ~500 ms sweep.

Before every scan, `scan_cfg()` explicitly disables promiscuous mode:

```rust
let _ = i.sniffer.set_promiscuous_mode(false);
```

This is defensive: the deauth detector leaves the sniffer in promiscuous mode and a scan while promiscuous produces undefined results in the esp-wifi blob.

### WiFi Analyzer — Channel Histogram

The WiFi Analyzer app runs repeated calls to `Radio::scan()` and accumulates the AP counts per channel (1–13). This gives a live histogram showing which channels are congested — directly applicable to understanding channel interference in the 2.4 GHz ISM band where [channels 1, 6, and 11 are the only non-overlapping 20 MHz channels in the 802.11b/g/n plan](https://en.wikipedia.org/wiki/List_of_WLAN_channels#2.4_GHz_(802.11b/g/n/ax)).

### BLE Scan — Passive Observer

**Standard: LE passive scan.** The [Bluetooth Core Specification](https://www.bluetooth.com/specifications/specs/core-specification/) defines the LE scanning procedure in Volume 6. In passive mode the scanner listens for ADV_IND, ADV_NONCONN_IND, and ADV_SCAN_IND PDUs without sending SCAN_REQ back to advertisers. Each advertising report arrives as an HCI `LE Meta` event with subevent `LE Advertising Report` (subevent code 0x02).

**Implementation.** `Radio::ble_scan()` drives the `BleConnector` over its raw HCI transport (`bt_hci::transport::Transport`):

1. `HCI Reset` — clears any leftover controller state.
2. `LE_Set_Scan_Parameters` — passive scan (`LeScanKind::Passive`), 60 ms interval, 60 ms window, public own address, no filter.
3. `LE_Set_Scan_Enable(true, false)` — start, no duplicate filtering.
4. Read HCI events in a 4-second `embassy_futures::select` loop: each `LeAdvertisingReport` is unwrapped and its address deduped into a `Vec<ScannedBle>` (max 64 entries); the strongest RSSI wins for repeated addresses; `parse_ble_name()` extracts AD type 0x09 (Complete Local Name) or 0x08 (Shortened Local Name) from the AD payload.
5. `LE_Set_Scan_Enable(false, false)` — stop.

```rust
pub struct ScannedBle {
    pub addr: [u8; 6],
    pub rssi: i8,
    pub name: Option<String>,
}
```

The BLE scan runs on a separate hardware path (the `BT` peripheral, `BleConnector`) and requires `deinit_wifi()` first, because the ESP32-S3's coexistence controller cannot run both simultaneously in this driver version.

The wardrive loop integrates BLE scanning every third round (`st.rounds % 3 == 2`) to reduce the WiFi↔BLE re-init churn: two WiFi rounds, one BLE+WiFi round.

### Deauth Detector — Promiscuous Management-Frame Counter

**What it detects.** [Deauthentication frames](https://en.wikipedia.org/wiki/Wi-Fi_deauthentication_attack) (subtype 12, FC byte `0xC0`) and disassociation frames (subtype 10, FC byte `0xA0`) are management frames an AP or client sends to terminate an association. Because the standard 802.11 management plane lacks mandatory authentication (without 802.11w/PMF), any station can forge either frame and broadcast it to disconnect every client on a BSS — a trivial denial-of-service technique. Elevated counts of these frames in the air indicate an active attack or a misbehaving device.

**Implementation.** `Radio::detect()` uses the esp-radio sniffer interface to install a bare `fn` receive callback (`detector_cb`) and enables promiscuous mode, then dwell 250 ms on each of channels 1–13 (3.25 seconds total):

```rust
fn detector_cb(pkt: esp_radio::wifi::sniffer::PromiscuousPkt<'_>) {
    DET_FRAMES.fetch_add(1, Ordering::Relaxed);
    let data = pkt.data;
    if !data.is_empty() {
        let fc = data[0];
        if fc & 0x0C == 0x00 {          // management frame (type bits = 00)
            match fc & 0xF0 {           // subtype in high nibble
                0xC0 => DET_DEAUTH.fetch_add(1, Ordering::Relaxed),
                0xA0 => DET_DISASSOC.fetch_add(1, Ordering::Relaxed),
                0x80 => DET_BEACON.fetch_add(1, Ordering::Relaxed),
                _ => 0,
            };
        }
    }
}
```

The callback is a bare `fn` with no captures: the only way to share state with the caller is through `static AtomicU32` counters (`DET_DEAUTH`, `DET_DISASSOC`, `DET_BEACON`, `DET_FRAMES`), which are reset at the start of each run. After the channel sweep the counters are snapped into a `DetResult` and promiscuous mode is turned off.

The check `fc & 0x0C == 0x00` isolates the two Type bits (bits 3:2 of the first FC byte) and confirms this is a management frame before testing the subtype (bits 7:4). Beacon frames (subtype 8, `0x80`) are also counted as a sanity signal — if `frames` rises but `beacon` stays zero something is wrong with the RX path.

The result type:

```rust
pub struct DetResult {
    pub deauth: u32,
    pub disassoc: u32,
    pub beacon: u32,
    pub frames: u32,
}
```

### Wardrive — SD-Backed RF Inventory

**What wardriving is.** [Wardriving](https://en.wikipedia.org/wiki/Wardriving) is the practice of scanning for wireless access points while in motion, traditionally recording position via GPS. The term originates from "wardialing" (scanning telephone numbers) and was popularised in the early 2000s. Modern tools such as [WiGLE](https://wigle.net/) aggregate crowdsourced GPS-tagged scans into global AP maps. Echoputer has no GPS, so the implementation is a **signal/inventory log**: it records every newly-seen BSSID/BLE address with its first-seen RSSI, channel, and encryption type, but no position. This is still useful for inventorying a building's RF landscape or tracking how many networks a device passes.

**Implementation.** `Radio::run_wardrive()` (in `mod.rs`, backed by `src/radio/wardrive.rs`) runs a continuous loop:

1. On entry, `wardrive::init()` creates or truncates `WARDRIVE.CSV` at the SD root and writes the header line.
2. Each round calls `Radio::scan()` (full 64-AP sweep). Any BSSID not yet in the in-memory `seen: Vec<[u8; 6]>` (capped at 2048) is appended to a string chunk, then `wardrive::append()` writes that chunk to the file.
3. Every third round calls `Radio::ble_scan()`. New BLE addresses feed a parallel `seen_ble` vector and a second append call.
4. The `tick` closure drives the UI counter display and returns `false` to stop.

The CSV schema (defined in `wardrive::csv_header()`):

```
type,bssid,name,rssi,channel,enc
AP,aa:bb:cc:dd:ee:ff,"My Network",-62,6,WPA2
BLE,de:ad:be:ef:00:01,"Mi Band",-70,,
```

All string fields are RFC 4180-style quoted (`csv_field()`): internal quotes are doubled, control characters (CR, LF, etc.) are silently dropped so a crafted SSID cannot inject extra CSV rows or corrupt the file. BLE rows leave `channel` and `enc` blank (two trailing commas) since those fields are not meaningful for BLE advertisers.

The file is opened in `ReadWriteCreateOrAppend` mode for every append, which flushes and closes cleanly — important on FAT12/16 over SPI where an unclean close loses data.

---

## Active Noise

### Beacon Spam — Synthetic AP Flood

**What a beacon is.** An 802.11 [Beacon frame](https://en.wikipedia.org/wiki/Beacon_frame) (management subtype 8, FC byte `0x80`) is transmitted by an AP approximately every 100 time units (TU; 1 TU = 1024 µs, so ~102.4 ms) on its operating channel. Any station scanning that channel receives the beacon and adds the AP to its network list. A beacon carries tagged information elements (IEs), the most important being:

| IE Tag | Name | Purpose |
|--------|------|---------|
| 0x00 | SSID | Network name (0–32 bytes) |
| 0x01 | Supported Rates | PHY rates the AP supports |
| 0x03 | DS Parameter Set | Current channel number |
| 0x30 | RSN (WPA2) | Cipher suites and AKMs |

**Frame builder.** `wifi_frames::beacon()` in `src/radio/wifi_frames.rs` writes the complete on-air frame with zero allocation:

```rust
pub fn beacon(buf: &mut [u8], bssid: [u8; 6], ssid: &[u8], channel: u8, privacy: bool) -> usize {
    let mut c = Cur::new(buf);
    header(&mut c, 0x80, BROADCAST, bssid, bssid);  // DA = broadcast
    c.bytes(&[0; 8]);          // timestamp (hardware fills)
    c.u8(0x64); c.u8(0x00);   // beacon interval = 100 TU
    c.u8(if privacy { 0x11 } else { 0x01 }); c.u8(0x04); // capability ESS [+Privacy]
    c.ie(0x00, ssid);          // SSID IE
    c.ie(0x01, &RATES);        // supported rates IE (8 standard 802.11b/g rates)
    c.ie(0x03, &[channel]);    // DS parameter set IE
    c.n
}
```

The supported-rates payload `RATES = [0x82, 0x84, 0x8b, 0x96, 0x24, 0x30, 0x48, 0x6c]` encodes 1, 2, 5.5, 11, 18, 24, 36, 54 Mbps; the `0x80` bit marks a rate as "basic" (mandatory). These are standard 802.11b/g rates found on every real AP.

**Attack loop.** `Radio::beacon_spam()` arms raw TX (`arm_tx` → promiscuous mode on so `esp_wifi_80211_tx` works without being associated), then loops over the SSID list:

```rust
for s in ssids {
    let mac = wifi_frames::fake_mac(seq);  // deterministic LAA MAC from seq
    let n = wifi_frames::beacon(&mut buf, mac, ssid, channel, false);
    let _ = ifs.sniffer.send_raw_frame(true, &buf[..n], false);
    sent += 1;
    seq = seq.wrapping_add(1);
    delay.delay_millis(3);
}
```

Each SSID gets a distinct locally-administered MAC from `fake_mac(seq)` (Knuth multiplicative hash of `seq`, LAA bit set, multicast bit cleared), so each fake AP looks like a different hardware device to the scanning OS. With a list of N SSIDs and a 3 ms inter-frame gap the throughput is roughly 333/N fake AP updates per second.

**Effect.** Client devices that receive many beacons on the same channel will populate their network picker with all the fake SSIDs. The Hacking Suite ships a small default list for demonstration; any `&[&str]` slice can be passed in.

### Probe Request Flood — Hidden Network Coaxing + Client Impersonation

**What a probe request is.** An 802.11 [Probe Request](https://en.wikipedia.org/wiki/Probe_request) (management subtype 4, FC byte `0x40`) is sent by a station when actively scanning. It carries either a specific SSID (directed probe) or an empty SSID (wildcard probe). An AP that matches the SSID (or any AP for the wildcard) responds with a Probe Response carrying its full capabilities. Hidden APs (beacon SSID IE = empty) only respond to directed probes for their exact SSID — which is the reason a hidden network's name leaks whenever a previous client reconnects.

**Frame builder.** `wifi_frames::probe_req()`:

```rust
pub fn probe_req(buf: &mut [u8], src: [u8; 6], ssid: &[u8]) -> usize {
    let mut c = Cur::new(buf);
    header(&mut c, 0x40, BROADCAST, src, BROADCAST); // DA = BSSID = broadcast
    c.ie(0x00, ssid);   // SSID (empty = wildcard)
    c.ie(0x01, &RATES); // supported rates
    c.n
}
```

**Attack loop.** `Radio::probe_flood()` mirrors `beacon_spam()` but uses a distinct MAC seed (`seq.wrapping_mul(7)`) so probe source MACs differ from beacon BSSIDs:

```rust
let src = wifi_frames::fake_mac(seq.wrapping_mul(7));
let n = wifi_frames::probe_req(&mut buf, src, ssid);
let _ = ifs.sniffer.send_raw_frame(true, &buf[..n], false);
```

Two uses: (1) directed probes at a known SSID force a hidden AP to respond and reveal its BSSID + capabilities; (2) a flood of wildcard probes from random MACs creates hundreds of fake clients in AP logs.

### MAC Generation — `fake_mac` and the LAA Bit

Both beacon spam and probe flood need per-frame source addresses that look like real hardware MACs without colliding with real devices. `wifi_frames::fake_mac(seed)` applies a Knuth multiplicative hash to a 32-bit seed and enforces two Organizationally Unique Identifier (OUI) conventions:

```rust
pub fn fake_mac(seed: u32) -> [u8; 6] {
    let s = seed.wrapping_mul(2654435761); // Knuth hash
    [
        (0x02 | (s as u8 & 0xFC)) & 0xFE, // bit0=0 (unicast), bit1=1 (LAA)
        (s >> 8) as u8,
        (s >> 16) as u8,
        (s >> 24) as u8,
        (s ^ 0xA5) as u8,
        (s.rotate_left(5) as u8) ^ 0x5A,
    ]
}
```

Bit 0 of the first octet is the multicast/unicast flag (0 = unicast). Bit 1 is the [Locally Administered Address (LAA)](https://en.wikipedia.org/wiki/MAC_address#Universal_vs._local_(U/L_bit)) flag (1 = LAA). Setting LAA guarantees the generated MAC cannot coincide with any IEEE-assigned OUI — the entire LAA space is reserved for local use and never assigned to manufactured NICs.

BLE spam uses a separate `ble_spam::random_mac(seq)` with the top two bits both set (`| 0xC0`), which is the BLE "random static address" format defined in the Bluetooth Core Specification (Vol 6, Part B, §1.3.2).

---

## BLE Advertising Spam

### BLE Advertising Fundamentals

Bluetooth Low Energy devices advertise by transmitting PDUs on three primary advertising channels (37, 38, 39 — chosen to avoid 2.4 GHz WiFi channels 1, 6, 11). An advertising PDU contains up to 31 bytes of **AD structures**, each formatted as `[length][type][payload…]`. The [Bluetooth Assigned Numbers](https://www.bluetooth.com/specifications/assigned-numbers/) document lists AD types; the ones used here are:

| AD Type | Name |
|---------|------|
| 0x01 | Flags |
| 0x08 | Shortened Local Name |
| 0x09 | Complete Local Name |
| 0x16 | Service Data — 16-bit UUID |
| 0xFF | Manufacturer Specific Data |

Proximity-pairing popups on iOS, Windows, and Android are triggered by recognising specific manufacturer-specific or service-data payloads in received advertising PDUs. Because advertising PDUs carry no authentication, any device can transmit any payload.

### Four Spam Modes

`src/radio/ble_spam.rs` defines four `Mode` variants, each producing a structurally valid 31-byte AD payload via `ble_spam::payload(mode, seq)`:

#### `Mode::Apple` — AirPods / Beats Proximity Pairing

Apple's [Continuity Protocol](https://en.wikipedia.org/wiki/Continuity_(Apple)) is embedded inside manufacturer-specific AD data (type `0xFF`) with company ID `0x004C` (Apple Inc., per [Bluetooth SIG registry](https://www.bluetooth.com/specifications/assigned-numbers/)). The proximity-pairing sub-type is `0x07` with sub-length 17. The payload contains a 2-byte model ID that maps to a specific device popup on iOS:

```
[0xFF][4C 00]        <- mfg-specific, Apple company ID
[07 11]              <- continuity type = proximity pairing, sub-length 17
[01]                 <- prefix byte
[model_hi model_lo]  <- e.g. 0x0220 = AirPods, 0x0E20 = AirPods Pro
[55]                 <- status byte
[...10 bytes...]     <- battery/lid nibbles + padding
```

The implementation cycles through 12 model IDs (`APPLE_MODELS`). iOS deduplicates incoming advertising events by advertiser address, so `random_mac(seq)` generates a fresh LAA address each iteration to keep producing popup events.

#### `Mode::SwiftPair` — Windows "Tap to set up"

[Microsoft Swift Pair](https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/bluetooth-swift-pair) uses manufacturer-specific AD data with company ID `0x0006` (Microsoft). The payload starts with `[03 00 80]` followed by a device name. Echoputer encodes `"ECHO-KBD"` as the name:

```
[0xFF][06 00]         <- mfg-specific, Microsoft
[03 00 80]            <- Swift Pair header bytes
[45 43 48 4F 2D 4B 42 44] <- "ECHO-KBD"
```

Windows 10/11 displays a "Tap to connect" toast when it sees this. Whether a given Windows build still pops the modal without additional pairing confirmation is version-dependent.

#### `Mode::FastPair` — Android "Nearby Device Sharing"

[Google Fast Pair](https://developers.google.com/nearby/fast-pair/landing-page) uses the GATT Service Data AD type (`0x16`) with UUID `0xFE2C` (Google, registered with Bluetooth SIG). The 3-byte model ID following the UUID selects the device type. Six model IDs rotate per sequence counter:

```
[02 01 06]            <- Flags: LE General Discoverable, BR/EDR not supported
[06 16 2C FE]         <- len=6, service-data, UUID 0xFE2C
[m0 m1 m2]            <- 3-byte model ID
```

Android (Google Play Services ≥ roughly 2018) shows a pairing sheet for recognised model IDs.

#### `Mode::NameFlood` — Scanner Bloat

Name Flood emits a random Complete Local Name (AD type `0x09`) of 8–19 characters drawn from the alphabet `"ABCDEFGHJKLMNPQRSTUVWXYZ0123456789!#@*"`. Each call to `ble_spam::payload(Mode::NameFlood, seq)` produces a different name via the deterministic `mix()` PRNG (a three-round xorshift-multiply). The result is a scanner list (nRF Connect, Echoputer's own BLE Scanner) that fills with random entries, demonstrating how trivially the BLE namespace can be polluted.

### HCI Driving Loop

`Radio::ble_spam()` translates `ble_spam::payload()` into raw HCI commands sent over `bt_hci::transport::Transport`:

```
1. HCI Reset
2. loop:
   a. LE_Set_Advertising_Enable(false)   — stop any prior advert
   b. LE_Set_Random_Address(new_mac)     — rotate the advertiser MAC
   c. LE_Set_Advertising_Parameters(     — non-connectable undirected (ADV_NONCONN_IND)
        interval_min=20ms, interval_max=40ms,
        type=AdvNonconnInd,
        own_addr=RANDOM, all channels)
   d. LE_Set_Advertising_Data(len, data) — the payload from ble_spam::payload()
   e. LE_Set_Advertising_Enable(true)
   f. read/drain HCI events for 30ms
   g. call tick(sent) -> false to stop
3. LE_Set_Advertising_Enable(false)
```

`AdvNonconnInd` (non-connectable undirected advertising) is chosen so nothing can actually connect to the spammer — it is observe-only traffic. This matches the intent: the payload triggers OS-level UI without establishing any connection.

The 30 ms drain window (`Deadline` future) gives the controller time to transmit the advert on all three advertising channels before the next rotation. The interval parameters (`20–40 ms`) are the minimum the controller is likely to honour; actual air-time depends on the Bluetooth task scheduler.

---

## Injection Mechanism: `esp_wifi_80211_tx`

Raw 802.11 frame injection is performed through `Sniffer::send_raw_frame`, which wraps the `esp_wifi_80211_tx` function exported by the IDF WiFi blob. This function accepts a byte buffer containing a complete 802.11 frame (header + body, no FCS — the radio appends it) and transmits it at the PHY layer.

**Permitted and rejected subtypes.** Not all management subtypes are accepted by the blob. As documented in the source comments:

```rust
// This IDF v5.5 blob rejects the deauth subtype (esp_wifi_80211_tx returns
// InvalidArguments), so `sent` stays 0 on hardware — surfaced honestly on
// the Done screen + wiki.
```

Beacon frames (subtype 8) and probe requests (subtype 4) are accepted. Deauthentication (subtype 12) and disassociation (subtype 10) are rejected by the blob used in this firmware version. This is surfaced honestly in the UI: the deauth tool's "Done" screen shows `sent=0` on real hardware, and the wiki (in-app help text) notes this limitation explicitly.

Raw TX requires promiscuous mode to be enabled (`arm_tx` does this); otherwise the blob gates transmission on the device being associated. `disarm_tx` turns promiscuous mode back off after the attack loop exits.

Data frames (802.11 type `10`, i.e., `fc & 0x0C == 0x08`) are a separate permitted subtype — the evil twin uses `eapol_m1()` which builds a non-QoS data frame carrying an EAPOL-Key message. See [[Evil Twin and Deauth]] and [[WPA Cracking]] for that path.

---

## Tool Integration and UI Flow

Each tool is exposed via the `Radio` struct's public API with an interruptible `tick` closure pattern:

```rust
pub fn beacon_spam(
    &mut self,
    ssids: &[&str],
    channel: u8,
    mut tick: impl FnMut(u32) -> bool,  // called between bursts; false = stop
) -> Option<u32>  // frames sent, None = radio error
```

The calling app repaints a frame counter and polls the keyboard for an abort key inside `tick`. This keeps the radio layer entirely UI-free while still being interruptible — important on a single-core event loop where blocking the main thread would freeze the display.

The `scan()` result feeds the radar display directly (the radar module calls `Radio::scan_channel` for live per-target tracking) and the WiFi Analyzer histogram. The BLE scan result feeds both the BLE Scanner list view and the wardrive log.

All tools that need injection call `arm_tx(channel)` first (which implicitly calls `ensure_wifi()`) and `disarm_tx()` on exit. Tools that need only passive observation call `ensure_wifi()` + `detect()` or `scan()` without touching promiscuous mode.

---

## Relationship to Other Pages

- [[Hacking Suite Overview]] — lists all tools and their threat model
- [[Evil Twin and Deauth]] — uses `wifi_frames::deauth` / `eapol_m1` + passive sniff for WPA handshake capture
- [[WPA Cracking]] — offline crack pipeline that follows a handshake capture
- [[Camera Tools]] — uses `Radio::scan` + association to reach cameras over WiFi
- [[Networking Internals]] — smoltcp stack, DHCP, TCP socket layer used by the active tools
- [[Compute Offload Server]] — remote hashcat server reached over the STA WiFi link
- [[Architecture and Boot]] — `Radio` construction and peripheral ownership model

---

## References

- [IEEE 802.11-2020 standard](https://standards.ieee.org/ieee/802.11/7028/) — the base wireless LAN specification
- [IEEE 802.11w-2009 (Management Frame Protection)](https://en.wikipedia.org/wiki/IEEE_802.11w-2009) — the amendment adding cryptographic protection for management frames (mitigates deauth spoofing)
- [Wikipedia: IEEE 802.11 — Management frames](https://en.wikipedia.org/wiki/IEEE_802.11#Management_frames)
- [Wikipedia: Beacon frame](https://en.wikipedia.org/wiki/Beacon_frame)
- [Wikipedia: Wi-Fi deauthentication attack](https://en.wikipedia.org/wiki/Wi-Fi_deauthentication_attack)
- [Wikipedia: Wardriving](https://en.wikipedia.org/wiki/Wardriving)
- [Wikipedia: List of WLAN channels — 2.4 GHz](https://en.wikipedia.org/wiki/List_of_WLAN_channels#2.4_GHz_(802.11b/g/n/ax))
- [Wikipedia: MAC address — Universal vs. local (U/L bit)](https://en.wikipedia.org/wiki/MAC_address#Universal_vs._local_(U/L_bit))
- [Bluetooth Core Specification 5.4](https://www.bluetooth.com/specifications/specs/core-specification/) — Vol 6 Part B §2.3: advertising channel PDUs; §1.3.2: random address types
- [Bluetooth Assigned Numbers](https://www.bluetooth.com/specifications/assigned-numbers/) — company IDs (Apple 0x004C, Microsoft 0x0006), AD types, GATT UUIDs
- [Apple Continuity Protocol — reverse-engineered documentation](https://github.com/furiousMAC/continuity) — community analysis of Apple proximity-pairing and Continuity payloads
- [Microsoft Swift Pair — hardware design guidelines](https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/bluetooth-swift-pair)
- [Google Fast Pair specification](https://developers.google.com/nearby/fast-pair/landing-page) — UUID 0xFE2C service data format
- [WiGLE — Wireless Geographic Logging Engine](https://wigle.net/) — reference for GPS-based wardriving databases
- [RFC 4180 — Common Format and MIME Type for CSV files](https://www.rfc-editor.org/rfc/rfc4180) — field quoting rules used by `wardrive::csv_field()`
