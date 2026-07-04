# External ILI9341 Screen

The Cardputer ADV has a tiny built-in 1.14" display. The **`extscreen`** feature drives a **second, larger display** — a 2.8" [ILI9341](https://www.digikey.com/htmldatasheets/production/1640716/0/0/1/ili9341.html) SPI panel — wired onto the SD card's SPI bus, and renders a **native 320×240 home menu** on it (the rest of the UI is mirrored, upscaled). It is a hardware mod + an opt-in build flag; the default firmware is byte-identical when the flag is off.

This page covers the panel, the exact wiring, and the firmware path (shared SPI bus, `mipidsi` second display, the blit routing, and why the home menu is drawn natively while everything else is upscaled).

> **Off by default.** Build with `--features extscreen` (or flash the `echoputer-extscreen.bin` release variant — see [Building & Releases](Building-Features-and-Releases)). With the flag off, none of this code is compiled and the SD bus keeps its exclusive owner.

---

## Why a second display at all

The internal panel is an **ST7789** (240×135 landscape) on **SPI2** — see [Hardware and Pinout](Hardware-and-Pinout). It is the primary display and the whole UI is authored for its 240×135 framebuffer. The external ILI9341 is a *companion*: a big, readable mirror for a desk/lab setup (the reference build that proved it on this board is [guicmg/cardputer_adv_external_screen](https://github.com/guicmg/cardputer_adv_external_screen), an Arduino project — Echoputer's driver is pure-Rust `no_std`).

The ESP32-S3 exposes only **two** general-purpose SPI controllers (SPI0/SPI1 are tied to flash/PSRAM). SPI2 already drives the internal panel; the only SPI broken out on the EXT header is **SPI3**, which is also the microSD card's bus. So the external panel must **share SPI3 with the SD card** — see [Firmware: sharing SPI3](#firmware-sharing-spi3) below.

---

## The panel

| Property | Value |
|----------|-------|
| Controller | [ILI9341](https://www.digikey.com/htmldatasheets/production/1640716/0/0/1/ili9341.html), 240×320 native (portrait) |
| Module | Red 2.8" board, silkscreen `HSD028309` (a.k.a. MSP2807-class); single-row 14-pin header `J2` + a 4-pin `J4` |
| Interface | 4-wire SPI (write-only for the LCD; `SDO`/MISO is only used by the touch controller) |
| Touch | [XPT2046](https://grobotronics.com/images/datasheets/xpt2046-datasheet.pdf) resistive, on the same SPI bus (own chip-select) — **not used** by the firmware yet |
| Logic level | 3.3 V-safe inputs → no level shifter for the S3's 3.3 V GPIO |
| VCC | Tolerates **5 V** (onboard regulator + level shifters); `J4` = microSD slot |

The LCD's `SDO`/MISO line is left **unconnected**: the panel is driven write-only, so nothing reads back from it, and leaving `SDO` off the shared MISO net avoids bus contention while the panel is selected.

---

## Wiring

### The Cardputer ADV EXT 2×7 header

The ADV breaks out an **EXT 2.54-14P (2×7)** header on the rear (source: [M5Stack Cardputer-Adv docs](https://docs.m5stack.com/en/core/Cardputer-Adv)). It is the only place SPI3 is exposed:

| pos | left column | pos | right column |
|----:|-------------|----:|--------------|
| 1 | RESET · G3 | 2 | 5VIN |
| 3 | INT · G4 | 4 | GND |
| 5 | BUSY · G6 | 6 | 5VOUT |
| 7 | **SCK · G40** | 8 | G8 |
| 9 | **MOSI · G14** | 10 | G9 (I2C SCL — avoid) |
| 11 | **MISO · G39** | 12 | G13 (UART RX) |
| 13 | **CS · G5** | 14 | G15 (UART TX) |

Broken-out GPIOs: **G3, G4, G5, G6, G8, G9, G13, G14, G15, G39, G40**, plus power **5VIN / 5VOUT / GND**. There is **no 3V3 pin** on this header (or on the HY2.0 Grove connector, which carries GND / 5V / G2 / G1). `G40 / G14 / G39` are physically the microSD's SPI3 bus.

### Screen-only connections (8 wires)

The display needs no breadboard and no jumper "bridge": the EXT header has **two 5 V pins**, so `VCC` and the backlight `LED` each get their own supply. This mapping is guicmg-proven on the ADV:

| ILI9341 pin | ← Cardputer EXT pin | Net |
|-------------|---------------------|-----|
| `VCC` | **pin 2** (5VIN) | 5 V |
| `LED` (backlight) | **pin 6** (5VOUT) | 5 V |
| `GND` | **pin 4** | GND |
| `SCK` | **pin 7** (G40) | SPI3 clock (shared w/ SD) |
| `SDI` / MOSI | **pin 9** (G14) | SPI3 MOSI (shared w/ SD) |
| `CS` | **pin 13** (G5) | LCD chip-select |
| `RESET` | **pin 12** (G13) | LCD reset |
| `DC` | **pin 14** (G15) | data/command |
| `SDO` / MISO | *unconnected* | write-only LCD |
| `T_*` (touch) | *unconnected* | touch not used yet |

Notes:
- **`G5` / `G13` / `G15` are ordinary GPIOs here.** The S3's boot-strapping pins are GPIO0/3/45/46 — `G5` is *not* a strap. `G13`/`G15` carry the header's UART RX/TX labels but are free (you just cannot run the hardware serial console on them while the display uses them).
- Only **SCK/MOSI/MISO** are shared with the SD card (SPI is multi-drop; each device has its own CS). The single-threaded main loop guarantees only one CS is asserted at a time.
- Adding a **[CC1101 sub-GHz radio](Hardware-and-Pinout)** later coexists on the same SPI3 (its own CSN + GDO0), but it needs a **3.3 V regulator** (the headers only give 5 V, and the CC1101's max is 3.6 V) — the ILI9341, being 5 V-tolerant, does not.

---

## Firmware: sharing SPI3

By default the SD card owns SPI3 through an `ExclusiveDevice`. To share it, the bus is wrapped in a `RefCell` and each consumer gets its own [`embedded-hal-bus`](https://docs.rs/embedded-hal-bus) `RefCellDevice` with its own CS pin:

```rust
let spi3_bus = core::cell::RefCell::new(sd_spi);            // shared SPI3
let sd_dev  = RefCellDevice::new(&spi3_bus, sd_cs, Delay::new())?;   // CS = G12 (internal SD)
// (extscreen) a second device with CS = G5:
let ext_dev = RefCellDevice::new(&spi3_bus, ext_cs, Delay::new())?;
```

`RefCellDevice` is single-thread-only and does its arbitration with a runtime borrow, which is exactly right here: the render loop is one task, so the SD and the display never transact concurrently. This change is contained to `main.rs` — every SD consumer (`Web UI`, `Player`, emulator, config) is generic over the block device, so nothing else changed. The bus is clocked at **20 MHz** for both devices after the SD's mandatory ≤400 kHz acquisition.

### The second `mipidsi` display

The external panel is a second [`mipidsi`](https://docs.rs/mipidsi) display, model `ILI9341Rgb565`, brought up **after** the internal panel and a ~100 ms settle (guicmg's ordering, so it does not garbage during the boot/strap window):

```rust
Builder::new(ILI9341Rgb565, ext_di)
    .display_size(240, 320)
    .orientation(Orientation::new().rotate(Rotation::Deg270).flip_horizontal())
    .color_order(ColorOrder::Bgr)
    .reset_pin(ext_rst)
    .init(&mut delay)?;
```

Two panel-specific tunings were needed for this exact module/mount:
- **`ColorOrder::Bgr`** — these red ILI9341 boards are BGR panels; `mipidsi` defaults to RGB, which swaps red↔blue.
- **`Deg270` + `flip_horizontal`** — landscape and right-side-up for how the panel sits in the lid (Deg90 came up upside-down; Deg270 alone was mirrored).

### Blit routing

The internal UI renders into one 240×135 framebuffer (`fb::FrameBuf`) and blits once per frame. The `present!` macro fans that out; on the `extscreen` build it calls `ext_present`, which routes each frame:

| On screen… | External panel gets… |
|------------|----------------------|
| **Home menu** | the **native 320×240 menu** (`menu::draw_ext`), redrawn only when the selection/scroll changes |
| any other screen | the 240×135 framebuffer **upscaled** 4/3 to 320×180 (`blit_fb_ext`, nearest-neighbor, letterboxed) |

Both `blit_fb`, `blit_fb_ext`, and `ext_present` are `#[inline(never)]`: inlining `set_pixels` at every one of the ~24 blit sites (doubled once the external screen mirrors) pushed `main`'s `.text`/`.literal` past the Xtensa [`l32r`](https://0x04.net/~mwk/doc/xtensa.pdf) literal-pool range and the image failed to link ("literal target out of range"). One out-of-line copy per display type keeps `main` small.

---

## Why the home menu is native but the rest is upscaled

Rendering the *whole* UI natively at 320×240 was scoped and rejected on two grounds:

1. **RAM.** A second 320×240 RGB565 framebuffer is **150 KB**. The Cardputer ADV has **no PSRAM**, and 150 KB does not fit alongside the existing 64 KB framebuffer + the 72 KB radio heap on the `emu`/`emugbc` builds (the Game Boy Color core's static banks already leave the CPU0 stack at ~51 KB). See [Architecture and Boot](Architecture-and-Boot) for the memory map.
2. **Churn.** The UI is laid out with hardcoded 240×135 coordinates and fixed fonts across ~28 screen draw functions — a full re-layout would be ~500+ lines and a large regression risk.

The compromise: the **home menu** — the screen you look at most — is redrawn *natively* straight to the panel (`menu::draw_ext`) with bigger fonts (`FONT_10X20` title, `FONT_9X15` subtitle) and three tall cards, using no second framebuffer at all. Every other screen falls back to the upscaled mirror (soft/blocky, but no extra RAM). This gives a crisp, full-screen menu on all builds without the framebuffer or the re-layout cost. Additional key screens can be given their own `draw_ext`-style native renderers over time.

---

## Build & flash

```bash
cargo build --release --features extscreen
# or use the CI-published prebuilt:
espflash write-bin 0x10000 echoputer-extscreen.bin
```

`extscreen` combines freely with the other feature flags (e.g. `--features extscreen,emugbc`); CI publishes a base+`extscreen` image as the `echoputer-extscreen.bin` [release variant](Building-Features-and-Releases). The feature adds no C compile (pure Rust).

### If the panel looks wrong

| Symptom | Fix |
|---------|-----|
| Red and blue swapped | already handled by `ColorOrder::Bgr`; a non-BGR panel would need `ColorOrder::Rgb` |
| Upside-down | swap `Rotation::Deg270` ↔ `Deg90` |
| Mirrored (text reads backwards) | toggle `.flip_horizontal()` |
| Black screen | check the 8 wires (esp. the two 5 V pins and CS=G5/DC=G15/RST=G13) and that the panel's `J2` header pins are soldered |

---

## See also

- [Hardware and Pinout](Hardware-and-Pinout) — the full board pinout, internal ST7789, SPI2/SPI3 buses
- [Building & Releases](Building-Features-and-Releases) — feature flags, the seven shippable variants, CI matrix
- [Architecture and Boot](Architecture-and-Boot) — the framebuffer, memory map, and boot ordering
