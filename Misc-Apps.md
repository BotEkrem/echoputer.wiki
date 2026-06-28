# Misc Apps

`src/apps/misc/` · nine utilities in a scrollable sub-launcher

The Misc section of Echoputer groups nine small, self-contained applications under a single scrollable list that mirrors the structure of the Games launcher. Each app is a Rust struct with an `enter` / `on_key` / `tick` / `exit` interface. The apps span entertainment (Chip-8, Dice), productivity (Calc, Convert, QR), hardware interaction (IR, Keyboard/Mouse), and sensor readout (Level, Steps).

---

## Misc Sub-Launcher

`src/apps/misc/mod.rs` defines the `Misc` struct, which owns every child app as a field and dispatches all events to whichever is currently *active*. There is no dynamic dispatch or trait object — the dispatch is a plain `match` on an `Option<usize>` item index, with two `#[inline(never)]` annotations to prevent the large `on_key` / `tick` bodies from blowing past the Xtensa LX7 [l32r literal-pool limit](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf).

```rust
const ITEMS: [&str; 9] = [
    "Chip-8", "Calc", "Convert", "Dice", "QR",
    "IR", "Level", "Steps", "Keyboard/Mouse"
];
```

The list renders five visible rows at a time (`VISIBLE = 5`), scrolling as the cursor moves. Triangle arrows in the right margin indicate when items lie above or below the viewport. Navigation is ↑/↓ to move, Enter to launch, Backspace/G0 to return.

### Lifecycle

Launching an app sets `active = Some(index)` and calls the child's `enter()`. Every subsequent `on_key` and `tick` call is forwarded to that child. Pressing Backspace calls `exit_active()` (which calls the child's `exit()`) and returns to the list. The SD `VolumeManager` is threaded through `on_key` and `back` for apps that touch the card (only Chip-8 today).

IMU apps (Level, Steps) receive the shared I²C bus via `tick(i2c, d)`. All other apps' `tick` signatures accept a `&mut impl I2c` parameter that is simply ignored.

---

## Chip-8

`src/apps/misc/chip8.rs`

Loads `/ECHO/CHIP8.CH8` from SD; runs the 35-opcode CHIP-8 VM at ~700 instructions/sec; renders 64×32 pixels scaled 3× onto the display.

[CHIP-8](https://en.wikipedia.org/wiki/CHIP-8) is a virtual machine / interpreted language designed by Joseph Weisbecker in 1977 for the [RCA COSMAC VIP](https://en.wikipedia.org/wiki/COSMAC_VIP) microcomputer. It was later popularized by the HP 48 graphing calculator community and remains the canonical "hello, emulation" project. The most authoritative community specification is Cowgod's [Chip-8 Technical Reference v1.0](http://devernay.free.fr/hacks/chip8/C8TECH10.HTM).

### VM Architecture

The `Vm` struct captures the full machine state:

```rust
struct Vm {
    mem:   Box<[u8]>,  // 4096 bytes; program loaded at 0x200
    v:     [u8; 16],   // V0..VF general-purpose registers
    i:     u16,        // index register (12-bit effective)
    pc:    u16,        // program counter, starts at 0x200
    stack: [u16; 16],  // call stack (16 levels)
    sp:    u8,         // stack pointer
    dt:    u8,         // delay timer (60 Hz countdown)
    st:    u8,         // sound timer (60 Hz countdown)
    gfx:   [u64; 32],  // 64×32 frame buffer (bit 63 = x=0)
    shown: [u64; 32],  // previous frame for differential repaint
    keys:  u16,        // pressed-key bitmask, decays after 120 ms
    rng:   u32,        // LCG state for CXNN
}
```

The 4 KB `mem` buffer is heap-`Box`ed: it is allocated when a ROM is loaded and dropped when the app is exited, so the idle `Chip8` struct consumes only about 40 bytes on the stack. The standard hex font (16 glyphs × 5 bytes) is placed at address `0x000`; user programs always load at `0x200`.

The `step()` method decodes and executes one opcode. All 35 standard CHIP-8 instructions are implemented:

| Opcode pattern | Mnemonic | Effect |
|---|---|---|
| `00E0` | CLS | Clear display (`gfx = [0; 32]`) |
| `00EE` | RET | Return from subroutine (pop stack) |
| `1NNN` | JP addr | Jump to NNN |
| `2NNN` | CALL addr | Push PC, jump to NNN |
| `3XNN` | SE Vx,byte | Skip if Vx == NN |
| `6XNN` | LD Vx,byte | Vx = NN |
| `7XNN` | ADD Vx,byte | Vx += NN (wrapping) |
| `8XY0–8XYE` | ALU ops | OR, AND, XOR, ADD, SUB, SHR, SUBN, SHL; VF = carry/borrow/shift-out |
| `CXNN` | RND Vx,byte | Vx = LCG_rand() & NN |
| `DXYN` | DRW Vx,Vy,n | XOR N-byte sprite at (Vx%64, Vy%32); VF = collision |
| `EX9E/EXA1` | SKP/SKNP | Skip on key state |
| `FX07/FX15/FX18` | Timer r/w | Read/write delay and sound timers |
| `FX0A` | LD Vx,K | Stall PC until a key is pressed |
| `FX29` | LD F,Vx | I = sprite address for digit Vx |
| `FX33` | LD B,Vx | BCD of Vx into mem[I..I+2] |
| `FX55/FX65` | LD [I],Vx / Vx,[I] | Bulk register store/load to/from mem[I] |

All memory accesses are masked with `& 0x0FFF`, so a malformed ROM can never panic. A panic on this no_std target is a system reboot.

### Timing

The CPU target is approximately 700 instructions per second. The `tick()` function measures elapsed time with `esp_hal::time::Instant`, computes `steps = elapsed_ms × 7/10` (clamped 1–40), and calls `step()` that many times. The delay and sound timers are separately decremented at 60 Hz (every 16 ms). Because the Cardputer has no buzzer, the sound timer is tracked but not actuated.

Keys are press-only on the physical keyboard (there is no key-up event from the matrix scanner). The firmware simulates a held-key window: `vm.keys` is cleared if the last key was set more than 120 ms ago, which lets `FX0A` (wait-for-key) detect the edge cleanly.

### Rendering

The 64×32 display is stored as 32 `u64` values, one per row, where bit 63 represents x=0. The `DRW` handler XORs sprite bytes into these rows and sets `VF` on a pixel-erasure collision. Each `tick()` repaint only touches pixels that differ between `gfx` and `shown` (the previous frame), keeping SPI traffic minimal. Each CHIP-8 module is scaled to a 3×3 pixel square, centred horizontally below the top bar.

### Key Mapping

The CHIP-8 hex keypad is a 4×4 grid (0x0–0xF). The Cardputer keyboard maps the top-left 4×4 block of alphanumeric keys onto it:

```
Cardputer key →  CHIP-8 key
1 2 3 4          1 2 3 C
Q W E R          4 5 6 D
A S D F          7 8 9 E
Z X C V          A 0 B F
```

Arrow keys alias the directional keys used by movement-based games: ↑=0x2, ↓=0x8, ←=0x4, →=0x6, Enter=0x5 (centre).

### ROM Loading

Place a ROM file at `/ECHO/CHIP8.CH8` on the SD card (8.3 filename, FAT32). The loader opens the volume, navigates to the `ECHO` directory, reads up to `4096 − 0x200 = 3840` bytes into `mem[0x200..]`, and closes all handles. If the file is absent or the card is unmounted, the app shows an error message.

---

## Calc

`src/apps/misc/calc.rs`

Immediate-execution four-function calculator; f32 arithmetic; no heap; divide-by-zero safe.

The calculator uses an *immediate-execution* model — the same model as a basic hardware calculator — rather than infix/expression parsing. State is three fields: a committed running `value: f32`, a `pending: Option<Op>` operator, and an ASCII `entry` buffer of up to 15 characters.

### Execution Model

Typing digits and a decimal point appends to `entry`. Pressing an operator (`+` `-` `*` `/`) calls `commit()`, which evaluates `value = value OP parse(entry)` and latches the new operator. Pressing Enter or `=` calls `commit()` then clears the pending operator, showing the final result. The `fresh` flag ensures the next digit after a commit starts a fresh operand rather than extending the old one.

Divide-by-zero sets an `error` latch and renders *err* in the destructive colour. The latch is cleared by pressing `c`/`C` or typing a new digit.

### Float Arithmetic Without `std`

`no_std` Rust lacks the standard float parser (`str::parse::<f32>`), so a custom `parse_f32()` is implemented: iterates ASCII bytes, accumulates integer and fractional parts separately as `f32` accumulators, handles a leading `-` sign. The formatter rounds to six decimal places via `libm::roundf` to absorb floating-point noise (e.g. 0.1+0.2 = 0.3 rather than 0.30000001), then trims trailing zeros. Non-finite values (exponent field `== 0xFF` in the [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754) bit representation) render as *err*.

### Keys

| Key | Action |
|---|---|
| `0`–`9`, `.` | Append digit / decimal point to entry |
| `+`/`=`, `-`, `*`/`x`, `/` | Commit pending, latch operator |
| Enter | Evaluate (same as `=`) |
| Backspace | Delete last typed character |
| `c`/`C` | Clear all — reset to 0 |

---

## Convert

`src/apps/misc/convert.rs`

Four categories (Length, Mass, Temperature, Data); live result; no heap; no external crates.

The converter provides four categories cycled with ←/→. Within each category, three rows are highlighted in turn with ↑/↓: From unit, To unit, and Value. The converted result is recomputed and displayed live as digits are typed.

### Conversion Model

Non-temperature categories use a *factor-to-base* table: each unit carries a `factor: f32` relative to the category base. Conversion is `result = value × from_factor / to_factor`.

| Category | Base unit | Units available |
|---|---|---|
| Length | metre | m, km, cm, mm, in, ft, mi |
| Mass | gram | g, kg, lb, oz |
| Temperature | Celsius (pivot) | °C, °F, K |
| Data | byte | B, KB (1024), MB, GB |

Temperature is a special case because Fahrenheit and Kelvin require offset conversions, not pure scaling. All conversions pivot through Celsius:

```
To Celsius:   F → (v − 32) × 5/9     K → v − 273.15
From Celsius: C → F: × 9/5 + 32      C → K: + 273.15
```

### UI Interaction

When the cursor is on a unit row (From or To), ←/→ cycles the unit within the category rather than switching categories. When on the Value row, the full keyboard types digits and a single decimal point; Backspace deletes the last digit. The result is formatted with adaptive precision: large magnitudes (≥1000) get 2 decimal places, values ≥1 get 3, small values get 6 — all with trailing zeros stripped.

---

## Dice

`src/apps/misc/dice.rs`

Preset dice (d4–d100, coin flip) and a custom integer range; rejection-sampling LCG; no heap.

The Dice app has two modes, switched with ←/→: **Dice** mode for standard polyhedral die presets (d4, d6, d8, d10, d12, d20, d100, and a coin), and **Range** mode for a user-typed [min, max] integer range.

### Randomness

The RNG is a [linear congruential generator](https://en.wikipedia.org/wiki/Linear_congruential_generator) (LCG) with the Numerical Recipes constants (multiplier 1,664,525; addend 1,013,904,223; modulus 2³²). The same generator also appears in the CHIP-8 VM's `CXNN` opcode. It is seeded from `Instant::now().duration_since_epoch().as_micros()` at startup — boot time is not deterministic across power cycles, so successive sessions produce different sequences.

Every key press *and* every `tick()` call advances the LCG regardless of whether a roll is requested, so user typing patterns are mixed into the state. This is not a cryptographically secure source, but it is sufficient for tabletop dice.

Range rolls use *rejection sampling* to avoid modulo bias: values from the biased tail above `floor(2³² / span) × span` are discarded and the LCG is advanced again. This produces a truly uniform distribution over [min, max] for any span up to ~100,000.

### Keys (Dice Mode)

| Key | Action |
|---|---|
| ↑/↓ | Cycle die preset (d4 → d6 → … → coin) |
| Enter or `r` | Roll selected die |
| ←/→ | Switch to Range mode |

In Range mode, Tab toggles the active field (Min / Max); digits type into it; Backspace divides the field value by 10 (drops the last digit); Enter rolls. If min > max, an error is shown.

---

## QR

`src/apps/misc/qr.rs` · `src/apps/misc/qr_encode.rs`

Hand-rolled no_std QR encoder; byte mode; ECC level M; versions 1–10; full masking evaluation; no external crates.

The QR app lets users type up to 160 characters of text (a URL, a WiFi credential string, plain text) and renders a scannable QR code matrix directly on screen. The entire encoder is implemented from scratch in `qr_encode.rs` — no external crate — and runs fully offline without an SD card or radio.

### QR Code Structure

QR codes are defined by [ISO/IEC 18004:2015](https://www.iso.org/standard/62021.html). A QR symbol is a square matrix of dark and light *modules* (pixels). The side length is `version × 4 + 17` modules; version 1 is 21×21, version 10 is 57×57. The matrix consists of:

- **Finder patterns** — three 7×7 concentric-square targets in the top-left, top-right, and bottom-left corners, each surrounded by a one-module light separator. Scanners use these to locate and orient the symbol.
- **Timing patterns** — alternating dark/light stripes along row 6 and column 6 between the finders; scanners use these to measure module size.
- **Alignment patterns** — 5×5 targets that appear from version 2 onward at positions defined per version. They help scanners correct for image distortion.
- **Format information** — two copies of a 15-bit BCH(15,5) codeword encoding the error-correction level and mask pattern, written around the top-left finder.
- **Version information** — two copies of an 18-bit BCH(18,6) codeword adjacent to the top-right and bottom-left finders; present for version 7 and above.
- **Data and EC codewords** — the payload and Reed-Solomon error-correction bytes, placed in a two-column zigzag from the bottom-right, skipping all reserved function-pattern cells.

> **Quiet zone:** The spec mandates a four-module all-light border around the symbol. The firmware enforces this: `QUIET = 4` in `qr.rs`, so the white canvas drawn before the matrix is `(size + 8) × scale` pixels square.

### Encoder Implementation

`Qr::encode(data: &[u8])` runs the full ISO 18004 pipeline in eight stages:

**1. Version selection.** For each version v in 1..=10, test whether the byte-mode bitstream fits:
```
4 (mode indicator) + char_count_bits(v) + data.len() × 8 ≤ total_data_codewords(v) × 8
```
The character-count indicator is 8 bits for v1–9 and 16 bits for v10+. Returns `None` if no version fits (input over ~172 bytes for level M).

**2. Bitstream construction.** Mode indicator `0b0100` (byte), character count, then one byte per input character. Padded to the codeword boundary with up to 4 terminator zero bits, then byte-aligned, then filled with alternating pad bytes `0xEC 0x11`.

**3. Error correction.** The data codeword sequence is split into blocks per the standard's per-version tables. Each block is passed to `reed_solomon()`, which computes Reed-Solomon over [GF(256)](https://en.wikipedia.org/wiki/GF(2%5E8)) with primitive polynomial x⁸ + x⁴ + x³ + x² + 1 (0x11D) and generator root α=2. The generator polynomial is built as the product of `(x − αⁱ)` for i in 0..ec_count; polynomial long division yields the EC codewords.

**4. Interleaving.** Data codewords from all blocks are interleaved round-robin, then EC codewords are interleaved the same way — producing the final message sequence as specified by ISO 18004 §7.6.

**5. Matrix construction.** A `size×size` boolean `Matrix` is created. Function patterns (finders, separators, timing, alignment, dark module) are placed and their cells marked as *reserved*. Format- and version-info areas are also reserved. Data bits are then placed into unreserved cells in the two-column upward/downward zigzag, skipping column 6 (the timing column).

**6. Masking.** All eight mask patterns defined by the standard are evaluated. Each non-reserved module is XORed with the mask condition for that pattern. The four penalty rules are applied to each masked matrix:
- Rule 1: +3 per run of ≥5 same-colour modules in a row/column, +1 for each extra.
- Rule 2: +3 per 2×2 block of same-colour modules.
- Rule 3: +40 per occurrence of the finder-like 1:1:3:1:1 pattern with four light modules on either side.
- Rule 4: penalty based on dark-module proportion deviation from 50%.

The mask with the lowest total penalty is selected.

**7. Format/version info placement.** The winning mask index and error-correction level (M = `0b00`) are BCH-encoded and written to the two format-info areas. For v≥7, the version number is BCH-encoded and written to the version-info areas.

**8. Rendering.** `qr.rs` scales the matrix to fit the `AREA_H = 92` pixel height and the display width, centres it, draws a white canvas with the quiet zone, then fills each dark module as a solid square of `scale × scale` pixels in `Rgb565::BLACK`.

### Capacity

| Version | Matrix size | Max bytes (level M) |
|---|---|---|
| 1 | 21×21 | 16 |
| 3 | 29×29 | 44 |
| 5 | 37×37 | 86 |
| 7 | 45×45 | 124 |
| 10 | 57×57 | 172 |

The app input cap is 160 bytes — comfortably inside the version-10 capacity of 172 bytes at ECC level M.

### Keys

Type any text; the input prompt scrolls to show the last 28 characters. The `Aa` hardware key toggles a shift layer, enabling uppercase letters and symbols such as `:` and `/` needed in URLs. Backspace deletes the last character. Enter encodes and renders.

---

## IR

`src/apps/misc/ir.rs` · `src/hal/ir.rs`

TX-only IR remote; GPIO44; RMT channel 1; 38 kHz carrier; NEC, Philips RC5, RC6, Sony SIRC; one-button power blast.

The IR app fires infrared remote-control codes at consumer electronics. The hardware is the Cardputer ADV's onboard IR LED driven by the ESP32-S3's *Remote Control Transceiver* (RMT) peripheral. The firmware implements four protocols — NEC, Philips RC5, Philips RC6 (mode 0), and Sony SIRC (12-bit) — and ships a "blast all power" button that fires every major brand's power-toggle code in approximately 1.5 seconds.

### Hardware: RMT and GPIO44

The ESP32-S3's RMT peripheral is a hardware block designed specifically for IR-like pulse-width modulation. It drives a configured GPIO pin with a precise sequence of mark/space durations and can optionally superimpose a carrier frequency on each mark, making it ideal for IR protocols that require a modulated carrier. See [ESP32-S3 Technical Reference Manual §33](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf).

The firmware configures RMT channel 1 as follows:

```rust
// CLK_DIV = 80 → 80 MHz / 80 = 1 MHz → 1 μs per duration tick
TxChannelConfig::default()
    .with_clk_divider(80)
    .with_carrier_modulation(true)
    .with_carrier_high(1053)   // undivided clock ticks → 80 MHz/2105 ≈ 38 kHz
    .with_carrier_low(1052)
    .with_carrier_level(Level::High)   // carrier rides the mark
    .with_idle_output(true)
    .with_idle_output_level(Level::Low)
```

The carrier period is counted in the *undivided* 80 MHz RMT group clock, not the divided channel clock. So `80 MHz / (1053 + 1052) = 38.007 kHz` — within the tolerance of all IR receivers.

> **GPIO44 pad-hold bug:** GPIO44 is the ESP32-S3 ROM UART0-RX (U0RXD) console pin. Its RTC digital pad-hold register can be left latched from the bootloader, which freezes the pad and prevents any peripheral (RMT, GPIO, LEDC) from driving it — while all config registers read back correctly and the RMT even reports transmit success. `esp-hal` does not clear digital pad-holds. The fix is in `main()`: before configuring the IR channel, clear `RTC_CNTL dig_pad_hold` and force-unhold the pin. Without this, the IR LED is permanently silent.

Each IR code is transmitted three times (`REPEATS = 3`) with a 40 ms gap between repetitions. This matches real remote-control behaviour where a TV's IR receiver typically requires 2–3 frames to register a button press. The toggle bit (RC5/RC6) is flipped once per *logical tap* (not per repetition), so the receiver sees a fresh press rather than a held key.

### NEC Protocol

The NEC protocol, developed by Nippon Electric Company and widely adopted by Samsung, LG, and generic TV manufacturers, encodes 32-bit commands as *pulse-distance modulation*: the mark duration is constant; the space duration encodes the bit value. See the [SB-Projects NEC reference](https://www.sbprojects.net/knowledge/ir/nec.php).

```
NEC frame (34 mark/space pairs):

  ┌──────────────────────┐ ┌───────┐ ┌─┐ ┌─────┐ ┌─┐ ┌─┐  ...  ┌─┐
  │      LEADER MARK     │ │ space │ │m│ │space│ │m│ │s│        │m│
  └──────────────────────┘ └───────┘ └─┘ └─────┘ └─┘ └─┘       └─┘
        9000 μs           4500 μs   ←── bit 31 (0=560/560, 1=560/1690) ... bit 0 ──→  stop
```

| Symbol | Duration |
|---|---|
| Leader mark | 9000 μs |
| Leader space | 4500 μs |
| Bit mark | 560 μs |
| Zero space | 560 μs |
| One space | 1690 μs |
| Stop mark | 560 μs, space=0 |

The 32-bit code is sent MSB-first. The conventional NEC frame structure is `[address] [~address] [command] [~command]` (each 8 bits), providing built-in error detection. Custom codes entered on the app's Custom row are sent as raw 32-bit NEC values.

### Philips RC5

RC5 was developed by Philips in the early 1980s as an open IR standard for consumer electronics. It is widely used in European TVs including Philips, Grundig, Arçelik, and Beko. RC5 uses *biphase (Manchester) modulation*: each bit is represented by a mid-bit transition — 1 = space→mark, 0 = mark→space. See the [RC-5 Wikipedia article](https://en.wikipedia.org/wiki/RC-5) and [SB-Projects RC5 reference](https://www.sbprojects.net/knowledge/ir/rc5.php).

The 14-bit RC5 frame is: start bit S1=1, start bit S2=1, toggle bit T, 5-bit address, 6-bit command, transmitted MSB-first. Each half-bit is 889 μs; a full bit period is 1778 μs.

```
RC5 frame (biphase, 14 bits × 2 half-bits):

  S1=1  S2=1   T    A4..A0   C5..C0
  ──┐ ┌──┐ ┌──┐ ┌──  ...
    └─┘  └─┘  └─┘
  Logical 1: space then mark  |  Logical 0: mark then space
  Each half-bit = 889 μs
```

The `rc5_pairs()` function expands 14 bits into 28 half-bit levels, then `fold_manchester()` run-length-encodes consecutive same-level half-bits into (mark_μs, space_μs) pairs for the RMT.

The toggle bit is held in `IrTx.toggle: bool` and flipped on each `tap()` or `blast_power()` call. RC5 receivers use the toggle bit to distinguish a repeated key hold from two separate presses.

### Philips RC6

RC6 is the successor to RC5, introduced by Philips in the 1990s. Echoputer implements *mode 0* (the most common), which carries 8-bit address and 8-bit command. RC6 uses biphase modulation with *inverted polarity* (1 = mark→space, 0 = space→mark) and a wider leader pulse. The toggle bit uses double-width half-bits (444 μs instead of 222 μs). See the [RC-6 Wikipedia article](https://en.wikipedia.org/wiki/RC-6) and [SB-Projects RC6 reference](https://www.sbprojects.net/knowledge/ir/rc6.php).

| Symbol | Duration |
|---|---|
| Leader mark | 2666 μs |
| Leader space | 889 μs |
| Half-bit (normal) | 222 μs |
| Half-bit (toggle) | 444 μs |

The 21-bit RC6 mode-0 frame: start bit (1), 3 mode bits (000), double-width toggle bit, 8-bit address, 8-bit command.

### Sony SIRC

Sony SIRC (Serial Infrared Remote Control) is a pulse-width-modulation protocol used exclusively by Sony devices. Unlike NEC and RC5/RC6, SIRC encodes bits by varying the *mark* duration while keeping the space constant. Echoputer implements the 12-bit variant: 7-bit command + 5-bit address, transmitted LSB-first. See the [SB-Projects SIRC reference](https://www.sbprojects.net/knowledge/ir/sirc.php).

| Symbol | Duration |
|---|---|
| Start mark | 2400 μs |
| Gap (space) | 600 μs |
| One mark | 1200 μs |
| Zero mark | 600 μs |

The frame is: start mark + start gap, then 7 command bits LSB-first, then 5 address bits LSB-first. Each bit is a (mark, 600 μs space) pair.

### Power Blast

The "Power All" button fires the following preset codes in sequence, each repeated three times with 40 ms gaps:

| Protocol | Code | Target brands |
|---|---|---|
| RC5 | sys 0, cmd 0x0C | Philips, Arçelik, Grundig, many EU TVs |
| RC5 | sys 0, cmd 0x20 | Beko-chassis (alternate power) |
| RC6 mode 0 | addr 0, cmd 0x0C | Newer Philips, smart/Android TVs |
| NEC | `0xE0E040BF` | Samsung |
| NEC | `0x20DF10EF` | LG |
| NEC | `0x807F02FD` | Generic NEC TVs |
| Sony SIRC | addr 1, cmd 0x15 | Sony |

The carrier frequency is 38 kHz throughout, which is the exact nominal for NEC and is within tolerance for RC5/RC6 (36 kHz) and Sony SIRC (40 kHz) receivers at handheld range.

### Custom Code Entry

On the Custom row, hex digits 0–9 and a–f shift in a nibble from the right (like a shift register), and Backspace shifts out a nibble to the right. The 32-bit value is displayed as eight uppercase hex digits and transmitted as NEC on Enter.

---

## Level

`src/apps/misc/level.rs`

Spirit level from the BMI270 accelerometer; animated ball on a ring; tilt angle readout in degrees.

### BMI270 Accelerometer

The [Bosch BMI270](https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi270/) is a 6-axis IMU (3-axis accelerometer + 3-axis gyroscope) connected to the Cardputer ADV's internal I²C bus. The firmware reads the accelerometer via `bmi270::read_accel(i2c)`, which returns `[ax, ay, az]` as signed `f32` values in units of *g* (1 g ≈ 9.81 m/s²). At rest flat on a table, `ax ≈ 0`, `ay ≈ 0`, `az ≈ 1.0`.

### Ball Physics

The ball position is derived directly from `ax` and `ay`, scaled by gain constant `K = 45.0` pixels/g and clamped to the ring interior:

```rust
let max = (R - BR - 2) as f32;      // ring_radius - ball_radius - margin
let bx  = CX + (ax * K).clamp(-max, max) as i32;
let by  = CY + (ay * K).clamp(-max, max) as i32;
```

The tilt angle from flat is `atan2(sqrt(ax²+ay²), |az|)` converted to degrees. When tilt is less than 2°, the ball turns green; otherwise it uses the current theme accent colour.

Each `tick()` erases the ball's previous position by filling the ring interior with the background colour, redraws faint crosshair guides, and paints the ball at its new position. The outer ring is drawn once on `enter()` and never erased. The angle readout below the ring is also refreshed each tick.

---

## Steps

`src/apps/misc/stepcount.rs`

Software peak detection on BMI270 accel magnitude; IIR low-pass baseline; 400 ms refractory period; Enter to reset.

The Steps app counts footsteps using a software peak-detection algorithm on the raw BMI270 accelerometer magnitude. It does not use the BMI270's built-in step-counter hardware feature (which requires loading the sensor's proprietary configuration firmware page), keeping the implementation simple and dependency-free.

### Algorithm

Each `tick()` reads the accelerometer, computes magnitude `|a| = sqrt(ax²+ay²+az²)`, and updates a running low-pass average:

```rust
self.avg = self.avg * 0.9 + mag * 0.1;   // IIR filter, α=0.1
let dynamic = mag - self.avg;             // deviation from ~1 g baseline
```

The IIR filter (time constant ≈10 ticks, or about 100–200 ms at typical tick rates) tracks the ~1 g baseline at rest. A step is counted when:

1. `armed == true` (a downward trough `dynamic < −TH × 0.5` was previously seen)
2. `dynamic > TH` where `TH = 0.22 g`
3. At least 400 ms has elapsed since the last counted step (refractory period preventing double-counting)

After counting, `armed` is cleared until the next trough. The arm/peak sequence corresponds to the heel-strike waveform of normal walking gait.

Enter or `r` resets the step count to zero.

---

## Keyboard/Mouse

`src/apps/misc/remote.rs`

Cardputer as USB HID keyboard + mouse over the ESP32-S3 USB-OTG port; lazy OTG claim; Bluetooth is a phase-2 stub.

### USB HID Background

[USB HID](https://www.usb.org/hid) is defined in the [USB HID Specification 1.11](https://www.usb.org/sites/default/files/hid1_11.pdf) and the companion [HID Usage Tables 1.5](https://usb.org/sites/default/files/hut1_5.pdf). HID devices communicate via interrupt transfers and describe their data format through a binary *report descriptor* parsed by the host OS. A keyboard report includes a modifier byte (bit flags for Shift, Ctrl, Alt, GUI) and up to six simultaneous key usage codes. A mouse report includes X/Y delta bytes and a button bitmask.

### Connection and Modes

The `Remote` struct defaults to **Bluetooth** connection mode on entry — a deliberate conservative default that does not claim the USB-OTG peripheral, keeping the USB-Serial-JTAG debug console alive. Pressing G0 toggles to **USB** mode, which lazily calls `UsbHid::claim(parts)` the first time USB is selected. This claim is permanent for the session: the USB-Serial-JTAG console is lost from that point until reboot.

Within USB mode, two sub-modes are available, toggled with Tab:

| Mode | Input | Action |
|---|---|---|
| **Mouse** | ↑/↓/←/→ | Move cursor by DPI step (default 8 px) |
| **Mouse** | `-` / `=` | Decrease / increase DPI step (range 1–60) |
| **Keyboard** | Any character key | Send HID key report via `keymap::hid_usage()` |
| **Keyboard** | Aa / Shift | Toggle sticky shift modifier (0x02 = LeftShift) |
| **Keyboard** | ↑/↓/←/→ | Send arrow key usage codes (0x52/0x51/0x50/0x4F) |

In keyboard mode, the Misc launcher sets a `remote_typing()` flag that the main event loop reads to suppress key auto-repeat. This ensures a single physical key press sends exactly one HID key-press + key-release report pair with no host-side key spam.

The `tick()` method polls the `UsbHid` device (advancing the USB stack state machine) and redraws the screen only when the USB-ready status changes.

> **Bluetooth HID:** The Bluetooth path is a phase-2 stub. `esp-radio 0.18` does not expose GATT or SMP, which are required for BLE HID pairing. Entering Bluetooth mode claims no peripheral and sends nothing.

---

## References

1. Weisbecker, J. A. *CHIP-8 — original COSMAC VIP manual* (RCA, 1977). Cowgod's community reference: [devernay.free.fr/hacks/chip8/C8TECH10.HTM](http://devernay.free.fr/hacks/chip8/C8TECH10.HTM)
2. Wikipedia: [CHIP-8](https://en.wikipedia.org/wiki/CHIP-8)
3. ISO/IEC 18004:2015 — *Information technology — Automatic identification and data capture techniques — QR Code bar code symbology specification*. [iso.org/standard/62021.html](https://www.iso.org/standard/62021.html)
4. Thonky QR Code Tutorial: [thonky.com/qr-code-tutorial](https://www.thonky.com/qr-code-tutorial/)
5. Wikipedia: [QR code](https://en.wikipedia.org/wiki/QR_code); [Reed-Solomon error correction](https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction); [GF(256)](https://en.wikipedia.org/wiki/GF(2%5E8))
6. NEC IR protocol: SB-Projects [sbprojects.net/knowledge/ir/nec.php](https://www.sbprojects.net/knowledge/ir/nec.php)
7. Philips RC-5: Wikipedia [RC-5](https://en.wikipedia.org/wiki/RC-5); SB-Projects [rc5.php](https://www.sbprojects.net/knowledge/ir/rc5.php)
8. Philips RC-6: Wikipedia [RC-6](https://en.wikipedia.org/wiki/RC-6); SB-Projects [rc6.php](https://www.sbprojects.net/knowledge/ir/rc6.php)
9. Sony SIRC: SB-Projects [sbprojects.net/knowledge/ir/sirc.php](https://www.sbprojects.net/knowledge/ir/sirc.php)
10. Espressif: *ESP32-S3 Technical Reference Manual* §33 (RMT), §37 (USB-OTG). [espressif.com](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf)
11. Bosch Sensortec: *BMI270 Datasheet* (6-axis IMU). [bosch-sensortec.com](https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi270/)
12. USB Implementers Forum: *Device Class Definition for HID v1.11*. [usb.org/sites/default/files/hid1_11.pdf](https://www.usb.org/sites/default/files/hid1_11.pdf)
13. HID Usage Tables 1.5. [usb.org/sites/default/files/hut1_5.pdf](https://usb.org/sites/default/files/hut1_5.pdf)
14. Wikipedia: [Linear congruential generator](https://en.wikipedia.org/wiki/Linear_congruential_generator)
15. Wikipedia: [Manchester code / biphase modulation](https://en.wikipedia.org/wiki/Manchester_code)
16. Wikipedia: [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754)
