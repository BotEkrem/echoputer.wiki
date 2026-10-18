# Grove Mini Track Ball

The **`trackball`** feature lets a [Grove Mini Track Ball](https://wiki.seeedstudio.com/Grove-Mini_Track_Ball/) drive the whole UI — menus, app lists, settings — without touching the keyboard. Roll the ball to move the selection, click to select, double-click to go back. It is a hardware mod + an opt-in build flag; the default firmware is byte-identical when the flag is off.

It works by **synthesizing the same `(row,col)` key events the physical keyboard produces**, so the entire navigation path (home menu, every sub-launcher, Settings, Hacking, …) reacts to the ball exactly as it does to the arrow cluster + ENTER + ESC — no per-screen changes.

> **Off by default.** Build with `--features trackball`. With the flag off, none of this code is compiled, the second I2C bus is never created, and GPIO1/GPIO2 are left alone.

---

## What it maps to

| Ball action | Emulated key | Effect |
|-------------|--------------|--------|
| Roll up / down | `Up` / `Down` | move the selection |
| Roll left / right | `Left` / `Right` | move / adjust a value where a screen uses L/R |
| Single click | `ENTER` | select / enter |
| Double click | `ESC` (the `` ` `` key) | go back one level |

Single-click fires after a short window (so it can tell a single from a double); a second click inside that window is the double → ESC. See [Click handling](#click-handling).

---

## The module

| Property | Value |
|----------|-------|
| Part | Seeed [Grove Mini Track Ball](https://wiki.seeedstudio.com/Grove-Mini_Track_Ball/) (STM8 MCU, 5-way ball: up/down/left/right + press) |
| Interface | **I2C, address `0x4A`** (7-bit) |
| Logic / VCC | 3.3 V – 5.5 V |
| Connector | Grove HY2.0 4-pin: `GND · VCC · SDA · SCL` |

> ⚠️ **Power it from 3.3 V, not the Grove 5 V pin.** The module's I2C pull-ups sit on its VCC rail; at 5 V they would pull SDA/SCL to **5 V**, and the ESP32-S3 GPIOs are **not 5 V-tolerant**. The ESP32-S3's one 5 V-tolerant-ish exception does not apply to GPIO1/GPIO2. Unlike the [ILI9341 screen](External-ILI9341-Screen) (which has onboard level shifters), this module's I2C lines are at VCC level — so feed VCC from a 3.3 V regulator (the same small LDO a [CC1101](Hardware-and-Pinout) needs; the ADV headers only give 5 V).

---

## Wiring

The ball hangs off the ADV's **Grove HY2.0 PORT.A**, which breaks out `GND · 5V · G2 · G1` (see [Hardware and Pinout](Hardware-and-Pinout)). `G1`/`G2` are **GPIO1/GPIO2** — both unused by the rest of the firmware — and become a **second I2C bus** (the ESP32-S3 has two I2C controllers; the internal keyboard/codec/IMU bus is `I2C0` on G8/G9, so the ball gets `I2C1`).

| Grove / ball pin | ← Cardputer | Net |
|------------------|-------------|-----|
| `GND` | Grove `G` | GND |
| `VCC` | **3.3 V regulator out** (not Grove 5V — see the warning above) | 3V3 |
| `SDA` | Grove `G2` (**GPIO2**) | I2C1 SDA |
| `SCL` | Grove `G1` (**GPIO1**) | I2C1 SCL |

If the module does not respond (`TRACKBALL probe @0x4A: no ACK` over serial at boot), **swap SDA/SCL** — the Grove signal order vs these two pins is the one thing to confirm on your board. In firmware that is the `.with_sda(GPIO2).with_scl(GPIO1)` pair.

---

## Firmware

### Second I2C bus

Brought up next to the internal bus, on `I2C1` at 100 kHz:

```rust
let mut bus = I2c::new(peripherals.I2C1, I2cConfig::default().with_frequency(Rate::from_khz(100)))?
    .with_sda(peripherals.GPIO2)   // Grove G2
    .with_scl(peripherals.GPIO1);  // Grove G1
let mut tb = trackball::Trackball::new();
tb.probe(&mut bus); // prints "TRACKBALL probe @0x4A: OK / no ACK" over serial
```

### Reading the module

The STM8 keeps **accumulated counts** in five registers — `0x00` UP, `0x01` DOWN, `0x02` LEFT, `0x03` RIGHT, `0x04` CLICK. Each is read with the module's read-mode handshake: write `[0x00 (read-mode), reg, 1]`, then read **one** byte.

We don't assume whether a counter auto-clears on read or on the module's own timer. A small `delta()` tolerates both — a rising count is `cur - last` (accumulate-until-timer); a drop means it was cleared and `cur` is already the fresh total — so it never double-counts stale motion and never misses a reset.

### Motion: banking micro-rolls

A trackball emits lots of tiny counts; one count = one menu step would be hair-trigger. Instead each poll (every 30 ms) picks the **dominant direction** and **banks** its counts toward a `STEP_THRESHOLD` (default **3**). One full threshold = one arrow-key step; the remainder carries over. Two rules keep it predictable:

- **Micro-rolls accumulate with no time limit** — many small nudges in one direction add up to a step (you can inch from *Player* down to *File Browser* with repeated tiny rolls). There is no idle decay that would silently discard a partial roll.
- **A change of direction discards the bank** — start rolling a different way and the half-step you had one way is dropped, so it can't leak a phantom step.

A per-axis queue (capped at `MAX_QUEUE = 4`) drains one step per loop pass, so a hard flick scrolls a few lines, not dozens.

### Click handling

The CLICK counter feeds a single-vs-double discriminator with a `DOUBLE_MS = 350` window:

- a lone click arms the window; if nothing follows, it resolves to **ENTER**;
- a second click inside the window (or two in one poll) is a **double** → **ESC/back**.

So a single click costs ~350 ms of latency (the price of offering a double-click), which is fine for "enter vs back".

### Injecting into the input path

The main loop drains keyboard events, then synthesizes hold-to-repeat, then — when nothing else is pending — asks the trackball for an event. Because the ball returns an ordinary `tca8418::KeyEvent { pressed: true, row, col }` with the nav keys' own `(row,col)`, it flows through the **exact same dispatch** as a keypress:

```rust
_ => {
    #[cfg(feature = "trackball")]
    { match trackball.next(&mut i2c_tb) { Some(e) => e, None => break } }
    #[cfg(not(feature = "trackball"))]
    { break }
}
```

### Mount: inverted axes

This build is tuned for the ball mounted with its **Grove socket pointing down**, which rotates the module 180° relative to its own labels — so the firmware maps the UP counter to the **Down** key, LEFT to **Right**, etc. (a single `DIRS` table in `trackball.rs`). If your mount differs and the axes feel wrong, flip that table.

---

## Build & flash

```bash
cargo build --release --features trackball
# combine freely, e.g. with the external screen:
cargo build --release --features extscreen,trackball
```

Pure Rust, no C compile. Watch the boot serial for `TRACKBALL probe @0x4A: OK` to confirm the bus/address.

### Tuning (all in `src/hal/trackball.rs`)

| Constant | Default | Effect |
|----------|---------|--------|
| `STEP_THRESHOLD` | `3` | counts banked per nav step — higher = less sensitive |
| `POLL_MS` | `30` | how often the bus is read |
| `DOUBLE_MS` | `350` | single-vs-double-click window |
| `MAX_QUEUE` | `4` | max steps a single flick can queue per axis |

### If it misbehaves

| Symptom | Fix |
|---------|-----|
| No response at all; serial says `no ACK` | swap SDA/SCL (`GPIO2`↔`GPIO1`); check VCC/GND |
| Axes inverted / swapped | flip the `DIRS` mapping in `trackball.rs` for your mount |
| Too sensitive / too sluggish | raise / lower `STEP_THRESHOLD` |
| Tiny rolls never register | they bank until a step — lower `STEP_THRESHOLD`, or confirm you're rolling one consistent direction (a direction change resets the bank) |

---

## See also

- [Hardware and Pinout](Hardware-and-Pinout) — the full board pinout, the Grove PORT.A pins, the internal I2C bus
- [External ILI9341 Screen](External-ILI9341-Screen) — the other opt-in hardware mod, and the 3.3 V / 5 V header situation
- [Building & Releases](Building-Features-and-Releases) — feature flags and how the build variants are published
