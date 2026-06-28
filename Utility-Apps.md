# Utility Apps

Echoputer ships six utility applications that cover day-to-day embedded-device needs: a FAT file browser, a six-slot notepad, a stopwatch/countdown timer, a live system monitor, a full settings manager, and a charge gauge. All six are self-contained `no_std` Rust structs with no heap dependency beyond what the `alloc` crate provides when the feature is active. They share the global `embedded-sdmmc` [`VolumeManager`](https://docs.rs/embedded-sdmmc/latest/embedded_sdmmc/struct.VolumeManager.html) instance for SD access and the `embedded-graphics` [`DrawTarget`](https://docs.rs/embedded-graphics/latest/embedded_graphics/draw_target/trait.DrawTarget.html) abstraction for display output, as described in [[Architecture and Boot]] and [[Hardware and Pinout]].

---

## File Browser

**Source:** `src/apps/browser.rs`

### Overview

The file browser is a read/view/delete manager for the FAT32 volume on the microSD card. It intentionally supports no write operations beyond deletion; creating and editing files is the job of the Notes app. The browser navigates a [FAT](https://en.wikipedia.org/wiki/File_Allocation_Table) directory tree up to eight directories deep, displays up to 48 entries per directory, and opens files in an auto-detected text or hex viewer with paginated scrolling.

### FAT access strategy

The underlying block driver is [`embedded-sdmmc`](https://github.com/rust-embedded-community/embedded-sdmmc-rs), which models the FAT volume through `VolumeManager<D, T>` where `D: BlockDevice` and `T: TimeSource`. A key architectural constraint is that `embedded-sdmmc` handle types carry lifetimes tied to the `VolumeManager` borrow, which makes it impossible to store an open `Volume` or `Directory` inside the `Browser` struct without triggering self-referential lifetime errors that the Rust borrow checker rejects.

The solution is to **never persist open handles**. Every listing or file-read call re-walks the directory tree from the volume root:

```rust
let vol = vm.open_volume(VolumeIdx(0)).ok()?;
let mut dir = vol.open_root_dir().ok()?;
for i in 0..self.depth {
    dir.change_dir(self.path_comp(i)).ok()?;
}
```

The path is stored as a stack of 8.3 short-filename components:

```rust
path: [[u8; SHORT_CAP]; MAX_DEPTH],  // SHORT_CAP = 13
path_len: [u8; MAX_DEPTH],
depth: usize,                         // MAX_DEPTH = 8
```

Navigation into a subdirectory pushes the entry's 8.3 name; pressing Left pops one level.

### Timestamps

Because the ADV has no RTC battery (see [[Hardware and Pinout]]), the firmware cannot supply real wall-clock timestamps. A `DummyTimeSource` struct implements `TimeSource` and returns a fixed `Timestamp` of 2024-01-01 00:00:00 UTC for all calls:

```rust
impl TimeSource for DummyTimeSource {
    fn get_timestamp(&self) -> Timestamp {
        Timestamp::from_calendar(2024, 1, 1, 0, 0, 0).unwrap()
    }
}
```

This satisfies the `VolumeManager` generic bound without writing incorrect timestamps to modified files. Files are opened read-only, so in practice no timestamp is ever written by the browser.

### Directory listing

`relist()` calls `dir.iterate_dir_lfn()` to enumerate entries while collecting both the 8.3 short name (used for all subsequent opens) and the optional long file name ([VFAT LFN](https://en.wikipedia.org/wiki/8.3_filename#Long_file_names), up to 30 display bytes) for the user-facing label. A 300-byte `LfnBuffer` on the stack holds the raw LFN UTF-16LE data that `embedded-sdmmc` decodes into a `&str`. Entries are stored in a fixed array:

```rust
entries: [Entry; MAX_ENTRIES],  // MAX_ENTRIES = 48
```

Each `Entry` holds:

| Field | Size | Purpose |
|---|---|---|
| `short` | 13 bytes | 8.3 name used to open/delete |
| `short_len` | 1 byte | valid bytes in `short` |
| `disp` | 30 bytes | LFN or 8.3 name shown to user |
| `disp_len` | 1 byte | valid bytes in `disp` |
| `is_dir` | bool | directory flag |
| `is_parent` | bool | synthetic `..` entry |
| `size` | u32 | file size in bytes |

Volume entries (partition labels) and hidden entries (when `show_hidden` is false) are silently skipped. The synthetic `..` entry is injected at index 0 whenever `depth > 0`. Real entries are then sorted: directories come before files, and within each class the order is by display name (default) or by size ascending (when `sort_by == 1`), using `sort_unstable_by`.

The screen shows 8 rows simultaneously (`VISIBLE = 8`) with a scroll window tracked by `fix_scroll()`.

### Viewer: text and hex auto-detection

Opening a non-directory entry loads up to 512 bytes (`VIEW_CAP = 512`) from the file at the current page offset into `file_buf`. The `detect_text()` function heuristically classifies the buffer:

```rust
fn detect_text(b: &[u8]) -> bool {
    let n = b.len().min(256);
    let mut printable = 0;
    for &c in &b[..n] {
        if c == 9 || c == 10 || c == 13 || (0x20..=0x7e).contains(&c) {
            printable += 1;
        }
    }
    printable * 100 >= n * 90  // at least 90 % printable ASCII
}
```

A file is treated as text if at least 90 % of the first 256 bytes are printable ASCII or whitespace characters (tab 0x09, LF 0x0A, CR 0x0D, printable range 0x20–0x7E). Everything else falls into the hex viewer.

**Text viewer** renders 9 rows of up to 39 columns each (`TXT_ROWS = 9`, `TXT_COLS = 39`) using `FONT_6X10`. Tabs are rendered as spaces; non-printable non-whitespace bytes become `.`. Lines wrap at the column boundary. The page-advance step is computed by `text_consumed()`, which mirrors the rendering loop and counts exactly how many source bytes were consumed by the current page — this ensures that a page full of very short lines still scrolls forward by the right number of bytes, not by the 512-byte buffer size.

**Hex viewer** renders 9 rows of 8 bytes per row (`HEX_ROWS = 9`, `HEX_BPR = 8`). Each row shows a 16-bit file offset (relative to the page), 8 two-digit hex values, and the printable ASCII sidecar. The format mirrors the classic Unix `hexdump -C` style. A scroll history stack (`hist`, 32 deep) is maintained so pressing Up in the viewer revisits previous page offsets precisely.

### Deletion with confirmation

Pressing DEL on a file (not a directory, not the `..` entry) checks `confirm_delete`:

- If `confirm_delete` is true (default), the state machine transitions to `View::Confirm`, which renders a red card dialog: "Delete file? [filename] ENTER = yes / other = no". Any key except ENTER cancels.
- If `confirm_delete` is false (user preference in Settings), deletion proceeds immediately.

Deletion calls `dir.delete_file_in_dir(name)` against the current directory, then calls `relist()` to refresh.

### Display regions

The 240 × 135 pixel display (`W = 240`, `H = 135`) is divided as follows:

| Region | Y range | Content |
|---|---|---|
| Path bar | 0–17 | Current path in bold 8×13 font, battery icon |
| Separator | y = 16 | 1 px horizontal rule |
| Entry list | 18–113 | 8 rows × 12 px, left icon + name + size |
| Status bar | 122–134 | Key hints or error/empty messages |

In text/hex view the layout shifts: file name in the top bar, `TXT`/`HEX` badge on the right, content rows from y = 18, footer with a byte-range progress indicator (`"offset-end / total B"`) at y = 122.

---

## Notes

**Source:** `src/apps/notes.rs`

### Storage layout

Notes are stored as plain UTF-8 text files under a fixed path on the FAT volume:

```
/ECHO/NOTES/NOTE1.TXT
/ECHO/NOTES/NOTE2.TXT
...
/ECHO/NOTES/NOTE6.TXT
```

`ECHO` and `NOTES` are both valid 8.3 FAT directory names. Six slots are provided (`SLOTS = 6`), each capped at 1 024 bytes (`MAX_NOTE = 1024`). The directories are created lazily on first save if they do not already exist, using `make_dir_in_dir` with a best-effort `?`-propagation chain.

### Slot scanning

On entry the app calls `scan()`, which opens the `NOTES` directory and calls `iterate_dir()` (a single directory scan) to discover which slots have a file on the card. The array `used: [bool; SLOTS]` is populated by comparing each directory entry's 8.3 name against the slot name list case-insensitively. Using `iterate_dir` once rather than six separate `open_file_in_dir` probes avoids re-walking the directory tree six times, which at a 400 kHz SPI clock would freeze the display for a perceptible period.

### In-memory buffer and editing

The editor uses a heap-allocated `String` (from the `alloc` crate) capped at 1 024 bytes. The key handler dispatches:

- `ENTER` → push `'\n'` if under capacity
- `K_BKSP` → `buf.pop()`
- Any character key → decoded by `keymap::ch_shift(row, col, caps)` → push if under capacity

The `caps` field, toggled by the `Aa` key, is passed to `ch_shift` to select upper or lower case from the keyboard matrix. There is no cursor movement; the editor is an **append-at-end** model. The text wraps for display at `WRAP = 39` characters per line. The view scrolls automatically to keep the last `VIS_ROWS = 8` lines visible, so the cursor (displayed as a trailing `_` on the final line) is always on screen.

### Autosave on exit

The `buf` is written back to the SD card in `save_if_dirty()`, which is called from `back()` when the user leaves the editor (G0 key or home):

```rust
pub fn save_if_dirty<D: BlockDevice, T: TimeSource>(&mut self, vm: &VolumeManager<D, T>) {
    if !self.dirty { return; }
    // open with ReadWriteCreateOrTruncate → file is created or overwritten
    let file = dir.open_file_in_dir(SLOT_NAMES[self.slot],
                                     FileMode::ReadWriteCreateOrTruncate).ok()?;
    file.write(self.buf.as_bytes()).ok()?;
    file.flush().ok()?;
}
```

The `dirty` flag is set on every edit and cleared after a successful save. If the SD card is absent or write fails, the flag stays set but the app continues — no crash, no data loss beyond what the card was always going to lose on power-off.

The `used` slot status is re-scanned after saving so that the list view reflects newly created files immediately.

### Operation without an SD card

If no card is inserted, `scan()` and `load()` silently no-op (the closure chain returns `None` and the early return discards it). The buffer still lives in RAM for the session and is fully editable; autosave simply fails silently. This matches the firmware-wide philosophy of treating SD access as best-effort.

---

## Stopwatch and Countdown Timer

**Source:** `src/apps/stopwatch.rs`

### Design rationale: no wall clock

The M5Stack Cardputer ADV has no battery-backed [RTC](https://en.wikipedia.org/wiki/Real-time_clock) (real-time clock). The ESP32-S3's internal RTC peripheral runs from the main supply only; its counter resets to zero on every power cycle. Displaying a time-of-day would therefore show meaningless values, so the Stopwatch app is deliberately limited to *relative* elapsed time only, measured against the monotonic hardware timer exposed by `esp_hal::time::Instant`.

`Instant::now()` reads the ESP32-S3's system timer, a 64-bit [CCOUNT](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/system/system_time.html)-derived monotonic counter running at the CPU clock. `elapsed()` returns a `Duration`, and `.as_millis()` converts it to `u64` milliseconds.

### State machine

The `Stopwatch` struct has two modes, selected by Left/Right arrow:

```rust
enum Mode { Stopwatch, Timer }
```

Time is tracked with an accumulator pattern:

```rust
accumulated: u64,          // ms folded from completed run segments
start: Option<Instant>,    // Some while running; None while paused
```

The total elapsed time is:

```
elapsed_ms = accumulated + (now - start).as_millis()   [if running]
elapsed_ms = accumulated                                [if paused]
```

Pausing folds the live segment into `accumulated` and clears `start`. This pattern avoids any integer overflow risk from subtraction across pause/resume cycles.

In **Timer** mode the display value is `target_ms.saturating_sub(elapsed_ms)`, where `target_ms` is the user-set countdown target. `saturating_sub` ensures the displayed value clamps to zero rather than wrapping to a large number.

### Timer adjustment

While in Timer mode and paused, Up/Down arrows adjust `target_ms` in 10 000 ms steps (`STEP_MS = 10_000`). Pressing Enter starts the countdown. The timer cannot be started if `done` is true (countdown already expired) or if `target_ms == 0`.

### Repaint efficiency

The `tick()` method, called approximately every 40 ms from the main loop, only redraws the display when the visible value actually changes. The comparison is done in centisecond granularity:

```rust
fn cs_repr(ms: u64) -> u64 { ms / 10 }

if cs_repr(self.display_ms()) != cs_repr(self.last_shown_ms) {
    self.draw_value(d);
}
```

A paused clock returns immediately from `tick()` without touching the framebuffer at all, costing the main loop nothing per frame.

### Display format

The big readout uses `FONT_10X20` (a 10 × 20 pixel monospaced font) centred on the display at `BIG_CY = 70`. The format string is `MM:SS.cs`:

```rust
fn fmt_clock(ms: u64, buf: &mut [u8; 12]) -> &str {
    let cs    = (ms / 10) % 100;
    let secs  = (ms / 1000) % 60;
    let mins  = ms / 1000 / 60;
    // emits "MM:SS.cs" with at least two digits per field
}
```

Minutes are unclamped — a stopwatch running past 99 minutes simply displays more digits. An accent-coloured underline (2 px high, as wide as the text) is drawn below the numerals, matching the visual language of the Synthwave app's note display.

---

## System Monitor

**Source:** `src/apps/sysinfo.rs`

### Layout

The system monitor is a read-only, live-updating status screen. Labels are right-aligned on the left half; values are right-aligned to `VAL_X = theme::W - theme::PAD` on the right half. Rows are 12 px apart starting from `ROW0 = 24`.

Seven rows are defined:

| Row | Label | Source | Dynamic? |
|---|---|---|---|
| `Chip` | Chip | Literal `"ESP32-S3"` | No |
| `Cores` | Cores | Literal `"2"` | No |
| `Heap` | Heap free | `esp_alloc::HEAP.free()` / `.stats().size` | Yes |
| `HeapUse` | Heap used | `esp_alloc::HEAP.used()` | Yes |
| `Uptime` | Uptime | `boot.elapsed().as_secs()` | Yes |
| `Battery` | Battery | `battery::level()` / `battery::present()` | Yes |
| `Mac` | MAC | `esp_hal::efuse::base_mac_address()` | No |

### Heap introspection

Heap statistics are exposed by the [`esp-alloc`](https://github.com/esp-rs/esp-alloc) crate's global `HEAP` object:

- `esp_alloc::HEAP.free()` — available bytes
- `esp_alloc::HEAP.used()` — allocated bytes
- `esp_alloc::HEAP.stats().size` — total heap size configured at boot

All three are read without locks because `esp-alloc` maintains these counters atomically. The values are displayed in kibibytes (`/ 1024`).

### Uptime

The `Sysinfo` struct captures `Instant::now()` when it is constructed at firmware startup. `uptime_s()` returns `self.boot.elapsed().as_secs()`, which the `fmt_uptime()` function formats as `"HH:MM:SS"`. This is also exposed to the [[Web UI]] dashboard via the public `uptime_s()` method.

### MAC address

`esp_hal::efuse::base_mac_address()` reads the factory-programmed 6-byte [MAC-48](https://en.wikipedia.org/wiki/MAC_address) address from the ESP32-S3's eFuse memory. This address is burned into the chip at the factory and is globally unique within the OUI allocated to Espressif. The display format is lowercase hex with colon separators (`"aa:bb:cc:dd:ee:ff"`).

### Battery level

The `battery` HAL module (`src/hal/battery.rs`) wraps the ADC reading of the battery voltage divider. `battery::present()` returns false when the device is running from USB power with no cell attached; in that case the Battery row displays the localised string for "USB power". Otherwise, `battery::level()` returns a percentage (0–100), which is displayed directly.

### Differential refresh

Static rows (Chip, Cores, MAC) are drawn once in `enter()` and never re-evaluated during `tick()` calls, avoiding per-second `String` allocation for values that cannot change. Dynamic rows are re-evaluated each second by comparing the new `value_for()` string against `shown[i]`; only rows whose text actually changed are redrawn. The partial-repaint approach erases only the right half of changed rows (`theme::fill` from `theme::W / 2`) and redraws just the value, so the label column is never touched after initial paint.

---

## Settings

**Source:** `src/apps/settings.rs` and `src/config.rs`

### Persistence files

Settings are stored in two files on the SD card:

| File | Format | Contents |
|---|---|---|
| `/ECHO/DATA/CONFIG.BIN` | Binary, 15 bytes | All `Config` fields |
| `/OFFLOAD.CFG` | `key=value` text | `OffloadCfg` fields |

Both are written best-effort: if the SD card is absent, the in-memory values still apply for the session.

### CONFIG.BIN binary format

The file is written by `Config::save()` and read by `Config::load()`. The format is versioned to allow forward-compatible additions:

```
Offset  Byte    Meaning
0       'E'     Magic 0
1       'C'     Magic 1
2       VERSION Current version byte (3 at time of writing)
3       synth_start.index()
4       accent_idx   (retained for compatibility; unused in current UI)
5       led_on as u8
--- v2 fields (byte 2 >= 2, n >= 14) ---
6       synth_vol    (0..=10, clamped on load)
7       rock_chord as u8
8       led_bright   (0..=10, clamped)
9       intro_on as u8
10      disp_bright  (1..=10, clamped)
11      sort_by      (0 = name, 1 = size)
12      show_hidden as u8
13      confirm_delete as u8
--- v3 fields (byte 2 >= 3, n >= 15) ---
14      lang         (0 = English, 1 = Türkçe)
```

`Config::load()` checks `buf[0] == 'E' && buf[1] == 'C'` and `buf[2] >= 1` before trusting any data, so a corrupt or empty file gracefully leaves all fields at their compile-time defaults. Unknown future version bytes are read without error because the loader checks `buf[2] >= N` before interpreting each field group.

### OFFLOAD.CFG text format

The offload configuration (`OffloadCfg`) is a `key=value` text file in the FAT volume root:

```
host=192.168.1.50
port=8080
psk=mysecretkey
uplink=LabWiFi
upass=wifipassword
```

Lines starting with `#` are comments and are ignored. Unknown keys are silently skipped. `OffloadCfg::parse()` splits on `\n` and `\r`, trims whitespace, and dispatches on the key string. `OffloadCfg::serialize()` produces the same format for round-trip consistency. The serialised form is also served by the [[Web UI]] HTTP dashboard for browser-side editing.

**Newline-injection defence.** A malicious or accidentally pasted value containing a newline could split into a second `key=value` line and silently overwrite another field. The `set()` helper strips every byte below 0x20 before copying into the fixed-length backing array:

```rust
fn set(dst: &mut [u8], len: &mut usize, v: &str) {
    for &b in v.as_bytes() {
        if b < 0x20 { continue; }  // strip control bytes incl. \n \r
        if n == dst.len() { break; }
        dst[n] = b; n += 1;
    }
}
```

This is verified by the `networktest` self-test suite, which asserts that a host string containing a literal `\nupass=evil` does not affect the `uplink_pass` field after a round-trip through `serialize()`/`parse()`.

### Settings UI: row structure

The `ROWS` constant defines the full settings list as a `&[Row]` where each element is either a `Row::Header` (a coloured section heading) or a `Row::Item(Item)`:

| Section | Items |
|---|---|
| General | Language, LED on/off, LED brightness, Boot intro, Display brightness |
| Synthwave | Start scale, Start volume, Power chord |
| File Browser | Sort by, Show hidden, Confirm delete |
| Offload | Host, Port, PSK, Uplink SSID, Uplink password |

The screen shows 9 rows simultaneously (`VISIBLE = 9`). Navigation with Up/Down skips header rows using `prev_item()` / `next_item()`, which scan the `ROWS` slice until an `Item` variant is found.

### Cycle vs. text-entry interaction model

Non-text items (everything in General / Synthwave / File Browser) are edited by pressing Left or Right, which calls `cycle()`. The cycle function mutates the appropriate field of `Config` in place and returns a `bool` indicating whether a full screen repaint is needed. Language changes require a full repaint because every localised string on screen changes simultaneously (`cfg.apply_lang()` calls `i18n::set_idx()`).

Text items (Offload group) work differently. Left/Right are ignored for them. Pressing Enter or Right opens the **inline text editor**: the current field value is copied into a 64-byte scratch buffer `buf`, and `editing = Some(item)` is set. The `draw_edit()` method then takes over the display, showing a bordered text box with the typed content and a trailing `_` cursor:

```
┌─────────────────────────────────────────┐
│ SETTINGS                                │
│ Host                                    │
│ ┌──────────────────────────────────┐   │
│ │ 192.168.1.50_                abc │   │
│ └──────────────────────────────────┘   │
│ ENTER confirm  bksp del  ESC cancel    │
└─────────────────────────────────────────┘
```

Keys in editing mode:
- **ENTER** — commits by calling `commit(it, off)`, which routes the buffer string to the appropriate `OffloadCfg::set_*()` method and returns `Saved::Offload` to the caller so `main.rs` writes `OFFLOAD.CFG` to SD.
- **Backspace** — decrements `buf_len`, effectively deleting the last character.
- **Any character** — appended if `buf_len < it.max_len()`. Port is digit-only (enforced by `allow = it != Item::OffPort || b.is_ascii_digit()`).
- **Aa key** — toggles `caps`, passed to `keymap::ch_shift()` for case selection.
- **ESC** — cancels via `back()`, restoring the list view without committing.

Max lengths per field:

| Field | Backing array | Max input |
|---|---|---|
| Host | 40 bytes | 40 |
| Port | u16 (parsed) | 5 digits |
| PSK | 64 bytes | 64 |
| Uplink SSID | 32 bytes | 32 |
| Uplink password | 64 bytes | 64 |

### Secret masking

PSK and uplink password (`Item::is_secret()`) are shown in the list view as `"set"` (localised) when non-empty, or `"-"` when empty. The plaintext is only visible while the text editor is open for that field. Port and host are truncated to 14 characters in the list view to fit the column without layout overflow.

### Persistence triggers

`on_key()` returns a `Saved` enum:

```rust
pub enum Saved { None, Config, Offload }
```

`main.rs` inspects the return value and immediately calls `cfg.save(vm)` or `off.save(vm)` as appropriate. This means every single key press that changes a setting triggers an SD write — intentionally, so power loss never results in a state where the UI shows one value but the file holds another.

The `change_dir`-before-`make_dir` optimisation in `Config::save()` avoids two redundant directory scans on the steady-state path (when `ECHO/DATA/` already exists), which matters at 400 kHz SPI where an `AlreadyExists` error from `make_dir_in_dir` still costs a full directory scan.

---

## Charge Gauge

**Source:** `src/apps/charge.rs`

### Purpose

The M5Stack Cardputer ADV can only charge its Li-Po battery while the device is powered on, because the IP5306 power management IC on the base board charges the cell whenever USB VBUS is present and the device is running. A dedicated Charge screen gives users a clear visual target for "plug in and leave it to charge".

### Display

The charge screen renders a large battery outline (150 × 50 px, `BW × BH`, origin at `BX = 45, BY = 36`) with a 6 × 18 px positive terminal nub on the right. Inside the outline a coloured fill rectangle grows from left to right proportionally to the battery level:

```rust
let innerw = (BW - 8) * lvl as i32 / 100;
theme::fill(d, BX + 4, BY + 4, innerw as u32, (BH - 8) as u32, col);
```

The fill colour is `theme::DESTRUCTIVE` (red) when `lvl <= 20`, otherwise `theme::accent()` (the current theme accent colour). Below the battery body, the percentage is shown centred in `FONT_10X20`, and a muted hint reads "Keep device on to charge".

When no battery is detected (`!battery::present()`), the fill and percentage are replaced by "No battery" / "Running on USB" messages.

### Refresh strategy

The `draw()` function takes a `clear: bool` argument. On entry `clear = true` repaints the entire screen including the static battery outline and terminal nub. Subsequent calls from the main loop's ~1 Hz ticker pass `clear = false`: only the inner fill band and the text region below are erased and repainted, avoiding a full-screen clear that would produce a visible flash:

```rust
theme::fill(d, BX + 2, BY + 2, (BW - 4) as u32, (BH - 4) as u32, theme::BG);
theme::fill(d, 0, BY + BH + 8, theme::W as u32, ..., theme::BG);
```

---

## Cross-cutting: the theme system

All six apps share the `theme` module (`src/theme.rs`) for colours, fonts, layout constants, and drawing helpers:

| Constant | Value | Use |
|---|---|---|
| `theme::W` | 240 | Display width |
| `theme::H` | 135 | Display height |
| `theme::PAD` | 4 | Left/right inset |
| `theme::BG` | dark background | Screen clear |
| `theme::FG` | bright foreground | Active text |
| `theme::MUTED` | dimmed foreground | Labels |
| `theme::FAINT` | very dim | Hints, secondary |
| `theme::DESTRUCTIVE` | red | Errors, low battery |
| `theme::SURFACE2` | surface highlight | Selected row background |
| `theme::BORDER` | separator line colour | Divider rules |
| `theme::accent()` | per-app colour | Selection indicator, active values |
| `theme::BODY_FONT` | `FONT_6X10` | All body text |

Per-app accent colours are set when the app is focused via `theme::set_accent()` and polled by `theme::accent()`. Each app has a distinct hue, providing visual context at a glance. See [[Architecture and Boot]] for how the main loop drives these transitions.

---

## References

- [FAT file system — Wikipedia](https://en.wikipedia.org/wiki/File_Allocation_Table)
- [8.3 filename and VFAT long file names — Wikipedia](https://en.wikipedia.org/wiki/8.3_filename#Long_file_names)
- [embedded-sdmmc crate (GitHub)](https://github.com/rust-embedded-community/embedded-sdmmc-rs)
- [embedded-graphics crate (docs.rs)](https://docs.rs/embedded-graphics/latest/embedded_graphics/)
- [esp-alloc crate (GitHub)](https://github.com/esp-rs/esp-alloc)
- [MAC address — Wikipedia](https://en.wikipedia.org/wiki/MAC_address)
- [Real-time clock — Wikipedia](https://en.wikipedia.org/wiki/Real-time_clock)
- [ESP32-S3 System Time — Espressif documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/system/system_time.html)
- [esp-hal — ESP32-S3 hardware abstraction layer (GitHub)](https://github.com/esp-rs/esp-hal)
- [IP5306 power management IC datasheet (INJOINIC)](http://www.injoinic.com/wwwroot/uploads/files/20200407/fe052b4e2fd7b5f7fd91e8cf02b5dae2.pdf)
