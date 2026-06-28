# Architecture and Boot

Echoputer is a **bare-metal, no_std Rust firmware** for the [M5Stack Cardputer ADV](https://docs.m5stack.com/en/core/Cardputer) (ESP32-S3, dual Xtensa LX7 @ up to 240 MHz). It owns the hardware from reset: no ESP-IDF app framework, no FreeRTOS brought in via IDF, and no POSIX layer. Everything — boot, peripheral init, display, audio, radio, filesystem — is wired up by the firmware itself, directly against the hardware abstraction layer provided by [esp-hal](https://github.com/esp-rs/esp-hal).

---

## The no_std / esp-hal / esp-rtos Model

### Why no_std?

A conventional ESP-IDF project links against Espressif's closed-source `libc`-compatible app framework. That framework consumes roughly 200–300 KB of SRAM for its own FreeRTOS tasks, IPC queues, TLS stacks, and partition management — an unacceptable tax on a device with only 512 KB of on-chip SRAM and no PSRAM fitted.

Echoputer instead targets `#![no_std]` ([RFC 1184](https://rust-lang.github.io/rfcs/1184-stabilize-no-std.html)), which means:

- The Rust standard library (`std`) is **not linked**. Only `core` and `alloc` are available.
- There is no `main()` entry point in the C sense; the firmware uses the `#[main]` proc-macro from `esp-hal` to attach the `fn main() -> !` as the reset vector entry.
- All heap usage is opt-in: the firmware calls `esp_alloc::heap_allocator!(size: 72 * 1024)` at the very start of `main()`, carving a fixed 72 KB static region out of SRAM for the global allocator.

```toml
# Cargo.toml (abridged)
esp-hal    = { version = "1.1.1", features = ["esp32s3", "unstable"] }
esp-alloc  = { version = "0.10.0" }
esp-rtos   = { version = "0.3.0", features = ["esp32s3", "esp-radio", "esp-alloc"] }
esp-radio  = { version = "0.18.0", features = ["esp32s3", "wifi", "ble", "sniffer", ...] }
```

### esp-hal

[esp-hal](https://github.com/esp-rs/esp-hal) is the community HAL for ESP32 chips, written in pure Rust and implementing the [embedded-hal](https://github.com/rust-embedded/embedded-hal) traits (version 1.0). It provides type-safe peripheral wrappers: `Spi`, `I2c`, `I2s`, `Rmt`, `Ledc`, `Adc`, `Input`, `Output`, and so on. Peripherals are singleton objects consumed by their driver — the type system makes double-use a compile error.

The `esp32s3` PAC (Peripheral Access Crate, version 0.35.2) is also linked directly in one place: clearing the RTC `DIG_PAD_HOLD` register for GPIO44 (the IR transmitter), because esp-hal never clears digital pad-holds set by the ROM during UART detach. This is the **only** direct PAC register write in the firmware.

### esp-rtos

[esp-rtos](https://github.com/esp-rs/esp-rtos) is a thin preemptive scheduler sitting just above esp-hal. It is **not** FreeRTOS; it is a minimal Rust task scheduler that esp-radio requires in order to service its internal state machines and the Wi-Fi/BLE blob's interrupt callbacks. The firmware starts it late in `main()` — after all peripherals are up and the first frame is on screen — with:

```rust
let timg0 = TimerGroup::new(peripherals.TIMG0);
let sw_int = SoftwareInterruptControl::new(peripherals.SW_INTERRUPT);
esp_rtos::start(timg0.timer0, sw_int.software_interrupt0);
```

TIMG0 and software-interrupt 0 are dedicated to the scheduler tick; timing for the application itself (key repeat, animation cadence, audio diagnostics) uses the SYSTIMER via `esp_hal::time::Instant`.

The `main()` function itself continues to run as the scheduler's main task. There is no separate radio task: esp-radio is driven synchronously from the main loop through `embassy-futures::block_on` for its async scan APIs.

---

## Boot Sequence in `main()`

The boot sequence in `src/main.rs` is entirely linear — a single long `fn main() -> !` with no sub-threads. Each section below maps to a named region in the source.

### 1. HAL init and CPU clock

```rust
let peripherals = esp_hal::init(
    esp_hal::Config::default().with_cpu_clock(CpuClock::max())
);
```

`esp_hal::init` programs both LX7 cores to their maximum clock (240 MHz on the S3), configures the watchdog timer, and returns a `Peripherals` singleton that holds every hardware resource. All subsequent peripheral constructors consume fields of this singleton.

### 2. Heap allocation

```rust
esp_alloc::heap_allocator!(size: 72 * 1024);
```

This macro places a `static mut [u8; 72*1024]` in BSS and registers it as the global allocator. **72 KB** is the working budget for the radio stack (Wi-Fi or BLE, never both concurrently — see the Memory section below). Nothing allocates until code explicitly calls `alloc::vec!`, `alloc::format!`, or `Box::new`.

### 3. Backlight PWM (LEDC on GPIO38)

The LEDC peripheral drives the display backlight at **1200 Hz** with a **10-bit** duty resolution. Two design constraints drove these numbers:

- At 8-bit resolution on the 80 MHz APB clock, the required divider (~1221) exceeds the LEDC hardware maximum (~1024), causing `configure()` to return `Err(Divisor)` and a panic at boot.
- The onboard WS2812 LED shares the backlight power rail. At low PWM frequencies (~256 Hz, near the WS2812's ~400 Hz latch response), the rail ripples and the LED flickers visibly. 1200 Hz sits above that response band and below the ~5 kHz at which this ST7789 panel collapses to black above ~80% duty.

The backlight starts at **duty 0** (off) and is raised only after the display GRAM is cleared to black. This prevents the "white flash" that appears when an uninitialised framebuffer is blitted to the panel while the backlight is already on.

### 4. Display: SPI2 + ST7789

The [Sitronix ST7789](https://www.rhydolabz.com/documents/33/ST7789.pdf) display controller is connected over SPI2 at **40 MHz**. The [mipidsi](https://github.com/almindor/mipidsi) crate provides the display driver, configured for:

- Physical size: 135 × 240 pixels (the Cardputer's 1.14" IPS panel)
- Display offset: (52, 40) — the controller's GRAM is 240 × 320; the panel window is offset within it
- `ColorInversion::Inverted` — the panel requires inverted colour polarity
- `Orientation::Deg90` — landscape mode

A 4 KB heap-allocated SPI staging buffer (`alloc::vec![0u8; 4096].into_boxed_slice()`) is passed to the `SpiInterface`. Without it, mipidsi would send one SPI transaction per pixel row (135 transactions per frame). With 4 KB chunks, a full 240 × 135 × 2 = 64,800-byte blit requires only ~16 transactions.

### 5. Offscreen framebuffer

```rust
static mut FB_DATA: [Rgb565; fb::W * fb::H] = [Rgb565::new(0, 0, 0); fb::W * fb::H];
```

The framebuffer is a **240 × 135 × 2 = 64,800-byte static**. All drawing happens into `fb::FrameBuf` (a wrapper over this static), and the entire buffer is blitted to the display in one `display.set_pixels(0, 0, 239, 134, fbuf.pixels())` call per frame. This double-buffering approach eliminates tearing: the user never sees a partially-updated frame.

### 6. SD card: SPI3 + embedded-sdmmc

The SD card uses SPI3 at a **two-phase clock strategy**:

1. SD spec requires card initialisation at ≤ 400 kHz ([SD Physical Layer Simplified Specification](https://www.sdcard.org/downloads/pls/)). The SPI bus starts at 400 kHz.
2. After `sd.num_bytes()` forces card acquisition (the `embedded-sdmmc` lazy-init), the bus is re-clocked to **20 MHz** via `apply_config`. This raises emulator ROM bank reads from ~0.3 s to near-instant and web UI file uploads from ~50 KB/s to ~2.5 MB/s.

The [embedded-sdmmc](https://github.com/rust-embedded-community/embedded-sdmmc-rs) crate provides FAT16/FAT32 volume management (the `VolumeManager` type). It is used throughout the firmware for config load/save, file browser, audio player track listing, ROM loading, and wordlist reading.

### 7. Config load

```rust
let mut config = crate::config::Config::new();
config.load(&vm); // best-effort; no card / no file -> defaults
config.apply_lang();
let _ = backlight.set_duty(bl_pct(config.disp_bright));
```

`Config` is the central user-settings struct (display brightness, synth start mode, sort order, language index, etc.). It is serialised to a plain text file on the SD card. `apply_lang()` writes the saved language index into the `i18n::LANG` atomic before any text is drawn, so the first frame is already localised.

`OffloadCfg` (WPA crack-offload server config) is loaded separately from `/OFFLOAD.CFG`.

### 8. Battery ADC

GPIO10 is connected to a 2:1 resistive divider on the LiPo rail. The ADC is read once at boot using curve-calibrated attenuation (`AdcCalCurve`, `Attenuation::_11dB`) and the result is multiplied by 2 to recover the battery voltage in millivolts. `battery::set()` stores the level and "present" flag in atomics read by `theme::draw_battery()` during every topbar repaint.

### 9. WS2812 LED (GPIO21, RMT channel 0)

The onboard single-pixel [WS2812B](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf) RGB LED is driven by the ESP32-S3's [RMT (Remote Control Transceiver)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/rmt.html) peripheral — a hardware pulse generator that encodes arbitrary bit patterns as precise on/off times without CPU intervention. The RMT channel is configured with `idle_output = true` and `idle_output_level = Low` to hold the data line low between frames, preventing spurious re-latching on the shared backlight rail.

The LED is **cleared before the splash** (not after) so its random power-on state does not glow white through the boot animation. The main loop later drives it with a sine-wave animation gated on full backlight brightness (≥10) — at any reduced brightness the backlight rail ripples too much for clean WS2812 operation.

### 10. IR transmitter (GPIO44, RMT channel 1)

GPIO44 is the ESP32-S3's `U0RXD` console pin. The ROM's UART-detach sequence can leave its RTC digital pad-hold latched, freezing the pad at its boot drive level. This causes the RMT transmitter to return TX-OK from the driver while nothing actually reaches the pad — camera-confirmed zero IR emission. The fix is a direct RTC register write:

```rust
unsafe {
    let rtc = &*esp32s3::RTC_CNTL::PTR;
    rtc.dig_pad_hold().write(|w| w.dig_pad_hold().bits(0));
    rtc.dig_iso().modify(|_, w| w.dg_pad_force_unhold().set_bit());
}
```

This clears all digital pad-holds before GPIO44 is reconfigured for RMT. See [[Misc Apps]] for the NEC/RC5/RC6/Sony IR protocol implementation.

### 11. Splash screen

```rust
if config.intro_on {
    splash::run(&mut display, &mut delay);
}
```

A skippable animated boot screen. Disabled by the user in Settings.

### 12. App object construction

All app structs are allocated on `main()`'s stack frame before the scheduler starts:

```rust
let mut synth   = synth::Synth::new();
let mut browser = browser::Browser::new();
let mut hacking = hacking::Hacking::new();
let mut radio   = radio::Radio::new(peripherals.WIFI, peripherals.BT);
// ... etc.
```

`radio::Radio` takes ownership of the WIFI and BT peripheral singletons. It does **not** initialise the radio hardware here — that happens lazily on first use (the first scan, BLE scan, or attack in the Hacking menu).

### 13. I2C bus: keyboard + audio codec + IMU

A single `I2c` bus (SDA=GPIO8, SCL=GPIO9, 400 kHz) serves three devices:

| Device | Address | Purpose |
|--------|---------|---------|
| TCA8418 | 0x34 | 8×10 key-event controller (keyboard matrix) |
| ES8311 | 0x18 | Audio CODEC (DAC configuration, clocking) |
| BMI270 | — | 6-axis IMU (Level + Step counter apps) |

`es8311::init`, `tca8418::init`, and `bmi270::init` each return `Result`; failures set the `audio_ok` / `kbd_ok` flags displayed as status dots in the top-right corner.

### 14. I2S audio output

The [I2S](https://en.wikipedia.org/wiki/I%C2%B2S) peripheral (BCLK=GPIO41, WS=GPIO43, DOUT=GPIO42) drives the [NS4150B](https://www.nsiway.com.cn/product/detail/id/83.html) class-D amplifier via the ES8311 DAC. The firmware uses the `I2S0` master in TDM Philips mode at 16 kHz stereo, 16-bit samples. Audio is produced by the synth/player in 256-frame chunks (512 `i16` samples = 1024 bytes) and pushed into a circular DMA ring.

The DMA ring has two size variants controlled by Cargo features:

- **Normal builds**: 32,000-byte ring (approx. 0.5 s buffer) — ample headroom for emulator ROM loads, etc.
- **`emugbc` build**: 8,184-byte ring — the Game Boy Color core needs the RAM. The exact size 8,184 = 3 × 2,728 ensures three equal DMA descriptors with no short tail; a short tail (e.g., 8 bytes) causes a periodic click at every circular wrap.

The transfer is held in `Option<...>` and can be recreated via raw pointer if the ring wedges due to an overlong stall (>128 ms in the normal build). This is the **only** use of `unsafe` raw pointer aliasing in the audio path; the safety invariant is that `i2s_tx` and `tx_buffer` both outlive all transfers, and only one transfer exists at a time.

### 15. esp-rtos scheduler start and self-tests

```rust
esp_rtos::start(timg0.timer0, sw_int.software_interrupt0);
```

After this point the preemptive scheduler is running. Optional self-test features (`selftest`, `networktest`) run blocking serial diagnostics here before falling through to the normal main loop.

### 16. Main loop

The firmware enters an infinite `loop { ... }` that runs as the scheduler's main task.

---

## The `Screen` Enum and App State Machine

The active application is tracked by a single `Screen` enum:

```rust
#[derive(Clone, Copy, PartialEq, Eq)]
enum Screen {
    Menu, Repl, Games,
    #[cfg(feature = "emu")] Emu,
    Stopwatch, Sysinfo, Notes, Misc,
    Synth, WebUi, Player, Browser,
    Settings, Charge, Hacking,
}
```

There is no dynamic dispatch — each variant is a compile-time known app. The main loop dispatches all keyboard events and per-frame work through a `match screen { ... }` block. Navigation between screens is explicit assignment: `screen = Screen::Menu`.

The ESC key (physical key at row 0, col 0, constant `K_HOME`) is the universal "go back" action. Hierarchical apps (`Hacking`, `Games`, `Misc`, `WebUi`, `Player`, `Notes`, `Settings`) implement a `back()` method returning `bool`; if it returns `false` the firmware returns to `Screen::Menu`. Flat apps (Synth, Repl, Sysinfo, etc.) always pop to menu on ESC.

### Per-frame keyboard routing

```
loop {
    // 1. Drain TCA8418 key-event FIFO (up to all queued events)
    //    - synthesize hold-to-repeat (280 ms initial delay, 120 ms rate)
    //    - Caps toggle key handled first (caps state per app)
    //    - EMU screen gets press+release (held game buttons)
    //    - Screen-off: any key wakes, consumes the key
    //    - ESC: back navigation
    //    - match screen { ... }: forward to active app
    // 2. Per-frame work (audio DMA fill, LED animation, battery poll,
    //    G0 button, radar tick, screen-sleep timer)
    // 3. Display blit: set_pixels if dirty flag is set
}
```

Hold-to-repeat is purely software: `kbd_held: Option<(u8, u8)>` stores the row/col of the currently held key. Non-repeatable keys (Enter, ESC, Shift) are excluded. The emulator app is special: it processes both press and release events so game buttons can be held.

---

## `theme.rs` — Shared Visual Design System

`src/theme.rs` provides a minimal set of shared colour tokens and drawing primitives used by every screen. The design language is inspired by [shadcn/ui](https://ui.shadcn.com/): **neutral (near-black) surfaces with a single accent colour**.

### Colour Tokens

All colours are `embedded_graphics::pixelcolor::Rgb565` (16-bit, 5 red / 6 green / 5 blue — [RGB565 format](https://en.wikipedia.org/wiki/High_color#16-bit_high_color)).

| Token | Rgb565 constructor | Role |
|-------|-------------------|------|
| `BG` | `new(1,2,1)` | Near-black background |
| `SURFACE` | `new(3,6,3)` | Card/panel fill |
| `SURFACE2` | `new(5,10,5)` | Raised/selected fill |
| `BORDER` | `new(6,12,6)` | Hairline dividers |
| `BORDER_HI` | `new(9,18,9)` | Active border |
| `FG` | `new(31,63,31)` | White foreground text |
| `MUTED` | `new(19,38,19)` | Secondary text |
| `FAINT` | `new(13,26,13)` | Hints, disabled |
| `DESTRUCTIVE` | `new(29,17,8)` | Red (errors, low battery) |
| `accent()` | dynamic | Per-app hue from palette wheel |

The `ACCENT` global is stored as a packed `u32` in an `AtomicU32` so it can be read from the drawing functions without a mutex:

```rust
static ACCENT: AtomicU32 = AtomicU32::new(0xF800); // default: red

pub fn set_accent_rgb(c: Rgb565) {
    ACCENT.store(c.into_storage() as u32, Ordering::Relaxed);
}
pub fn accent() -> Rgb565 { rgb565(ACCENT.load(Ordering::Relaxed) as u16) }
```

### Fonts

Two monospace fonts from `embedded-graphics`'s built-in ASCII set:

- `TITLE_FONT`: `FONT_8X13_BOLD` — top bar app names, large labels
- `BODY_FONT`: `FONT_6X10` — body text, lists, battery percentage

### Widget Primitives

Every screen builds its UI from a small set of functions:

| Function | Purpose |
|----------|---------|
| `clear(d)` | Fill the framebuffer with `BG` |
| `topbar(d, title)` | Bold title left, battery+WiFi indicator right, hairline at y=17 |
| `fill(d, x, y, w, h, c)` | Filled rectangle |
| `hline(d, y, c)` | Full-width horizontal line |
| `line(d, x0,y0,x1,y1,c)` | Arbitrary line (used by radar sweeps) |
| `ring(d, cx,cy,r,c)` | Stroked circle |
| `disc(d, cx,cy,r,c)` | Filled circle |
| `text` / `text_right` / `text_center` | Text at baseline/top, left/right/center aligned |
| `card(d, x,y,w,h, accent)` | Rounded rectangle; accent border when selected |
| `badge(d, x_right,y, s, accent)` | Small pill badge (right-aligned) |
| `hint(d, s)` | Faint bottom hint strip |
| `meter(d, x,y,w,h, frac, accent)` | Rounded progress bar |
| `ticks(d, x,y,n, filled, accent)` | Row of N tick marks |

### Top-bar Indicators

`topbar()` calls two sub-functions:

- **`draw_battery()`**: reads `hal::battery::level()` and `hal::battery::present()` (atomic u8 + bool); draws a 15×9 icon with a fill proportional to charge level (red below 20%), a 2×3 terminal nub, and a percentage string. If no battery is detected, shows `--`.
- **`wifi_icon()`**: reads `radio::wifi_connected()` (an atomic bool set by `radio::Radio`); draws three ascending bars — bright accent when connected, dim with a diagonal slash when disconnected.

---

## `palette.rs` — Per-App Accent Colours

`src/palette.rs` implements a **16-slot HSV hue wheel** that maps each app's menu position to a vivid, evenly-spaced colour. The algorithm converts HSV (Hue, Saturation, Value) to RGB, then packs it into RGB565.

### HSV to RGB Conversion

[HSV](https://en.wikipedia.org/wiki/HSL_and_HSV) represents colour as hue (0°–360°, or 0.0–1.0 normalised), saturation (0–1), and value/brightness (0–1). The conversion sextant formula is a faithful port of a JavaScript colour generator:

```rust
fn hsv_to_rgb(h: f32, s: f32, v: f32) -> (u8, u8, u8) {
    let i = libm::floorf(h * 6.0) as i32;  // sextant index (0..5)
    let f = h * 6.0 - i as f32;            // fractional position in sextant
    let p = v * (1.0 - s);
    let q = v * (1.0 - f * s);
    let t = v * (1.0 - (1.0 - f) * s);
    let (r, g, b) = match i.rem_euclid(6) {
        0 => (v, t, p),   1 => (q, v, p),
        2 => (p, v, t),   3 => (p, q, v),
        4 => (t, p, v),   _ => (v, p, q),
    };
    ((r * 255.0) as u8, (g * 255.0) as u8, (b * 255.0) as u8)
}
```

`libm` provides `floorf` in `no_std` environments (no `std::f32::floor`). The `rem_euclid(6)` handles any floating-point edge cases that might push `i` to 6.

### The Hue Wheel

```rust
pub const WHEEL: usize = 16;

pub fn wheel(i: usize) -> Rgb565 {
    let h = (i % WHEEL) as f32 / WHEEL as f32;
    let (r, g, b) = hsv_to_rgb(h, 1.0, 1.0);  // full saturation and value
    rgb565(r, g, b)
}
```

With 16 slots and step `1/16 = 0.0625`, hues are spaced 22.5° apart around the colour circle. All colours are at full saturation and full value — vivid, no pastels. The resulting sequence across the menu:

| Slot | Approx. hue | Colour | App |
|------|-------------|--------|-----|
| 0 | 0° | red | Hacking |
| 1 | 22.5° | orange-red | Synthwave |
| 2 | 45° | amber | File Browser |
| 3 | 67.5° | yellow | Charge |
| 4 | 90° | chartreuse | Settings |
| … | … | … | … |

When the user navigates to an app, `menu::draw()` calls `theme::set_accent_rgb(palette::wheel(i))` with the app's menu slot index, updating the global accent for all subsequent draws — including the WS2812 LED colour.

---

## `i18n/` — Bilingual EN/TR String Tables

`src/i18n/mod.rs` provides a zero-overhead runtime localisation system. The design is:

1. **No format strings at runtime** — all UI strings are `&'static str` literals baked into the firmware binary.
2. **No per-string allocation** — the type `Msg` is simply `[&'static str; COUNT]`, a fixed-size array indexed by language.
3. **One global atomic** — the current language is an `AtomicU8`, updated only in Settings.

```rust
pub const COUNT: usize = 2;
pub const NAMES: [&str; COUNT] = ["English", "Turkce"];
pub type Msg = [&'static str; COUNT];

static LANG: AtomicU8 = AtomicU8::new(0); // 0 = English

pub fn t(m: Msg) -> &'static str {
    m[LANG.load(Ordering::Relaxed) as usize]
}
```

A call site looks like `i18n::t(app::SCANNING)`, which resolves at runtime to either `"Scanning..."` or `"Taraniyor..."` depending on `LANG`. Because `t()` is `#[inline]`, the array index load and branch is typically two instructions — no overhead compared to a hardcoded string.

### Translation Catalogs

Each app has a dedicated catalog module under `src/i18n/`:

```
src/i18n/
  mod.rs        — Msg type, t(), set_idx(), LANG atomic
  app.rs        — cross-screen messages (CONNECT_FAILED, SCANNING, FRAMES, …)
  menu.rs       — home screen labels
  hacking.rs    — Hacking suite tool names and status strings
  settings.rs   — Settings screen labels and values
  webui.rs      — Web UI dashboard strings
  … (one file per app/screen)
```

Example from `app.rs`:

```rust
pub const SCANNING: Msg = ["Scanning...", "Taraniyor..."];
pub const FRAMES:   Msg = ["frames",      "cerceve"];
pub const JOINING:  Msg = ["Joining...",  "Baglaniyor..."];
```

### Turkish Without Diacritics

The display font (`FONT_6X10`, `FONT_8X13_BOLD`) is the 7-bit ASCII character set — it has no glyphs for `ç ş ı ğ ü ö`. Turkish strings are therefore written without diacritics: `ç→c`, `ş→s`, `ı→i`, `ğ→g`, `ü→u`, `ö→o`. The result is fully readable in Turkish while guaranteeing correct rendering on the ST7789 panel without requiring an ISO-8859-9 or Unicode-capable font driver.

Switching language in Settings calls `i18n::set_idx(n)` and immediately redraws the current screen; no reboot is needed.

---

## Memory Model: 512 KB SRAM, No PSRAM

The ESP32-S3 in the Cardputer ADV has **512 KB of internal SRAM** and **no external PSRAM**. The major memory consumers are:

| Region | Size | Description |
|--------|------|-------------|
| `FB_DATA` static | 64,800 B (~63 KB) | Offscreen framebuffer (240×135×2 B) |
| Heap (`esp_alloc`) | 72,768 B (72 KB) | Radio stack, SPI staging buffer, alloc temporaries |
| I2S DMA ring | 32,000 B (normal) / 8,184 B (`emugbc`) | Audio circular DMA buffer |
| BMI270 config blob | ~8 KB | IMU configuration firmware uploaded at init |
| Stack frames | ~51–80 KB | `main()` + scheduler overhead |
| `.data` / `.rodata` / `.bss` | remainder | Code, constants, zero-init globals |

The 72 KB heap is a hard ceiling. The radio stack (esp-radio 0.18) fully de-initialises on `Radio::shutdown()` / `Drop`, releasing all its allocations back to the heap. However, due to [heap fragmentation](https://en.wikipedia.org/wiki/Fragmentation_(computing)#External_fragmentation), the freed blocks may not be contiguous enough for a subsequent large allocation.

### The Radio-Then-Emulator/Player Fragmentation Caveat

The esp-radio stack allocates internal structures in multiple small non-contiguous blocks. When the radio shuts down, these blocks are freed — but the heap allocator (a simple linked-list allocator in esp-alloc) cannot always coalesce non-adjacent freed chunks into the single large contiguous region that the emulator ROM cache or the MP3 decoder's ~59 KB working set requires.

**Symptoms**: after using any radio tool in the Hacking menu, switching to Player or Game Boy may show a "low memory" error screen even though system info reports sufficient free bytes in total. "Free bytes" counts all freed blocks individually; "allocatable bytes" — the largest single allocation possible — is smaller.

**Correct fix**: reboot the device. The firmware handles this explicitly: the "low memory" screen offers ENTER to call `esp_hal::system::software_reset()`. This resets the heap from scratch, making all 72 KB available as one contiguous region. The firmware's Player and emulator launch paths also call `radio.shutdown()` proactively before attempting allocation, to maximise the chance of success without a reboot.

**Not a leak**: esp-radio 0.18 correctly frees all its allocations on shutdown. The issue is purely structural fragmentation — a known characteristic of embedded bump/linked-list heaps without a compacting garbage collector.

### PSRAM Probe Feature

A compile-time diagnostic feature `psramprobe` calls `esp_hal::psram::Psram::new()` at boot and prints the detected PSRAM size over serial:

```rust
#[cfg(feature = "psramprobe")]
{
    let psram = esp_hal::psram::Psram::new(peripherals.PSRAM, ...);
    let (addr, size) = psram.raw_parts();
    esp_println::println!(">>> PSRAM PROBE: {} bytes @ {:p} <<<", size, addr);
}
```

`Psram::new()` returns safely with a 0-byte range if no chip is present. This was used to confirm the Cardputer ADV has no fitted PSRAM and to drive the decision to store Game Boy ROMs in flash partitions rather than PSRAM.

---

## Module Tree

```
src/
  main.rs          — boot sequence + main loop (Screen enum, event routing)
  theme.rs         — colour tokens + widget drawing primitives
  palette.rs       — HSV hue wheel for per-app accent colours
  i18n/
    mod.rs         — Msg type, t(), LANG atomic
    app.rs         — cross-screen strings
    hacking.rs     — Hacking suite strings
    … (one file per app/screen)
  config.rs        — Config + OffloadCfg structs (load/save to SD)
  hal/
    battery.rs     — ADC battery level (atomic cache)
    bmi270.rs      — IMU driver (I2C)
    es8311.rs      — audio CODEC driver (I2C)
    fb.rs          — FrameBuf wrapper (W=240, H=135)
    ir.rs          — IR transmitter (RMT, NEC/RC5/RC6/Sony)
    keymap.rs      — TCA8418 row/col to character mapping
    tca8418.rs     — key-event controller driver (I2C)
    usb_hid.rs     — USB HID mouse+keyboard (OTG FS, lazy claim)
    ws2812.rs      — WS2812 LED encoder (RMT pulse stream)
  radio/           — WiFi/BLE stack + attack/recon payloads
  apps/            — all app screens (synth, hacking, browser, player, …)
```

---

## References

- [ESP32-S3 Technical Reference Manual](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf) — Espressif Systems. RMT peripheral, LEDC, I2S, ADC, RTC pad-hold registers.
- [esp-hal](https://github.com/esp-rs/esp-hal) — Rust bare-metal HAL for Espressif chips.
- [esp-radio (formerly esp-wifi)](https://github.com/esp-rs/esp-radio) — Wi-Fi/BLE stack for esp-hal.
- [embedded-hal v1.0](https://github.com/rust-embedded/embedded-hal) — Standard embedded Rust peripheral trait set.
- [embedded-graphics](https://github.com/embedded-graphics/embedded-graphics) — 2D graphics library for embedded targets.
- [mipidsi](https://github.com/almindor/mipidsi) — Generic MIPI DBI display driver (ST7789 support).
- [embedded-sdmmc](https://github.com/rust-embedded-community/embedded-sdmmc-rs) — FAT16/FAT32 SD card driver for embedded Rust.
- [smoltcp](https://github.com/smoltcp-rs/smoltcp) — no_std TCP/IP stack (used by Evil Portal / Web UI).
- [Rust RFC 1184: stabilize no-std](https://rust-lang.github.io/rfcs/1184-stabilize-no-std.html) — The Rust RFC defining the `#![no_std]` attribute.
- [RGB565 colour format](https://en.wikipedia.org/wiki/High_color#16-bit_high_color) — Wikipedia.
- [HSV colour model](https://en.wikipedia.org/wiki/HSL_and_HSV) — Wikipedia.
- [I²S audio interface standard](https://en.wikipedia.org/wiki/I%C2%B2S) — Wikipedia. Original specification: Philips Semiconductors, "The I2S Bus Specification," 1996.
- [WS2812B datasheet](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf) — Worldsemi.
- [SD Physical Layer Simplified Specification](https://www.sdcard.org/downloads/pls/) — SD Association. Defines the ≤400 kHz initialisation clock requirement.
- [Heap fragmentation](https://en.wikipedia.org/wiki/Fragmentation_(computing)#External_fragmentation) — Wikipedia.
- [Sitronix ST7789 display controller datasheet](https://www.rhydolabz.com/documents/33/ST7789.pdf) — Sitronix Technology.
