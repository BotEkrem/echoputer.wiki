# Hardware and Pinout

The M5Stack Cardputer ADV is a palm-sized ESP32-S3-based computer with a built-in QWERTY keyboard, colour display, speaker, IMU, SD card slot, RGB LED, IR transmitter, and battery management — all on one PCB. Echoputer brings up every one of these peripherals from bare Rust with no IDF app framework. This page documents each peripheral: what it is, what bus and pins it sits on, how the firmware initialises and talks to it, and the hardware quirks that matter in practice.

---

## The ESP32-S3 SoC

The Cardputer ADV is built around Espressif's **ESP32-S3** SoC — a dual-core [Xtensa LX7](https://www.cadence.com/en_US/home/tools/ip/tensilica-ip/licensable-cores/xtensa-lx7.html) running at 240 MHz with 512 KB of on-chip SRAM, 384 KB of ROM, no external PSRAM on this module, integrated 802.11b/g/n WiFi, Bluetooth 5 LE, and a rich set of on-chip peripherals: two SPI masters, one I2S interface, two I2C controllers, an RMT (Remote Control) peripheral, a 12-bit SAR ADC, and OTG USB. All of the firmware's peripheral drivers work through [esp-hal 1.1.1](https://github.com/esp-rs/esp-hal), a community-maintained `no_std` Rust HAL.

The full pin assignment is:

| Peripheral | Function | GPIO |
|---|---|---|
| ST7789V2 display | SPI2 SCK | 36 |
| ST7789V2 display | SPI2 MOSI | 35 |
| ST7789V2 display | SPI2 CS | 37 |
| ST7789V2 display | DC (data/command) | 34 |
| ST7789V2 display | RST | 33 |
| ST7789V2 display | Backlight | 38 |
| TCA8418 keyboard | I2C SDA | 8 |
| TCA8418 keyboard | I2C SCL | 9 |
| BMI270 IMU | I2C SDA (shared) | 8 |
| BMI270 IMU | I2C SCL (shared) | 9 |
| ES8311 codec | I2C SDA (shared) | 8 |
| ES8311 codec | I2C SCL (shared) | 9 |
| ES8311 / I2S0 | BCLK (bit clock) | 41 |
| ES8311 / I2S0 | WS (word select / LRCK) | 43 |
| ES8311 / I2S0 | DOUT (data out, DAC) | 42 |
| ES8311 / I2S0 | DIN (data in, mic ADC) | 46 |
| SD card | SPI3 SCK | 40 |
| SD card | SPI3 MOSI | 14 |
| SD card | SPI3 MISO | 39 |
| SD card | SPI3 CS | 12 |
| WS2812 RGB LED | RMT channel 0 | 21 |
| IR transmitter | RMT channel 1 | 44 |
| G0 button | GPIO input | 0 |
| Battery sense | ADC channel | 10 |

---

## Communication Protocols

Before describing each peripheral it is useful to understand the five communication protocols in play.

### I2C

[I2C](https://en.wikipedia.org/wiki/I%C2%B2C) (Inter-Integrated Circuit, pronounced "I-squared-C") is a two-wire synchronous serial bus: one clock line (SCL) and one bidirectional data line (SDA), both pulled up to VCC through resistors. A master drives the clock and initiates every transaction by asserting a START condition (SDA falls while SCL is high), sends a 7-bit device address plus a read/write bit, and then exchanges data bytes, each acknowledged by the receiver pulling SDA low during the ninth clock cycle. Multiple devices share the same bus, each with a unique 7-bit address. Transactions end with a STOP condition (SDA rises while SCL is high). Maximum standard speed is 100 kHz; Fast Mode reaches 400 kHz. The firmware uses the shared I2C bus on SDA8/SCL9 for three separate devices: the TCA8418 keyboard controller, the BMI270 IMU, and the ES8311 codec — each identified by its own address.

Reference: [I2C-bus specification and user manual, NXP UM10204](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)

### SPI

[SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface) (Serial Peripheral Interface) is a four-wire full-duplex synchronous bus: clock (SCK), master-out/slave-in (MOSI), master-in/slave-out (MISO), and per-device chip-select (CS, active-low). The master drives SCK and asserts CS to select one device at a time; data is shifted on one edge of SCK and sampled on the other (polarity and phase are configurable as CPOL/CPHA). Unlike I2C there is no addressing on the bus itself — the master selects a device by toggling its dedicated CS line. SPI is much faster than I2C and is used here for both the high-pixel-rate display (SPI2, write-only) and the SD card (SPI3, full duplex).

Reference: [SPI Block Guide, Freescale/NXP S12SPIV3/D](https://www.nxp.com/docs/en/reference-manual/S12SPIV3.pdf)

### I2S

[I2S](https://en.wikipedia.org/wiki/I%C2%B2S) (Inter-IC Sound) is a three-wire synchronous serial bus designed for digital audio: a bit clock (BCLK or SCK), a word-select line (WS, also called LRCK) that toggles at the sample rate to select left vs. right channel, and one or more data lines. Audio samples are shifted out MSB-first, one word per half of the WS cycle. In standard (Philips) I2S the data word is left-justified relative to WS with a one-BCLK delay. The ESP32-S3 has one I2S peripheral (I2S0) used here in TX mode to feed the ES8311 DAC. The DAC takes 16-bit stereo samples at 16 kHz; the ESP32-S3 acts as master, generating both BCLK and WS.

Reference: [I2S Bus Specification, Philips Semiconductors, 1986 / rev. 1996](https://www.sparkfun.com/datasheets/BreakoutBoards/I2SBUS.pdf)

### RMT

The ESP32's **RMT** (Remote Control) peripheral is a programmable pulse-sequence generator and receiver. It stores a sequence of `PulseCode` entries — each encoding a (level, duration, level, duration) pair in units of the RMT channel's divided clock — and plays them out on a GPIO pin with precise timing, independent of the CPU. An optional hardware carrier superimposes a high-frequency square wave on the active pulses, which is how IR remote signals are generated (the carrier frequency is ~38 kHz; the data envelope modulates it). The ESP32-S3 has multiple RMT channels, each independently configurable. Echoputer uses channel 0 for the WS2812 LED and channel 1 for the IR LED.

Reference: [ESP32-S3 Technical Reference Manual, Chapter: RMT Controller, Espressif Systems](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf)

### ADC

The ESP32-S3's [SAR ADC](https://en.wikipedia.org/wiki/Successive_approximation_ADC) (Successive Approximation Register Analog-to-Digital Converter) samples an analog voltage on a GPIO pin and returns a 12-bit digital value (0–4095) proportional to the input voltage between 0 and a configurable reference (nominally 3.3 V). The firmware reads GPIO10 to measure battery voltage through a resistive divider.

---

## ST7789V2 Display — SPI2, 240×135

The display is a **Sitronix ST7789V2** TFT LCD controller driving a 240×135 pixel panel. It communicates over SPI with an additional Data/Command (DC) pin: when DC is low the SPI byte is a command opcode; when DC is high it is pixel or register data. The panel uses [RGB565](https://en.wikipedia.org/wiki/List_of_monochrome_and_RGB_color_formats#16-bit_RGB_(also_known_as_RGB565)) colour: 16 bits per pixel (5 red, 6 green, 5 blue), meaning 240×135 = 32,400 pixels × 2 bytes = 64,800 bytes per frame.

Wiring: SPI2, SCK=36, MOSI=35, CS=37, DC=34, RST=33, backlight=38.

### Framebuffer and double-buffered blit

`src/hal/fb.rs` defines `FrameBuf` — a 240×135 array of `Rgb565` pixels in static RAM:

```rust
pub const W: usize = 240;
pub const H: usize = 135;

pub struct FrameBuf {
    buf: &'static mut [Rgb565],
}
```

Every application draws into this off-screen buffer using the [embedded-graphics](https://docs.rs/embedded-graphics) `DrawTarget` trait (implemented as a bounds-checked row-major write into `buf`), then `main.rs` blits the entire 64,800-byte buffer to the panel with a single `set_pixels` call. This eliminates the classic "clear-then-draw" black flash that would appear on each frame transition: from the panel's perspective the image changes from one fully composed frame to the next in one atomic transfer. The `raw_mut()` accessor (behind `#[cfg(feature = "emu")]`) allows the Game Boy emulator's video scaler to write whole scanlines directly without going through `draw_iter`.

Reference: [ST7789V2 Datasheet, Sitronix Technology](https://www.waveshare.com/w/upload/a/ae/ST7789_Datasheet.pdf)

---

## TCA8418 Keyboard Matrix Controller — I2C @ 0x34

The keyboard is a physical QWERTY matrix of 56 keys arranged in 4 rows × 14 columns (the logical layout). The **TI TCA8418** is a dedicated I2C keypad-scanner IC that handles the matrix scan in hardware, debounces key events, stores up to 10 events in a FIFO, and can assert an interrupt line (GPIO11, not used — Echoputer polls the FIFO instead). Its 7-bit I2C address is fixed at `0x34` (CE tied low).

`src/hal/tca8418.rs` configures the TCA8418 as a 7×8 key matrix (7 rows, 8 columns at the hardware level — remapped to 4×14 by the decode step):

```rust
pub const ADDR: u8 = 0x34;
```

The init sequence:
1. All 24 GPIO pins set to input mode (registers `0x23`–`0x25` = 0x00).
2. All pins configured to generate key-events (registers `0x20`–`0x22` = 0xFF).
3. All pins set to falling-edge interrupt (registers `0x26`–`0x28` = 0x00).
4. Interrupt enabled on all pins (registers `0x1A`–`0x1C` = 0xFF).
5. Matrix configured as 7 rows, 8 columns (`0x1D` = 0x7F, `0x1E` = 0xFF).
6. Key-event (KE_IEN) and GPI (GPI_IEN) interrupts enabled in CFG register.

### FIFO event decode

Each byte read from KEY_EVENT_A (`0x04`) encodes one key event:

```
bit 7  : 1 = key press, 0 = key release
bits 6–0: key number N (1-based)
```

From the 7-bit key number, hardware row and column are extracted as `hw_row = (N-1) / 10`, `hw_col = (N-1) % 10`. The TCA8418 numbers its keys in row-major order across a 10-column virtual grid.

The physical wiring on the ADV re-routes the 7×8 hardware matrix to the 4×14 logical layout used by the keyboard silkscreen. The remap formula (from M5's `keyboard.cpp`) is:

```rust
let row = hw_col % 4;
let col = hw_row * 2 + if hw_col > 3 { 1 } else { 0 };
```

The firmware polls the FIFO in the main loop on every tick, draining events one at a time via `next_event`. Hold-to-repeat is implemented above this layer in `main.rs` by tracking how long a key has been held and re-firing it at a fixed rate, without any hardware auto-repeat from the TCA8418.

Reference: [TCA8418 Keypad Scan IC Datasheet, Texas Instruments SCPS186](https://www.ti.com/lit/ds/symlink/tca8418.pdf)

---

## Keyboard Character Map — `src/hal/keymap.rs`

The logical 4×14 `KeyEvent` coordinates from the TCA8418 are mapped to ASCII characters by `src/hal/keymap.rs`. Two 4×14 byte tables define the character for each physical key:

```
row 0:  ` 1 2 3 4 5 6 7 8 9 0 - =  <bksp>
row 1: <tab> q w e r t y u i o p [ ] \
row 2: <fn> <shift> a s d f g h j k l ; ' <enter>
row 3: <ctrl><opt><alt> z x c v b n m , . / <space>
```

`ch_shift(row, col, shift) -> Option<u8>` returns the ASCII byte for the key, selecting from `LOWER` or `SHIFTED` tables based on the shift flag (toggled by the "Aa" / left-shift key at `K_SHIFT = (2, 1)`). Modifier and navigation keys return `None`. A parallel `USAGE` table provides [USB HID](https://usb.org/sites/default/files/hut1_4.pdf) keyboard Usage IDs for the Remote app (USB HID keyboard/mouse emulation).

Named key constants:
- `K_BKSP = (0, 13)` — backspace (top-right of row 0)
- `K_SHIFT = (2, 1)` — left shift / Aa toggle
- `K_TAB = (1, 0)` — tab (used by Remote app to switch modes)
- `K_MINUS = (0, 11)`, `K_EQUALS = (0, 12)` — used by Remote app for DPI adjustment

---

## BMI270 IMU — I2C @ 0x68, 6-Axis Accel + Gyro

The **Bosch BMI270** is a 6-axis inertial measurement unit (IMU) combining a 3-axis accelerometer and a 3-axis gyroscope in a single package. It communicates over the shared I2C bus at primary address `0x68` (or `0x69` if the SDO pin is strapped high — the firmware probes both). There is **no magnetometer** on the Cardputer ADV; a true compass bearing is not possible, and the apps (Level and Wardrive radar) use only the accelerometer or gyroscope.

### Config blob requirement

The BMI270 is unusual: it ships from the factory with no firmware and cannot measure anything until an 8 KB config blob is loaded over I2C at runtime. The blob (`src/hal/bmi270_config.rs`, stored in flash) must be streamed to the chip's INIT_DATA register (`0x5E`) in 256-byte chunks before the sensor enters normal mode. The full init sequence in `src/hal/bmi270.rs`:

1. Write `PWR_CONF` (`0x7C`) = 0x00 — disable advanced power save.
2. Wait 450 µs.
3. Write `INIT_CTRL` (`0x59`) = 0x00 — prepare for config load.
4. For each 256-byte chunk of the 8,192-byte blob:
   - Write the load address (in 16-bit words) to `INIT_ADDR_0` (`0x5B`) and `INIT_ADDR_1` (`0x5C`).
   - Write register address `0x5E` followed by 256 data bytes as a single I2C transaction.
5. Write `INIT_CTRL` (`0x59`) = 0x01 — signal config load complete.
6. Wait 20 ms, then poll `INTERNAL_STATUS` (`0x21`) until the low nibble reads `0x01` (init_ok), retrying up to 50 times with 1 ms delays.

After a successful config load, the firmware configures the sensor:

```rust
wr(i2c, addr, 0x7D, 0x0E); // PWR_CTRL: accel + gyro + temp on
wr(i2c, addr, 0x40, 0xA8); // ACC_CONF: 100 Hz ODR, normal filter
wr(i2c, addr, 0x41, 0x01); // ACC_RANGE: ±4 g
wr(i2c, addr, 0x42, 0xA8); // GYR_CONF: 100 Hz ODR, normal filter
wr(i2c, addr, 0x43, 0x00); // GYR_RANGE: ±2000 dps
```

### Reading sensor data

Accelerometer data is at registers `0x0C`–`0x11` (6 bytes, 3 signed 16-bit little-endian words). With a ±4 g range the scale factor is `4.0 / 32768.0` g per LSB:

```rust
const S: f32 = 4.0 / 32768.0;
let x = i16::from_le_bytes([b[0], b[1]]) as f32 * S;
```

Gyroscope data is at `0x12`–`0x17` (6 bytes). With ±2000 dps range: `2000.0 / 32768.0` dps per LSB.

A global `READY: AtomicBool` allows apps to check `bmi270::ready()` before attempting I2C reads, so they display "no IMU" gracefully on boards where the IMU does not initialise.

Reference: [BMI270 Datasheet, Bosch Sensortec BST-BMI270-DS000](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmi270-ds000.pdf)

---

## ES8311 Audio Codec + NS4150B Amplifier — I2C + I2S0

### ES8311 codec

The **Everest Semi ES8311** is a low-power mono audio codec: it receives digital audio samples over I2S from the ESP32-S3, converts them to an analog signal (DAC), and drives an output pin. A companion chip, the **NS4150B**, is a Class-D mono amplifier that takes the analog output and drives the onboard speaker directly. The ES8311 is configured over I2C (7-bit address `0x18`, CE tied low) with a sequence of 8 register writes that Echoputer lifts verbatim from M5's `_speaker_enabled_cb_cardputer_adv` function in M5Unified.

### The DAC clock gotcha

The most important register in the init sequence is `0x01` (CLK_MANAGER):

```rust
const INIT: [(u8, u8); 8] = [
    (0x00, 0x80), // RESET / CSM power-on
    (0x01, 0xB5), // CLK_MANAGER: MCLK sourced from BCLK pin, clocks enabled
    (0x02, 0x18), // CLK_MANAGER: MULT_PRE = 3
    (0x0D, 0x01), // SYSTEM: power up analog circuitry
    (0x12, 0x00), // SYSTEM: power up DAC
    (0x13, 0x10), // SYSTEM: enable output drive
    (0x32, 0xBF), // DAC digital volume (~0 dB)
    (0x37, 0x08), // bypass DAC equalizer
];
```

Register `0x01` = `0xB5` sets the ES8311 to derive its master clock (MCLK) from the **BCLK pin** of the I2S interface rather than from a separate dedicated MCLK pin. This is essential: if the codec tries to use an external MCLK that is not driven, it produces no output. The consequence for the I2S peripheral configuration is that it must **not** be told to drive a separate MCLK output — only BCLK and WS are generated. An earlier version of the firmware used `0x01` = `0xBA`, which did not correctly configure MCLK sourcing, resulting in silent output; the correct value `0xBF` (with additional clock-enable bits, later settled to `0xB5`) was found by cross-checking the M5Unified source and confirmed on hardware.

### I2S wiring and operation

I2S0 runs in master TX mode:
- BCLK (bit clock): GPIO 41
- WS (word select / LRCK): GPIO 43
- DOUT (data to codec DAC): GPIO 42

The firmware runs at **16 kHz sample rate, 16-bit stereo** (the ES8311 is mono but the I2S frame is stereo; the codec ignores the right channel). All audio sources — the wavetable synth, the WAV/MP3 player, and the Game Boy emulator APU — are normalised to 16 kHz before being pushed into the I2S DMA buffers. The codec operates in I2S slave mode (SDP registers left at reset default = standard 16-bit I2S framing).

### Mic ADC — wired but unused

The ES8311 also includes an ADC path (microphone input). Pin DIN (GPIO46) carries the I2S RX data from the codec's ADC output and is physically wired on the ADV. However, I2S RX capture on esp-hal returned 0 bytes in all firmware experiments — the `available()` count on the I2S RX buffer never incremented regardless of I2S master/slave configuration or codec ADC mode. The microphone was removed from the firmware in 2026-06-25 and is listed as a future bringup task.

Reference: [ES8311 Datasheet, Everest Semiconductor](https://www.everest-semi.com/pdf/ES8311%20PB.pdf); [NS4150B Datasheet, NaiSemi](http://www.naisemi.com/uploadfile/2018/0608/20180608033028823.pdf)

---

## SD Card — SPI3, FAT32

The SD card slot is connected to SPI3 (a separate SPI bus from the display's SPI2):
- SCK: GPIO 40
- MOSI: GPIO 14
- MISO: GPIO 39
- CS: GPIO 12

The [SD card Physical Layer Simplified Specification](https://www.sdcard.org/downloads/pls/) requires that the host begin communication in SPI mode at **≤ 400 kHz** for the card-identification and initialisation phase (CMD0, CMD8, ACMD41, CMD58). Once initialisation completes and the card signals READY, the bus is re-clocked to **20 MHz** for data transfers. This two-speed approach is not optional — some cards fail or enter an undefined state if clocked at full speed before they have responded to CMD0. The firmware follows this exactly: init at 400 kHz, then switch to 20 MHz.

The card is formatted as FAT32. Echoputer uses the [embedded-sdmmc](https://docs.rs/embedded-sdmmc) crate for FAT32 access. Long file names (VFAT LFN entries) are shown in the UI but the underlying open/read calls use the short 8.3 name; a sidecar index in the Web UI preserves LFN names across browser sessions.

The firmware stores user data under `/ECHO/`:

| Path | Contents |
|---|---|
| `/ECHO/DATA/CONFIG.BIN` | Settings binary |
| `/ECHO/MUSIC/` | WAV and MP3 files for the Player |
| `/ECHO/ROMS/` | Game Boy `.gb` / `.gbc` ROM files |
| `/ECHO/NOTES/` | Six note slots (`NOTE1.TXT`–`NOTE6.TXT`) |
| `/ECHO/CHIP8.CH8` | CHIP-8 ROM |
| `/WIFIPASS.TXT` | WPA wordlist for on-device cracking |
| `/WARDRIVE.CSV` | Wardriving log |
| `/SNAP.JPG` | Camera Finder proof-of-access snapshot |
| `/HS22000.TXT` | Captured WPA handshake in hashcat `.22000` format |
| `/OFFLOAD.CFG` | Compute offload server config |

Reference: [SD Specifications Part 1: Physical Layer Simplified Specification v9.00, SD Association](https://www.sdcard.org/downloads/pls/)

---

## WS2812 RGB LED — RMT Channel 0, GPIO 21

The **WS2812** (and its variants WS2812B, SK6812) is a single-wire RGB LED with an integrated controller. The signal protocol is a self-clocked, one-wire NRZ bitstream: each bit is encoded as a high pulse followed by a low pulse, where the ratio of high to low duration distinguishes a `0` from a `1`. The chip expects 24 bits of colour data in GRB order (green first, then red, then blue), each 8 bits MSB-first. After the 24 data bits, a reset pulse (line held low for ≥ 50 µs) latches the colour.

Because the timing is in the hundreds-of-nanoseconds range and must be precise, the firmware uses the ESP32's RMT peripheral to generate the waveform in hardware rather than bit-banging from the CPU. No off-the-shelf `smart-led` crate was compatible with esp-hal 1.1.1 at the time, so `src/hal/ws2812.rs` encodes the bitstream by hand:

```rust
// RMT base clock 80 MHz, clk_divider = 1 -> 1 tick = 12.5 ns.
const T0H: u16 = 28; // ~0.35 us  (logical 0 high time)
const T0L: u16 = 64; // ~0.80 us  (logical 0 low time)
const T1H: u16 = 56; // ~0.70 us  (logical 1 high time)
const T1L: u16 = 48; // ~0.60 us  (logical 1 low time)
const RESET: u16 = 6000; // >50 us latch
```

The `encode(r, g, b)` function produces 26 `PulseCode` entries: 24 data pulses (one per colour bit, in GRB order, MSB-first) + 1 reset pulse + 1 end-marker.

The LED's colour is computed by `accent_wave(accent, level, phase, user)`: the current app's accent colour (from the per-app hue wheel in `src/palette.rs`) is taken as the hue, a sinusoidal `phase` drives a slow breathing animation, and the current audio output `level` (0–1) boosts brightness so the LED pulses with music. A user brightness setting scales the whole thing, with `MAX_BRIGHT = 0.5` capping brightness so the LED is not blinding.

Reference: [WS2812B Datasheet, Worldsemi](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf)

---

## IR Transmitter — GPIO 44, RMT Channel 1

The onboard IR LED on **GPIO 44** transmits infrared remote-control signals using the RMT peripheral with a hardware carrier. The firmware supports four IR protocols: NEC (used by Samsung, LG, and most generic remotes), Philips RC5 (used by Philips, Arçelik, Grundig, and many European TVs), Philips RC6 mode 0 (newer Philips and smart TV remotes), and Sony SIRC 12-bit. All protocols are implemented from scratch in `src/hal/ir.rs`.

### RMT channel configuration

RMT channel 1 is configured with:
- `clk_divider = 80`: divides the 80 MHz RMT source clock to give **1 µs per duration tick**, making all protocol timings easy to express as integers.
- Hardware carrier: `CARRIER_HIGH = 1053`, `CARRIER_LOW = 1052` ticks of the **undivided** 80 MHz clock. This gives a carrier frequency of `80,000,000 / (1053 + 1052) ≈ 38,019 Hz` — nominally 38 kHz, which is the standard carrier for NEC and RC5 receivers. (Note the distinction: duration ticks use the divided 1 MHz clock; carrier ticks use the raw 80 MHz clock. Getting this wrong produces a carrier hundreds of times off-frequency.)
- `idle_output_level = Low`: the IR LED anode is driven directly by the GPIO; the carrier modulates the high/mark periods.

```rust
pub const CLK_DIV: u8 = 80;
const CARRIER_HIGH: u16 = 1053;
const CARRIER_LOW: u16 = 1052;
```

### The RTC pad-hold gotcha

GPIO 44 is the ESP32-S3's ROM UART0 RX pin (`U0RXD`). The ESP32-S3's RTC subsystem has a **digital pad-hold** mechanism: pads can be latched in a fixed state by the RTC controller to preserve peripheral output levels across sleep or boot ROM phases. The boot ROM may leave the hold set on this pin. If the hold is not explicitly cleared, the pad is **frozen** — no GPIO, LEDC, or RMT output ever reaches the physical pin, even though all peripheral configuration registers appear correct and `transmit()` returns success.

esp-hal does not clear digital pad-holds automatically. Echoputer therefore clears it explicitly in `main.rs` before constructing the RMT channel:

```rust
// RTC_CNTL dig_pad_hold = 0 + force-unhold GPIO44 before RMT is built
```

Without this step the IR LED produces zero output regardless of any other configuration change. This was the root cause of the entire IR bring-up failure, found by process of elimination after verifying every other configuration parameter was correct.

### Protocols implemented

**NEC**: Pulse-distance encoding. A 9 ms mark (leader) + 4.5 ms space (leader gap), then 32 data bits MSB-first: each bit is a 560 µs mark followed by a 560 µs space (logical 0) or 1690 µs space (logical 1), then a 560 µs stop mark. Total frame ≈ 67.5 ms. Used by `POWER_CODES` entries for Samsung (`0xE0E040BF`), LG (`0x20DF10EF`), and generic NEC TVs (`0x807F02FD`).

Reference: [NEC Infrared Transmission Protocol, SB-Projects](https://www.sbprojects.net/knowledge/ir/nec.php)

**RC5**: Biphase (Manchester) encoding defined by Philips. 14 bits at 889 µs per half-bit: S1=1, S2=1, toggle bit, 5-bit address, 6-bit command. Logical 1 = space then mark; logical 0 = mark then space. The toggle bit flips on each new key press so the TV can distinguish a held key (same toggle) from repeated presses (alternating toggle). The firmware maintains `IrTx.toggle: bool` and flips it on each `tap()` or `blast_power()` call.

Reference: [Philips RC-5 Protocol, SB-Projects](https://www.sbprojects.net/knowledge/ir/rc5.php)

**RC6 mode 0**: Also by Philips. Leader burst (2666 µs mark, 889 µs space), then 21 bits at 222 µs half-bit: start bit=1, three mode bits=0 (mode 0), a double-width (444 µs half-bit) toggle bit, 8-bit address, 8-bit command. Logical 1 = mark then space; 0 = space then mark (opposite of RC5). Folded with `fold_manchester()` into (mark, space) pairs for RMT.

Reference: [Philips RC-6 Protocol, SB-Projects](https://www.sbprojects.net/knowledge/ir/rc6.php)

**Sony SIRC 12-bit**: Pulse-width encoding. Start burst (2400 µs mark, 600 µs space), then 7 command bits LSB-first + 5 address bits LSB-first: each bit is a 1200 µs mark (logical 1) or 600 µs mark (logical 0), followed by a 600 µs space. Used for Sony TVs (`SIRC: addr 1, cmd 0x15`).

Reference: [Sony SIRC Protocol, SB-Projects](https://www.sbprojects.net/knowledge/ir/sirc.php)

### Multi-protocol power blast

`IrTx::blast_power()` fires all seven entries in `POWER_CODES` in sequence, each repeated 3 times with a 40 ms inter-frame gap:

```rust
pub const POWER_CODES: [(Protocol, u32); 7] = [
    (Protocol::Rc5,  0x0C),           // Philips/Arcelik/Grundig (RC5 sys0 power)
    (Protocol::Rc5,  0x20),           // Beko-chassis (RC5 sys0 alt)
    (Protocol::Rc6,  0x0C),           // Philips newer / smart TVs
    (Protocol::Nec,  0xE0E0_40BF),    // Samsung
    (Protocol::Nec,  0x20DF_10EF),    // LG
    (Protocol::Nec,  0x807F_02FD),    // generic NEC
    (Protocol::Sony, 0x0115),         // Sony SIRC
];
```

One button press takes approximately 1.5 seconds and toggles power on nearly any TV within optical range. The IR app also exposes a custom row for entering an arbitrary 32-bit NEC code.

See also: [[Misc Apps]]

---

## G0 Button — GPIO 0

The G0 button is a simple tactile pushbutton connected to **GPIO 0** with no external pull-up or pull-down (the internal pull-up is enabled in software). GPIO 0 doubles as the ESP32-S3's boot-mode strap pin: held low during reset forces download mode; released during normal operation it is available as a GPIO input. Echoputer reads it as an active-low button. Its function varies by app:

- Default / most apps: sleep toggle (press to blank the screen; any key wakes it)
- Synthwave: cycle the musical scale
- Game Boy emulator / Player: volume control
- Remote (HID): toggle USB/Bluetooth connection mode

---

## Battery ADC — GPIO 10, 2:1 Resistive Divider

The Cardputer ADV's battery voltage is measured through a **2:1 resistive voltage divider** connected to **GPIO 10**. A fully charged single-cell LiPo is ~4.2 V; at the divider output that becomes ~2.1 V, well within the ESP32-S3 ADC's 3.3 V reference. The 12-bit ADC reading is scaled back to millivolts accounting for the ×2 factor.

`src/hal/battery.rs` converts millivolts to a 0–100% level using the same linear mapping used by bmorcelli's Launcher and M5Unified, so the reading displayed in Echoputer matches what the stock launcher shows:

```rust
/// Linear 3300 mV..4100 mV -> 0..=100%
pub fn mv_to_percent(mv: u16) -> u8 {
    let mv = mv.clamp(3300, 4100);
    (((mv - 3300) as u32 * 100) / 800) as u8
}
```

Battery state is exposed via atomic globals (`LEVEL: AtomicU8`, `PRESENT: AtomicBool`) updated in the main loop and read by the top-bar indicator and the full-screen Charge app. `Ordering::Relaxed` is sufficient since the battery changes slowly and a one-tick stale read has no consequence.

The ADV only charges while powered on (no dedicated charging-while-off path). The Charge screen exists specifically for leaving the device plugged in on the desktop.

---

## Summary Table

| Peripheral | IC | Bus | Address / Channel | Key GPIO(s) | Driver |
|---|---|---|---|---|---|
| Display | ST7789V2 | SPI2 | CS=37 | SCK=36, MOSI=35, DC=34, RST=33, BL=38 | `src/hal/fb.rs` + mipidsi |
| Keyboard | TCA8418 | I2C (SDA8/SCL9) | 0x34 | INT=11 (unused) | `src/hal/tca8418.rs` |
| IMU | BMI270 | I2C (SDA8/SCL9) | 0x68 (or 0x69) | — | `src/hal/bmi270.rs` |
| Codec | ES8311 | I2C (SDA8/SCL9) + I2S0 | 0x18 | BCLK=41, WS=43, DOUT=42, DIN=46 | `src/hal/es8311.rs` |
| Amplifier | NS4150B | Analog (driven by ES8311) | — | — | — |
| SD card | — | SPI3 | CS=12 | SCK=40, MOSI=14, MISO=39 | embedded-sdmmc |
| RGB LED | WS2812 | RMT ch0 | — | GPIO 21 | `src/hal/ws2812.rs` |
| IR LED | — | RMT ch1 | — | GPIO 44 | `src/hal/ir.rs` |
| G0 button | — | GPIO input | — | GPIO 0 | `main.rs` |
| Battery sense | — | ADC | — | GPIO 10 | `src/hal/battery.rs` |

---

## References

- [I2C-bus specification and user manual, NXP UM10204](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [SPI Block Guide, NXP S12SPIV3/D](https://www.nxp.com/docs/en/reference-manual/S12SPIV3.pdf)
- [I2S Bus Specification, Philips Semiconductors (1986/1996)](https://www.sparkfun.com/datasheets/BreakoutBoards/I2SBUS.pdf)
- [ESP32-S3 Technical Reference Manual, Espressif Systems](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf)
- [ESP32-S3 Datasheet, Espressif Systems](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)
- [ST7789V2 Datasheet, Sitronix Technology](https://www.waveshare.com/w/upload/a/ae/ST7789_Datasheet.pdf)
- [TCA8418 Keypad Scan IC Datasheet, Texas Instruments SCPS186](https://www.ti.com/lit/ds/symlink/tca8418.pdf)
- [BMI270 Datasheet, Bosch Sensortec BST-BMI270-DS000](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmi270-ds000.pdf)
- [ES8311 Datasheet, Everest Semiconductor](https://www.everest-semi.com/pdf/ES8311%20PB.pdf)
- [NS4150B Class-D Amplifier Datasheet, NaiSemi](http://www.naisemi.com/uploadfile/2018/0608/20180608033028823.pdf)
- [SD Specifications Part 1: Physical Layer Simplified Specification v9.00, SD Association](https://www.sdcard.org/downloads/pls/)
- [WS2812B Datasheet, Worldsemi](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf)
- [NEC Infrared Transmission Protocol — SB-Projects](https://www.sbprojects.net/knowledge/ir/nec.php)
- [Philips RC-5 Protocol — SB-Projects](https://www.sbprojects.net/knowledge/ir/rc5.php)
- [Philips RC-6 Protocol — SB-Projects](https://www.sbprojects.net/knowledge/ir/rc6.php)
- [Sony SIRC Protocol — SB-Projects](https://www.sbprojects.net/knowledge/ir/sirc.php)
- [USB HID Usage Tables 1.4, USB Implementers Forum](https://usb.org/sites/default/files/hut1_4.pdf)
- [Successive Approximation ADC — Wikipedia](https://en.wikipedia.org/wiki/Successive_approximation_ADC)
- [RGB565 colour format — Wikipedia](https://en.wikipedia.org/wiki/List_of_monochrome_and_RGB_color_formats#16-bit_RGB_(also_known_as_RGB565))
- [esp-hal 1.1.1, esp-rs project](https://github.com/esp-rs/esp-hal)
- [embedded-graphics crate](https://docs.rs/embedded-graphics)
- [embedded-sdmmc crate](https://docs.rs/embedded-sdmmc)
