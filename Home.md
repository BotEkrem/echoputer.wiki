# Echoputer Wiki

**Echoputer** is a bare-metal [`no_std`](https://rust-lang.github.io/rfcs/1184-stabilize-no-std.html) Rust firmware for the [M5Stack Cardputer ADV](https://docs.m5stack.com/en/core/Cardputer) (ESP32-S3, Xtensa LX7), built directly on [esp-hal](https://github.com/esp-rs/esp-hal) — **no ESP-IDF app framework underneath**. It boots the hardware itself and drops into a home screen from which everything runs as a self-contained app: a keyboard synth, an audio player, a Game Boy emulator, an arcade launcher, a scripting REPL, an SD-card file browser and utilities, a web dashboard, and a full Wi-Fi/BLE security toolkit.

This wiki explains **everything in the firmware** — what each piece is and how it actually works, down to the protocols, algorithms, and hardware behind it, with citations. Pick a page below.

## Getting started

- **[Architecture and Boot](Architecture-and-Boot)** — the no_std/esp-hal/esp-rtos model, the boot sequence, the app state machine, the memory budget.
- **[Hardware and Pinout](Hardware-and-Pinout)** — the ADV board, every peripheral, its bus + pins + driver, and the boot-time gotchas.
- **[External ILI9341 Screen](External-ILI9341-Screen)** — the optional second SPI display on the SD's shared bus: the wiring, the `mipidsi` driver, and the native 320×240 home menu.
- **[Grove Mini Track Ball](Grove-Mini-Track-Ball)** — the optional I2C trackball that drives menu/app navigation (roll = arrows, click = ENTER, double-click = ESC) by synthesizing keyboard events.
- **[Building, Features and Releases](Building-Features-and-Releases)** — the Xtensa toolchain, the Cargo feature flags + `.bin` variants, the self-tests, and the CI/release pipeline.

## Apps

- **[Audio: Synth and Player](Audio-Synth-and-Player)** — the shared 16 kHz I²S pipeline, the wavetable Synthwave synth, and the WAV/MP3 Player.
- **[Game Boy Emulator](Game-Boy-Emulator)** — the vendored Peanut-GB / Walnut-CGB cores over FFI, ROM-from-SD streaming, and battery saves.
- **[Arcade Games](Arcade-Games)** — Snake, 2048, Tetris, Pong.
- **[REPL](REPL)** — the built-in tree-walking interpreter and its scripting language.
- **[Web UI](Web-UI)** — the smoltcp HTTP dashboard and SD-card file management.
- **[Utility Apps](Utility-Apps)** — File Browser, Notes, Stopwatch, System monitor, Settings, Charge.
- **[Misc Apps](Misc-Apps)** — Chip-8, Calculator, Converter, Dice, QR, the IR remote, Level, Steps, and USB HID Keyboard/Mouse.

## Security toolkit

- **[Hacking Suite Overview](Hacking-Suite-Overview)** — the toolkit's design, the radio stack, and the hard hardware constraints that shape every tool.
- **[WiFi Recon and Spam](WiFi-Recon-and-Spam)** — scanning, the deauth detector, wardriving, and beacon/probe/BLE spam.
- **[Evil Twin and Deauth](Evil-Twin-and-Deauth)** — the rogue-AP capture, and why raw deauth TX is blocked on this chip.
- **[WPA Cracking](WPA-Cracking)** — the WPA2-PSK crypto from first principles, the 4-way handshake, PMKID, and the hashcat `.22000` export.
- **[Compute Offload Server](Compute-Offload-Server)** — offloading the crack to a PC, signed with HMAC-SHA256.
- **[Camera Tools](Camera-Tools)** — the `/24` camera sweep, default-credential auditing, snapshots, and PTZ control.
- **[LAN Scan and Captive Portal](LAN-Scan-and-Captive-Portal)** — gateway port-scanning and the captive-portal credential demo.

## Reference

- **[Networking Internals](Networking-Internals)** — the hand-rolled networking shared by the apps: smoltcp, the HTTP client, Digest auth, and the DHCP/DNS servers.

---

> Echoputer is an educational embedded + security project. The security tools are for understanding how the attacks and defences work; each tool's page explains the defence as well as the technique.
