# Building, Features and Releases

Echoputer is compiled with a fork of the Rust compiler maintained by Espressif, targeting a CPU architecture — [Xtensa LX7](https://www.cadence.com/en_US/home/tools/ip/tensilica-ip/tensilica-xtensa-controllers-and-processors.html) — that the upstream Rust project does not support. Everything from the toolchain selection through the CI release pipeline is shaped by that constraint.

---

## The Xtensa Rust Toolchain

### Why a fork exists

Upstream Rust targets the architectures supported by [LLVM](https://llvm.org/). The Xtensa architecture used in all ESP32 chips is not in the official LLVM release tree; Espressif maintains a downstream fork at [github.com/espressif/llvm-project](https://github.com/espressif/llvm-project) that adds full Xtensa codegen, plus a matching Rust compiler fork at [github.com/esp-rs/rust](https://github.com/esp-rs/rust). The combined result is distributed as the **`esp` toolchain channel**, installable via [`espup`](https://github.com/esp-rs/espup).

### What `espup install` provides

Running `espup install` (after `cargo install espup --locked`) places the following components into `~/.rustup/toolchains/esp/` and related paths:

| Component | Role |
|-----------|------|
| Xtensa-patched `rustc` + `cargo` | Compiles Rust to Xtensa machine code via the fork of LLVM |
| Xtensa LLVM backend | The compiler's code-generation backend; not in upstream LLVM |
| `rust-src` component | The standard-library source tree, needed because `core` and `alloc` must be compiled from source for `xtensa-esp32s3-none-elf` (see `build-std` below) |
| `xtensa-esp32s3-elf-gcc` (or the unified `xtensa-esp-elf-gcc`) | The Xtensa-targeting GCC cross-compiler; used by `build.rs` to compile vendored C cores (`vendor/peanut_gb/`, `vendor/walnut/`, `vendor/minimp3/`) |
| `xtensa-esp32s3-elf-ar` | Archiver for the same; packages the compiled C objects into a static `.a` that the Rust linker consumes |
| `export-esp.sh` | Shell script dropped at `$HOME/export-esp.sh`; sources the correct `PATH` and environment variables (including `LIBCLANG_PATH`); **must be sourced in every shell session before building** |

The pinned toolchain version is declared in `rust-toolchain.toml` at the repository root:

```toml
[toolchain]
channel = "esp"
```

Cargo reads this file and automatically selects the `esp` channel for any command run in the repository tree, so no `+esp` override flags are needed.

### The compile target: `xtensa-esp32s3-none-elf`

The target triple encodes four facts:

| Field | Value | Meaning |
|-------|-------|---------|
| Architecture | `xtensa` | Xtensa LX7 ISA |
| Vendor | `esp32s3` | ESP32-S3 chip variant |
| OS | `none` | No operating system; bare-metal |
| ABI/binary format | `elf` | [ELF](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format) object files |

This target is declared as the default build target in `.cargo/config.toml`:

```toml
[build]
target = "xtensa-esp32s3-none-elf"
```

### `build-std`: compiling `core` and `alloc` from source

The `esp` toolchain does not ship prebuilt library artifacts for `xtensa-esp32s3-none-elf` — no `libcore.rlib`, no `liballoc.rlib`. Cargo's [build-std](https://doc.rust-lang.org/cargo/reference/unstable.html#build-std) unstable feature solves this: it compiles the crates from the `rust-src` component that `espup` installed. The enabling config is in `.cargo/config.toml`:

```toml
[unstable]
build-std = ["core", "alloc"]
```

Only `core` and `alloc` are built from source; `std` is excluded because the firmware is `no_std` (there is no OS to provide file descriptors, threads, or a process model). Every `cargo build` invocation therefore recompiles these two crates for the target, which is why a [Swatinem/rust-cache](https://github.com/Swatinem/rust-cache) step is critical in CI — without caching, the `core`/`alloc` build adds several minutes per run.

### Linker configuration

The ESP32-S3's memory layout, interrupt vector table, and ROM function symbols are described by a chain of linker scripts supplied by `esp-hal`. `.cargo/config.toml` passes two flags to every link step:

```toml
rustflags = [
    "-C", "link-arg=-nostartfiles",
    "-C", "link-arg=-Wl,-Tlinkall.x",
]
```

`-nostartfiles` tells the linker not to look for a C runtime startup object (`crt0.o`); there is no C runtime here. `-Tlinkall.x` pulls in `esp-hal`'s `linkall.x` → `esp32s3.x` → `device.x` chain, which provides the reset vector, exception vectors, the `IROM`/`DROM`/`IRAM`/`DRAM` memory region layout, and the `PROVIDE` symbols the interrupt dispatcher needs.

The `runner` key in the same `[target.xtensa-esp32s3-none-elf]` section makes `cargo run` flash and open a serial monitor directly:

```toml
runner = "espflash flash --monitor"
```

---

## Building the Firmware

### Prerequisites

```bash
cargo install espup --locked
espup install                 # installs the 'esp' channel + LLVM + GCC cross-compiler
. $HOME/export-esp.sh         # adds xtensa-esp32s3-elf-gcc etc. to PATH
cargo install espflash --locked
```

### Compiling a release image

```bash
. $HOME/export-esp.sh
cargo build --release
```

The output ELF lives at `target/xtensa-esp32s3-none-elf/release/echoputer`.

`[profile.release]` in `Cargo.toml` is tuned for a device where the CPU (not flash storage) is the bottleneck:

```toml
[profile.release]
opt-level = 3         # audio synth + WPA PBKDF2 run in the main loop; keep fast
lto = "fat"           # cross-crate link-time optimisation; removes dead radio code
codegen-units = 1     # single CGU required for fat LTO
overflow-checks = false
debug = true          # symbols for esp-backtrace panic traces; stripped from the flashed image
```

`lto = "fat"` (whole-program LTO across all crates) is especially important here: the radio stack (`esp-radio`) and the TCP/IP stack (`smoltcp`) are large crates that export far more than Echoputer uses; fat LTO lets the linker dead-strip unused code paths before the final binary is laid out.

Even `[profile.dev]` uses `opt-level = 2` because unoptimised audio code produces underruns (the synthesis loop cannot push 16 kHz samples fast enough at `-O0`). The radio packages are overridden to `opt-level = 3` unconditionally:

```toml
[profile.dev.package.esp-radio]
opt-level = 3
[profile.dev.package.esp-rtos]
opt-level = 3
```

### `espflash save-image`: the app-only `.bin`

The ELF is not the file that gets flashed. [espflash](https://github.com/esp-rs/espflash) post-processes it into an image the ESP32-S3 bootloader understands:

```bash
espflash save-image --chip esp32s3 \
  target/xtensa-esp32s3-none-elf/release/echoputer \
  echoputer.bin
```

`save-image` is an **offline** (no device required) subcommand. It:

1. Reads the ELF sections.
2. Separates code destined for the instruction-cache-mapped flash region (`IROM`) from data that must be copied to DRAM at boot (`DROM`/`.data`).
3. Prepends the [ESP-IDF application descriptor](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/system/app_image_format.html) that the second-stage bootloader and M5Stack Launcher validate. The `esp-bootloader-esp-idf` crate and its `esp_app_desc!()` macro embed this descriptor in the ELF at compile time; `espflash` finds it by its magic bytes.
4. Outputs a flat binary whose offset within flash is `0x10000` (the default app partition start in the ESP32-S3 partition table).

The resulting `.bin` is self-contained: it encodes the full memory layout without requiring the ELF symbol table at flash time.

### Installing on the device

**Via bmorcelli's Launcher (recommended for end users):** Copy `echoputer.bin` to the root of a FAT32 SD card, open the Launcher's SD menu, and install from there. The Launcher reads the app descriptor Echoputer embeds (via `esp-bootloader-esp-idf`) to validate the image before writing it to the app partition.

**Via USB (direct flash, for development):**

```bash
espflash flash --port /dev/cu.usbmodem* --baud 921600 --monitor \
  target/xtensa-esp32s3-none-elf/release/echoputer
```

`espflash flash` accepts the ELF directly (it runs the same conversion internally) and writes it over USB Serial/JTAG. `--baud 921600` saturates the USB CDC link; default 115200 is slow for an 8 MB flash.

**Writing the pre-built `.bin` by offset:**

```bash
espflash write-bin 0x10000 echoputer-base.bin
```

`0x10000` is the app partition start.

---

## `build.rs`: Vendored C Cores

Two features require linking a C library that has no `no_std` Rust equivalent: the Game Boy emulator core and the MP3 decoder. Both are compiled by `build.rs` using the [`cc` crate](https://docs.rs/cc) and the Xtensa GCC that `espup` installed.

### Common Xtensa cross-compile flags

`build.rs` probes for the compiler prefix at runtime, trying `xtensa-esp32s3-elf-gcc` first, then the unified `xtensa-esp-elf-gcc`, so it works on both the per-chip and the unified espup installs:

```rust
fn xtensa_prefix() -> &'static str {
    for prefix in ["xtensa-esp32s3-elf", "xtensa-esp-elf"] {
        if std::process::Command::new(format!("{prefix}-gcc"))
            .arg("--version").output().is_ok()
        {
            return prefix;
        }
    }
    "xtensa-esp32s3-elf"
}
```

Every C compile passes these flags regardless of which core is being built:

| Flag | Purpose |
|------|---------|
| `-mlongcalls` | Allows the assembler to relax short `CALL` instructions to `L32R`+`CALLX` when the target is more than ±512 KB away — essential in a large linked image where literal pools overflow the default call range |
| `-ffunction-sections` / `-fdata-sections` | Places each function/data item in its own ELF section so the linker can dead-strip unused C code alongside unused Rust code |
| `-ffreestanding` / `-fno-builtin` | Suppresses GCC's assumption that host libc symbols (`memcpy`, `malloc`, …) exist; the firmware provides `mem*` via Rust's `compiler-builtins` |
| `-DNDEBUG` | Strips assertion and debug branches from the C core |

### `vendor/peanut_gb/` — the Game Boy DMG core (feature `emu`)

[Peanut-GB](https://github.com/deltabeard/Peanut-GB) is a single-header, MIT-licensed C99 Game Boy (DMG) emulator. `build.rs` compiles `vendor/peanut_gb/wrapper.c` (which `#include`s `peanut_gb.h`) and `vendor/peanut_gb/minigb_apu.c` (the companion audio processor unit emulator). Two `#define`s synchronise the APU with the firmware's I2S pipeline:

```c
-DAUDIO_SAMPLE_RATE=16000          // matches the ES8311 / I2S clock
-DMINIGB_APU_AUDIO_FORMAT_S16SYS   // native-endian int16 samples for DMA
```

The resulting static library is linked as `peanut_gb`. The Rust FFI declarations in `src/apps/emu/ffi.rs` import `emu_*` symbols from this library.

### `vendor/walnut/` — the Game Boy Color core (feature `emugbc`)

`emugbc` swaps the DMG-only Peanut-GB core for Walnut-CGB, a Game Boy Color fork. `build.rs` detects the `CARGO_FEATURE_EMUGBC` environment variable and routes to `vendor/walnut/wrapper_cgb.c` + `vendor/walnut/walnut_cgb.h`, producing a library named `walnut_cgb`. The `peanut_gb` and `walnut_cgb` libraries expose the same `emu_*` ABI, so only the C compile and the LCD pixel-format handling change; the rest of the emulator Rust code is shared. The GBC core needs more RAM: 16 KB VRAM banks and 32 KB WRAM banks versus the DMG's single pages.

### `vendor/minimp3/` — the MP3 decoder (feature `player`)

[minimp3](https://github.com/lieff/minimp3) is a single-header, CC0 (public domain) MP3 decoder. `build.rs` compiles `vendor/minimp3/wrapper.c` with `-O3` (the MDCT synthesis filter is the CPU hotspot) into a static library named `minimp3`. A firmware-specific patch is required after vendoring: the decoder's `mp3dec_scratch_t scratch` local variable (~16 KB) must be changed from a stack allocation to `static` to avoid overflowing the bare-metal task stack:

```c
// ECHOPUTER PATCH: stack overflow on LX7 bare-metal task stack (~8 KB)
// mp3dec_scratch_t scratch;          // original: stack-allocated
static mp3dec_scratch_t scratch;      // patched: function-static (decode is single-threaded)
```

The `player` feature is off by default specifically so the default `cargo build` (and CI's base variant) do not need the Xtensa GCC.

### Feature-gating the C compile

Both `build_emu()` and `build_player()` check for their respective `CARGO_FEATURE_*` environment variable at the start and return early if the feature is absent:

```rust
fn build_player() {
    if std::env::var_os("CARGO_FEATURE_PLAYER").is_none() {
        return;
    }
    // ...
}
```

If the header is missing (the `vendor/` directory has not been populated), `build.rs` emits a `cargo:warning=` diagnostic rather than failing — `cargo check --features player` still type-checks the Rust FFI declarations; only a full `cargo build` needs the header at link time.

---

## Cargo Features

All features are off by default. The table below covers all features declared in `Cargo.toml`, grouped by function.

### Shippable features

These are the axes the seven released binary variants are built from.

| Feature | Adds | C compile needed | Notes |
|---------|------|-----------------|-------|
| *(none — base)* | WAV-only Player, all apps except Game Boy. Pure Rust. | No | The default `cargo build --release` |
| `player` | MP3 decode in the Player via vendored `minimp3` | Yes (`xtensa-*-elf-gcc`) | WAV still works without this flag; only `.mp3` decode needs it |
| `emu` | Game Boy (DMG) emulator via Peanut-GB | Yes | ROM loaded from `/ECHO/ROMS/` on SD; `.sav` battery saves |
| `emugbc` | Game Boy Color emulator via Walnut-CGB (implies `emu`) | Yes (different core) | Heavier core; ~27 fps from SD vs DMG's ~60 fps; choppier APU audio |
| `extscreen` | Mirrors the UI to an external ILI9341 SPI screen — a second `mipidsi` display on the shared SPI3 bus, with a native 320×240 home menu | No | Needs the hardware mod (see [External ILI9341 Screen](External-ILI9341-Screen)); default builds are byte-identical when the flag is off |

Features combine freely: `cargo build --release --features emugbc,player` is the heaviest build. The two large heap consumers (Game Boy core buffers, MP3 scratch buffer) are allocated lazily and never both active simultaneously, so neither permanently reserves RAM the boot stack needs.

### Self-test and diagnostic features

These features are compile gates: they must keep compiling. Most are diagnostics/self-tests rather than shippable images; `deauth` (last row) is the exception — a real opt-in capability you would flash to use.

| Feature | Trigger | What it does at runtime |
|---------|---------|------------------------|
| `selftest` | `--features selftest` | At boot, drives every Hacking tool (beacon spam, probe flood, BLE spam, deauth, handshake capture, PMKID, wardrive, camera finder, LAN scan) once over the serial port, prints pass/fail, then falls through to the normal menu. No keypresses needed. |
| `networktest` | `--features networktest` | At boot, exercises every no-radio code path: HTTP/1.0 parser + request builder, base64 encode/decode, MD5 + HTTP Digest ([RFC 2617](https://www.rfc-editor.org/rfc/rfc2617)) auth, SHA-256 + HMAC-SHA256 ([NIST FIPS 180-4](https://csrc.nist.gov/publications/detail/fips/180/4/final), [RFC 4231](https://www.rfc-editor.org/rfc/rfc4231)), WPA SHA-1/HMAC-SHA-1/PBKDF2/PMK derivation ([IEEE 802.11-2020](https://standards.ieee.org/ieee/802.11/7028/)), EAPOL + PMKID parse, wordlist crack, `.22000` export, camera snapshot/PTZ path maps, wardrive CSV rows, and the offload-config round-trip — over serial, against canned vectors. Requires `smoltcp/alloc` for the loopback TCP round-trip. |
| `emutest` | `--features emutest` | Runs an embedded test ROM for 60 frames at boot and prints `gb_init`/FPS/PPU diagnostics over serial; implies `emu` |
| `irtest` | `--features irtest` | Sweeps all IR protocols (NEC, RC5, RC6, Sony SIRC), codes, and carrier frequencies on GPIO44 over serial; used to find which `IRTEST #` toggles a specific TV without pressing buttons |
| `keylog` | `--features keylog` | Prints every raw TCA8418 keyboard event (key-down/key-up + row/col) over serial; used during bring-up to confirm the matrix wiring and design hold-to-repeat logic |
| `psramprobe` | `--features psramprobe` | At boot, probes for external PSRAM and prints its size over serial; determines whether a ROM-storage strategy can use PSRAM |
| `audiodiag` | `--features audiodiag` | Logs I2S audio health once per second: bytes pushed vs the 64000 B/s realtime target, underrun count, maximum free-space seen; for debugging stutter without a logic analyser |
| `deauth` | `--features deauth` | Overrides the IDF blob's `ieee80211_raw_frame_sanity_check` (returns OK) so deauth/disassoc frames actually transmit — `build.rs` adds `-Wl,--allow-multiple-definition` so the override wins the link. Makes the Deauth Flood tool functional and gives Handshake Capture a deauth-assist (kick a client → it re-associates → catch the 4-way immediately). Off by default; ineffective against PMF/802.11w. See [Evil Twin and Deauth](Evil-Twin-and-Deauth). |

### Feature interaction: `smoltcp/alloc`

The `networktest` feature enables the `smoltcp/alloc` Cargo dependency feature, which switches smoltcp's socket buffers from fixed caller-owned arrays to heap-backed `Vec`s. This is required for the loopback TCP test (which needs a dynamically sized socket buffer) but is undesirable in the normal firmware build (every heap allocation is a fragmentation risk on 512 KB SRAM with no PSRAM). The dependency line in `Cargo.toml` makes this explicit:

```toml
smoltcp = { version = "0.13", default-features = false, features = [
    "medium-ethernet", "proto-ipv4", "proto-dhcpv4",
    "socket-udp", "socket-tcp", "socket-dhcpv4",
] }

# networktest only:
networktest = ["smoltcp/alloc"]
```

---

## The Seven Shippable Binary Variants

Every push to `main` that touches non-documentation files builds and publishes exactly seven `.bin` files. The naming encodes the feature set so a user can choose without reading the source:

| Binary name | Cargo feature flags | What is included |
|-------------|--------------------|---------------------------------|
| `echoputer-base.bin` | *(none)* | All apps, WAV player, no Game Boy, no MP3 |
| `echoputer-mp3.bin` | `player` | + MP3 decode |
| `echoputer-gameboy.bin` | `emu` | + Game Boy DMG (Peanut-GB) |
| `echoputer-gameboy-mp3.bin` | `emu,player` | + Game Boy DMG + MP3 |
| `echoputer-gameboy-color.bin` | `emugbc` | + Game Boy Color (Walnut-CGB) |
| `echoputer-gameboy-color-mp3.bin` | `emugbc,player` | + Game Boy Color + MP3 |
| `echoputer-extscreen.bin` | `extscreen` | + external ILI9341 screen mirror (native 320×240 menu) |

All seven include: the full app suite (REPL, Games, Web UI, Hacking Suite, Player (WAV), Synth, File Browser, Stopwatch, Notes, Misc sub-launcher, Charge, Settings, System), bilingual EN/TR UI, and the Compute Offload client.

---

## CI: GitHub Actions Workflow

The workflow file is `.github/workflows/ci.yml`. It runs on every push to `main` (skipping `.md`/`LICENSE`/`.gitignore` changes) and every pull request.

### Concurrency control

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

At most one CI run proceeds per ref at once; a new push cancels the in-flight run. This avoids queuing up redundant runs during rapid iteration.

### Least-privilege token model

```yaml
permissions:
  contents: read
```

The top-level token is read-only. The `firmware` job — which runs third-party proc-macros and `build.rs` scripts — cannot use the token to write to the repository even if a supply-chain compromise injects malicious code. Only the `release` job opts into `contents: write` to create releases and tags.

### The `firmware` job matrix

The matrix runs fifteen parallel jobs: seven shippable variants (`upload: 'true'`) and eight compile-gate variants (`upload: 'false'`):

```yaml
matrix:
  include:
    - { label: base,                 bin: echoputer-base,              features: '',             upload: 'true'  }
    - { label: mp3 player,           bin: echoputer-mp3,               features: 'player',       upload: 'true'  }
    - { label: game boy (dmg),       bin: echoputer-gameboy,           features: 'emu',          upload: 'true'  }
    - { label: game boy (dmg) + mp3, bin: echoputer-gameboy-mp3,       features: 'emu,player',   upload: 'true'  }
    - { label: game boy color,       bin: echoputer-gameboy-color,     features: 'emugbc',       upload: 'true'  }
    - { label: game boy color + mp3, bin: echoputer-gameboy-color-mp3, features: 'emugbc,player',upload: 'true'  }
    - { label: external screen,      bin: echoputer-extscreen,         features: 'extscreen',    upload: 'true'  }
    - { label: self-test (gate),     bin: '',                          features: 'selftest',     upload: 'false' }
    - { label: net-test (gate),      bin: '',                          features: 'networktest',  upload: 'false' }
    - { label: ir-test (gate),       bin: '',                          features: 'irtest',       upload: 'false' }
    - { label: emu-test (gate),      bin: '',                          features: 'emutest',      upload: 'false' }
    - { label: keylog (gate),        bin: '',                          features: 'keylog',       upload: 'false' }
    - { label: psram-probe (gate),   bin: '',                          features: 'psramprobe',   upload: 'false' }
    - { label: audio-diag (gate),    bin: '',                          features: 'audiodiag',    upload: 'false' }
    - { label: deauth (gate),        bin: '',                          features: 'deauth',       upload: 'false' }
```

`fail-fast: false` ensures that one variant failing (e.g. a RAM-tight combination) does not cancel the others, so the full picture of which variants are broken is visible without re-running.

### Toolchain installation step

```yaml
- name: Install Xtensa Rust toolchain (esp)
  uses: esp-rs/xtensa-toolchain@v1.7
  with:
    default: true
    buildtargets: esp32s3
    ldproxy: false
```

[esp-rs/xtensa-toolchain](https://github.com/esp-rs/xtensa-toolchain) installs the `esp` channel (the Espressif Rust fork + patched LLVM), the `rust-src` component (for `build-std`), and the bare-metal `xtensa-esp-elf-gcc` cross-compiler that `build.rs` invokes for the C cores. `ldproxy: false` because Echoputer does not use ESP-IDF's build system.

### Caching

```yaml
- uses: Swatinem/rust-cache@v2
  with:
    key: ${{ matrix.bin || matrix.features }}
```

The cache key is per-variant to prevent features that introduce different `CARGO_FEATURE_*` environment variables from invalidating each other's cached `core`/`alloc` build artefacts. Without this, each run recompiles `core` + `alloc` from source (several minutes each).

### Build step

```yaml
- name: Build (release)
  env:
    FEATURES: ${{ matrix.features }}
  run: |
    if [ -n "$FEATURES" ]; then
      cargo build --release --features "$FEATURES"
    else
      cargo build --release
    fi
```

An empty `features` string means the base build; passing `--features ''` to cargo is valid but produces a spurious warning, so the `if` branch is avoided.

### `espflash` installation and image production

For shippable variants only:

```yaml
- name: Install cargo-binstall
  if: matrix.upload == 'true'
  uses: cargo-bins/cargo-binstall@main

- name: Build flashable image (${{ matrix.bin }}.bin)
  if: matrix.upload == 'true'
  run: |
    cargo binstall -y --force espflash
    espflash save-image --chip esp32s3 \
      target/xtensa-esp32s3-none-elf/release/echoputer ${{ matrix.bin }}.bin
```

`cargo binstall` fetches the pre-built `espflash` binary from GitHub Releases rather than compiling it from source (which would add several minutes). The workflow-level `GITHUB_TOKEN` authenticates the GitHub API calls so rate-limiting does not fall back to a slow from-source compile. `--force` is required: `rust-cache` restores the cargo metadata that records `espflash` as installed, but not the binary itself; without `--force`, `binstall` sees the record and skips the install, leaving `espflash` absent from `PATH` (exit 127).

### The `crack-server` job

A separate job builds the host-side WPA crack-offload server as a fully static musl binary:

```yaml
crack-server:
  name: crack-server (linux-musl)
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - name: Install stable Rust + musl target
      run: |
        rustup toolchain install stable --profile minimal --no-self-update
        rustup target add x86_64-unknown-linux-musl --toolchain stable
        sudo apt-get install -y musl-tools
    - name: Build static musl binary
      run: |
        mkdir -p "$RUNNER_TEMP/cs"
        cp offload/crack-server/Cargo.toml "$RUNNER_TEMP/cs/"
        cp -r offload/crack-server/src "$RUNNER_TEMP/cs/"
        cd "$RUNNER_TEMP/cs"
        cargo +stable build --release --target x86_64-unknown-linux-musl
        cp target/x86_64-unknown-linux-musl/release/crack-server \
          "$GITHUB_WORKSPACE/crack-server-x86_64-linux"
        sha256sum crack-server-x86_64-linux > crack-server-x86_64-linux.sha256
```

The server source is **copied out of the repository** into a temporary directory before building. This is essential: the root `.cargo/config.toml` sets `target = "xtensa-esp32s3-none-elf"` and `build-std = ["core", "alloc"]`; if the server were built in-tree it would inherit these settings, attempt to compile a no_std Xtensa binary instead of a Linux binary, and fail. Building from a separate directory that lacks `.cargo/config.toml` lets it use the `stable` toolchain against the prebuilt `x86_64-unknown-linux-musl` stdlib.

The `sha256sum` checksum is included in the release artifacts; `server-install.sh` verifies the binary against it before installing it as root — a supply-chain integrity check for an operation that grants the binary root systemd privileges.

See [[Compute Offload Server]] for the server's API and installation procedure.

---

## GitHub Releases: Per-Commit Release Strategy

### One release per commit

The `release` job runs after both `firmware` and `crack-server` succeed, only on pushes to `main`. It creates a **separate GitHub Release for each commit** rather than a rolling "latest" release:

```bash
SHORT="${GITHUB_SHA:0:7}"
TAG="$(printf 'r%05d' "$GITHUB_RUN_NUMBER")-$SHORT"
```

The tag format `r%05d-<sha>` (e.g. `r00042-a1b2c3d`) is carefully chosen: leading with `r` + a zero-padded monotonic run number means GitHub's releases page (which sorts by tag name descending) shows the newest build at the top. Older bare-SHA tags from before this scheme was introduced sort below the `r`-prefixed ones.

### Re-run safety

```bash
gh release delete "$TAG" --cleanup-tag --yes ... 2>/dev/null || true
gh release create "$TAG" ...
```

If a CI run is re-triggered for the same commit, `run_number` is stable across re-runs, so the same tag is produced. The delete-then-create sequence ensures the re-run replaces its own release without touching any other commit's release.

### Release artifacts

Each release ships:

| File | Source |
|------|--------|
| `echoputer-base.bin` | `firmware` matrix, base variant |
| `echoputer-mp3.bin` | `firmware` matrix, `player` variant |
| `echoputer-gameboy.bin` | `firmware` matrix, `emu` variant |
| `echoputer-gameboy-mp3.bin` | `firmware` matrix, `emu,player` variant |
| `echoputer-gameboy-color.bin` | `firmware` matrix, `emugbc` variant |
| `echoputer-gameboy-color-mp3.bin` | `firmware` matrix, `emugbc,player` variant |
| `crack-server-x86_64-linux` | `crack-server` job; static musl binary |
| `crack-server-x86_64-linux.sha256` | SHA-256 of the above |
| `server-install.sh` | `offload/server-install.sh` from the repo |

`--latest` is passed to `gh release create`, so `github.com/<repo>/releases/latest` always resolves to the newest build.

---

## Release Pruning

The `release` job includes three cleanup steps that run after creating the new release.

### 1. Prune orphaned releases (history rewrite safety)

After a `git filter-repo` + force-push rewrites history, old per-commit releases point to commits that no longer exist. The prune step detects this and deletes them:

```bash
gh release list --limit 1000 --json tagName --jq '.[].tagName' |
while read -r tag; do
  sha="$(gh api "repos/.../git/ref/tags/$tag" --jq '.object.sha')" || sha=""
  [ -n "$sha" ] || { echo "skip $tag (no resolvable tag ref)"; continue; }
  if commit="$(git rev-parse -q --verify "${sha}^{commit}")" \
     && git merge-base --is-ancestor "$commit" HEAD; then
    : # still in history — keep
  else
    gh release delete "$tag" --cleanup-tag --yes
  fi
done
```

The logic is conservative: it only deletes a release when it **positively confirms** the commit is absent. Any API error causes a `continue`, not a deletion, so a flaky network call never nukes a valid release.

### 2. Prune old releases (keep newest 10)

```bash
gh release list --limit 1000 --json tagName,createdAt \
  --jq "sort_by(.createdAt) | reverse | .[10:] | .[].tagName" |
while read -r tag; do
  gh release delete "$tag" --cleanup-tag --yes
done
```

The ten most recent releases are kept; older ones are deleted (with their tags). This limits storage and keeps the releases page uncluttered. `--cleanup-tag` removes both the release and its associated git tag in one call.

### 3. Prune dangling tags (no backing release)

A history rewrite (or a manual release deletion before `--cleanup-tag` existed) can leave git tags that have no corresponding GitHub Release. These orphan the Tags page from the Releases page:

```bash
gh release list --limit 1000 --json tagName --jq '.[].tagName' | sort > /tmp/rel_tags
[ -s /tmp/rel_tags ] || { echo "no releases listed — skipping tag prune"; exit 0; }
git ls-remote --tags origin | sed 's#.*refs/tags/##; s/\^{}//' | sort -u > /tmp/all_tags
comm -23 /tmp/all_tags /tmp/rel_tags | while read -r tag; do
  gh api -X DELETE "repos/.../git/refs/tags/$tag" || true
done
```

The safety check `[ -s /tmp/rel_tags ]` (non-empty file) guards against an API outage returning an empty list, which would cause `comm -23` to consider every existing tag as dangling and delete all of them.

---

## Quick Reference: Common Build Commands

```bash
# Source the toolchain environment (required in every shell)
. $HOME/export-esp.sh

# Default build (base — no Game Boy, WAV-only player)
cargo build --release

# Add MP3 decode
cargo build --release --features player

# Game Boy DMG (Peanut-GB)
cargo build --release --features emu

# Game Boy Color (Walnut-CGB)
cargo build --release --features emugbc

# Full: Game Boy Color + MP3
cargo build --release --features emugbc,player

# Produce the flashable .bin from the ELF
espflash save-image --chip esp32s3 \
  target/xtensa-esp32s3-none-elf/release/echoputer \
  echoputer.bin

# Flash directly over USB (development)
espflash flash --port /dev/cu.usbmodem* --baud 921600 --monitor \
  target/xtensa-esp32s3-none-elf/release/echoputer

# Flash the pre-built .bin by offset
espflash write-bin 0x10000 echoputer-base.bin

# Run the radio self-test (serial, no keypresses)
cargo build --release --features selftest

# Run the crypto/parser unit-test suite (no WiFi needed)
cargo build --release --features networktest

# Compile-check every diagnostic gate
cargo build --release --features selftest,networktest,irtest,emutest,keylog,psramprobe,audiodiag
```

---

## References

- [Espressif LLVM fork (Xtensa codegen)](https://github.com/espressif/llvm-project)
- [esp-rs/rust — Espressif Xtensa Rust fork](https://github.com/esp-rs/rust)
- [espup — Xtensa toolchain installer](https://github.com/esp-rs/espup)
- [espflash — ESP32 flash tool](https://github.com/esp-rs/espflash)
- [esp-rs/xtensa-toolchain — GitHub Actions action](https://github.com/esp-rs/xtensa-toolchain)
- [Cargo build-std — unstable reference](https://doc.rust-lang.org/cargo/reference/unstable.html#build-std)
- [cc crate — C compilation from build scripts](https://docs.rs/cc)
- [Peanut-GB — single-header Game Boy DMG emulator](https://github.com/deltabeard/Peanut-GB)
- [minimp3 — public-domain single-header MP3 decoder](https://github.com/lieff/minimp3)
- [Swatinem/rust-cache — GitHub Actions Rust cache action](https://github.com/Swatinem/rust-cache)
- [cargo-binstall — binary installer for Cargo tools](https://github.com/cargo-bins/cargo-binstall)
- [ELF (Executable and Linkable Format) — Wikipedia](https://en.wikipedia.org/wiki/Executable_and_Linkable_Format)
- [Xtensa LX7 processor overview — Cadence](https://www.cadence.com/en_US/home/tools/ip/tensilica-ip/tensilica-xtensa-controllers-and-processors.html)
- [ESP32-S3 Technical Reference Manual — Espressif](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf)
- [ESP-IDF Application Image Format — Espressif Docs](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/system/app_image_format.html)
- [LLVM Project](https://llvm.org/)
- [NIST FIPS 180-4 — Secure Hash Standard (SHA-1, SHA-256)](https://csrc.nist.gov/publications/detail/fips/180/4/final)
- [RFC 4231 — HMAC-SHA Test Vectors](https://www.rfc-editor.org/rfc/rfc4231)
- [RFC 2617 — HTTP Authentication: Basic and Digest](https://www.rfc-editor.org/rfc/rfc2617)
- [IEEE 802.11-2020 — Wireless LAN MAC and PHY Specifications](https://standards.ieee.org/ieee/802.11/7028/)
- [bmorcelli/M5Launcher](https://github.com/bmorcelli/M5Launcher)
