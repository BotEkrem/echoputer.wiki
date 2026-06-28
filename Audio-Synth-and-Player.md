# Audio: Synth and Player

Echoputer has a single, shared audio output pipeline that is driven at a fixed 16 kHz sample rate throughout the firmware's lifetime. Three different audio producers — the wavetable synthesiser, the audio player, and the Game Boy APU — all write interleaved 16-bit stereo PCM samples into the same I2S DMA ring. This page describes the hardware chain from CPU to speaker, then documents each producer in detail.

---

## Table of Contents

1. [The Shared Audio Pipeline](#the-shared-audio-pipeline)
   - [PCM and Digital Audio Basics](#pcm-and-digital-audio-basics)
   - [I2S Bus](#i2s-bus)
   - [ES8311 Codec](#es8311-codec)
   - [NS4150B Amplifier](#ns4150b-amplifier)
   - [DMA Ring Architecture](#dma-ring-architecture)
2. [Wavetable Synthesiser](#wavetable-synthesiser)
   - [Wavetable Synthesis Explained](#wavetable-synthesis-explained)
   - [Voice Model](#voice-model)
   - [Scale Quantisation](#scale-quantisation)
   - [Oscillator Waveforms](#oscillator-waveforms)
   - [Polyphony and Voice Stealing](#polyphony-and-voice-stealing)
   - [Amplitude Envelope](#amplitude-envelope)
   - [Mix and Output Scaling](#mix-and-output-scaling)
   - [LED Audio Visualisation](#led-audio-visualisation)
3. [Audio Player](#audio-player)
   - [File Location and Scanning](#file-location-and-scanning)
   - [Streaming Architecture](#streaming-architecture)
   - [WAV Decoding](#wav-decoding)
   - [MP3 Decoding via minimp3](#mp3-decoding-via-minimp3)
   - [Sample-Rate Conversion](#sample-rate-conversion)
   - [Output Ring and audio_fill](#output-ring-and-audio_fill)
   - [Playback Controls](#playback-controls)
   - [Memory Management](#memory-management)
4. [References](#references)

---

## The Shared Audio Pipeline

### PCM and Digital Audio Basics

[Pulse-Code Modulation (PCM)](https://en.wikipedia.org/wiki/Pulse-code_modulation) is the standard representation of audio in digital systems. An analogue audio waveform is sampled at a fixed rate (the _sample rate_) and each sample is quantised to an integer value. Echoputer uses **signed 16-bit PCM** (`i16`, range −32768 to +32767) at **16 000 samples per second (16 kHz)**. The Nyquist–Shannon sampling theorem requires a sample rate at least twice the highest reproducible frequency; 16 kHz therefore supports audio content up to 8 kHz — more than adequate for the onboard speaker, which cannot reproduce meaningful energy above roughly that limit.

Stereo PCM interleaves left-channel and right-channel samples: `[L₀, R₀, L₁, R₁, …]`. The ES8311 is a mono DAC, so both channels carry identical content; the stereo framing is required by the I2S protocol and the esp-hal driver.

> External reference: [Nyquist–Shannon sampling theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem)

### I2S Bus

[I2S (Inter-IC Sound)](https://en.wikipedia.org/wiki/I%C2%B2S) is a synchronous serial bus developed by Philips for carrying digital audio between ICs. The three relevant signals are:

| Signal | ESP32-S3 GPIO | Role |
|--------|---------------|------|
| BCLK (Bit Clock) | GPIO 41 | Clocks each individual data bit |
| WS (Word Select / LRCK) | GPIO 43 | Toggles at sample rate; low = left, high = right |
| DOUT (Data Out) | GPIO 42 | Serial PCM data, MSB-first |

The ESP32-S3's I2S0 peripheral is configured as bus master in `src/main.rs`:

```rust
let i2s = I2s::new(
    peripherals.I2S0,
    I2sConfig::new_tdm_philips()
        .with_sample_rate(Rate::from_hz(synth::SAMPLE_RATE))   // 16 000 Hz
        .with_data_format(DataFormat::Data16Channel16)          // 16-bit samples, 16-bit slot
        .with_channels(Channels::STEREO),
```

`new_tdm_philips()` selects the [Philips I2S protocol variant](https://www.nxp.com/docs/en/user-guide/UM10204.pdf) (the original I2S spec), where the WS line transitions one BCLK before the first data bit of each frame — as opposed to the left-justified or right-justified variants. `DataFormat::Data16Channel16` means each channel slot is exactly 16 bits wide, matching the `i16` PCM samples produced by all audio sources. At 16 kHz stereo with a 16-bit slot, the BCLK frequency is 16 000 × 2 × 16 = 512 kHz.

> Authoritative I2S specification: [NXP UM10204 — I2S bus specification](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)

### ES8311 Codec

The [ES8311](http://www.everest-semi.com/pdf/ES8311%20DS.pdf) is a low-power mono audio codec from Everest Semiconductor. It contains a 24-bit DAC, analogue output drive, clock management, and I2C control registers. The hardware address is `0x18` (7-bit, CE pin tied low; `src/hal/es8311.rs`, line 10).

Initialisation is eight I2C register writes, taken verbatim from M5Unified's `_speaker_enabled_cb_cardputer_adv` function:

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

The critical register is `0x01 = 0xB5`: this tells the ES8311's clock manager to derive its internal MCLK from the incoming BCLK pin rather than from a separate MCLK line. This is essential: without this setting the codec's internal clock generation does not start, and the DAC produces silence. The consequence for the firmware is that the I2S peripheral must **not** drive a separate MCLK signal, and there is no separate MCLK GPIO in the configuration.

Register `0x32 = 0xBF` sets the DAC digital volume to approximately 0 dB. The firmware's software volume control (the synth's `MASTER * vol/VOL_MAX` or the player's 0–100% integer scale) therefore operates in the digital domain before samples reach the DMA ring; the ES8311's hardware volume is not changed at runtime.

### NS4150B Amplifier

The ES8311 analogue output feeds a [NS4150B](https://www.nsiway.com.cn/product/detail/id/89) class-D audio power amplifier, which drives the onboard 8 Ω speaker directly. The NS4150B is a filterless class-D design that uses PWM to drive the speaker; it accepts a differential or single-ended analogue input. No firmware involvement is required beyond the ES8311 producing a valid analogue signal.

### DMA Ring Architecture

The I2S peripheral is driven by the ESP32-S3's DMA engine through a **circular DMA buffer** managed by esp-hal. The buffer (`tx_buffer`) is allocated as a static `[u8]` and wired into a `write_dma_circular` transfer at startup. The main loop queries the transfer's `available()` method each iteration and pushes one 1024-byte audio chunk (256 stereo frames) when space permits:

```
CHUNK_FRAMES = 256
chunk_bytes  = 256 × 2 channels × 2 bytes/sample = 1024 bytes
```

The `samples: [i16; CHUNK_FRAMES * 2]` scratch array (512 elements, 1024 bytes) in the main loop is filled by exactly one of three audio producers, in priority order:

```
if emulator is active → emu::audio_fill(&mut samples)
else if player is in playback state → player.audio_fill(&mut samples)
else → synth.fill_stereo(&mut samples)
```

The filled `samples` slice is cast to `&[u8]` and pushed into the DMA ring with `tx.push(raw)`. At 16 kHz stereo 16-bit, the real-time budget is 16 000 × 2 × 2 = 64 000 bytes/second. The firmware logs pushed bytes vs. that target via the `audiodiag` feature flag to detect underruns.

If the DMA transfer wedges (fully drained and `available()`/`push()` permanently returns `Late`), the transfer is dropped and recreated — a recovery mechanism to ensure the shared I2S path survives a pathological scheduling stall.

---

## Wavetable Synthesiser

Source files: `src/apps/synth.rs`, `src/apps/scales.rs`

The synthesiser is the default audio producer when no other app claims the pipeline. Pressing any key on the Cardputer's keyboard triggers a note, with pitch determined by the key's position and the selected musical mode. Up to 12 notes can ring out simultaneously.

### Wavetable Synthesis Explained

[Wavetable synthesis](https://en.wikipedia.org/wiki/Wavetable_synthesis) stores one or more complete cycles of a waveform in a table. To produce a tone at frequency _f_, the playback reads through the table at a rate of _f_ samples per second. If the table has _N_ entries and the output sample rate is _Fs_, the per-sample phase increment is:

```
increment = f / Fs
```

The table index for output sample _n_ is `(n × increment) mod N`, implemented as a fractional phase that wraps at 1.0. No trigonometric computation is required per sample — only a table lookup and an addition.

The sine wavetable in Echoputer has `TABLE_LEN = 1024` entries. It is computed once at `Synth::new()` using `libm::sinf` (the `libm` crate provides IEEE 754 math for `no_std`):

```rust
const TABLE_LEN: usize = 1024;
let ph = (i as f32) / (TABLE_LEN as f32);
sine[i] = libm::sinf(ph * core::f32::consts::TAU);
```

The ESP32-S3's Xtensa LX7 cores include a **single-precision FPU**, so all synthesis arithmetic (`f32` multiply, add, sine lookup) executes in hardware at full speed without software floating-point emulation. This is why the synth is written entirely in `f32`.

> Further reading: [Wavetable synthesis — Wikipedia](https://en.wikipedia.org/wiki/Wavetable_synthesis)

### Voice Model

A `Voice` struct tracks the state of one sounding note:

```rust
struct Voice {
    active: bool,
    in_attack: bool,
    phase: f32,    // 0.0..1.0 — position in the wavetable for the fundamental
    inc: f32,      // phase increment per sample = freq / 16000
    phase5: f32,   // same for the stacked fifth (Rock mode)
    inc5: f32,
    fifth: bool,   // whether the power-chord fifth is enabled
    env: f32,      // current amplitude envelope value
    atk_inc: f32,  // envelope increment per sample during attack
    decay: f32,    // per-sample multiplicative decay coefficient
    timbre: Timbre,
}
```

The `inc` field directly encodes the pitch: for a note at frequency `f` Hz, `inc = f / 16000.0`. The `phase5` / `inc5` fields carry a simultaneously-sounding note at the [perfect fifth](https://en.wikipedia.org/wiki/Perfect_fifth), whose frequency ratio is 2^(7/12) ≈ 1.4983. This ratio is stored as the constant `FIFTH_RATIO = 1.498_307`.

### Scale Quantisation

Rather than assigning arbitrary pitches to keyboard positions, Echoputer maps every key to a note drawn from a fixed musical scale. This means that any combination of keys pressed simultaneously produces a consonant result — no dissonance, no wrong notes.

The keyboard is laid out as a pitch grid: columns increase pitch left-to-right, rows increase pitch bottom-to-top (lower rows = higher degree index = higher notes). The degree index fed to `scales::scale_note_midi` determines the MIDI note:

```rust
pub fn scale_note_midi(mode: Mode, root: u8, degree: usize) -> u8 {
    let iv = mode.intervals();
    let octave = (degree / iv.len()) as u16;
    let semis = root as u16 + octave * 12 + iv[degree % iv.len()] as u16;
    semis.min(127) as u8
}
```

The MIDI note number is then converted to frequency via the standard equal-temperament formula:

```
freq = 440 × 2^((midi - 69) / 12)
```

implemented in `midi_to_freq`:

```rust
pub fn midi_to_freq(midi: u8) -> f32 {
    libm::powf(2.0, (midi as f32 - 69.0) / 12.0) * 440.0
}
```

Where A4 = MIDI 69 = 440 Hz is the reference ([ISO 16:1975 / concert pitch A](https://en.wikipedia.org/wiki/A440_(pitch_standard))).

Three modes are available, cycled with the G0 button:

| Mode | `Mode` variant | Scale intervals (semitones) | Timbre | Decay |
|------|---------------|----------------------------|--------|-------|
| MAJOR | `MajorPenta` | 0, 2, 4, 7, 9 | Sine | 0.55 s |
| MINOR | `MinorPenta` | 0, 3, 5, 7, 10 | Triangle | 0.70 s |
| ROCK | `Rock` | 0, 3, 5, **6**, 7, 10 | Sawtooth + fifth | 1.10 s |

Major and minor pentatonic are the standard five-note subsets of the Western diatonic scale. Rock mode extends the minor pentatonic with the [blue note](https://en.wikipedia.org/wiki/Blue_note) at semitone 6 (the diminished fifth / tritone), giving the classic six-note blues/rock "box" pattern.

> Pentatonic scale theory: [Pentatonic scale — Wikipedia](https://en.wikipedia.org/wiki/Pentatonic_scale)
> Equal temperament: [Equal temperament — Wikipedia](https://en.wikipedia.org/wiki/Equal_temperament)

### Oscillator Waveforms

The `osc` function selects one of three waveform shapes per timbre:

```rust
fn osc(t: Timbre, phase: f32, sine: &[f32; TABLE_LEN]) -> f32 {
    match t {
        Timbre::Sine =>
            sine[((phase * TABLE_LEN as f32) as usize) & TABLE_MASK],
        Timbre::Triangle =>
            if phase < 0.5 { 4.0 * phase - 1.0 } else { 3.0 - 4.0 * phase },
        Timbre::RockSaw =>
            (2.0 * phase - 1.0 /* sawtooth */ * 3.2).clamp(-1.0, 1.0),
    }
}
```

- **Sine** — table lookup; spectrally pure (only the fundamental). Used for Major Pentatonic.
- **Triangle** — computed analytically as a piecewise linear function; contains only odd harmonics falling off as 1/n². Mellower than a square wave. Used for Minor Pentatonic.
- **RockSaw** — a sawtooth wave (`2×phase − 1`) multiplied by 3.2 and hard-clipped at ±1.0. Hard clipping is a form of waveshaping distortion that adds rich harmonic content analogous to guitar overdrive; the 3.2 gain pushes most of the wave into saturation. Used for Rock mode.

> Waveform and harmonic content: [Sawtooth wave — Wikipedia](https://en.wikipedia.org/wiki/Sawtooth_wave), [Triangle wave — Wikipedia](https://en.wikipedia.org/wiki/Triangle_wave), [Waveshaping — Wikipedia](https://en.wikipedia.org/wiki/Waveshaping)

### Polyphony and Voice Stealing

`VOICES = 12` `Voice` structs are held in a fixed array. When `trigger` is called for a new note, `alloc_voice` first searches for an inactive slot:

```rust
for (i, v) in self.voices.iter().enumerate() {
    if !v.active { return i; }
    if v.env < min_env { min_env = v.env; quietest = i; }
}
```

If all 12 slots are active, the voice with the smallest envelope value (`env`) is stolen — the quietest, least perceptible note is replaced. This is the standard _voice stealing_ heuristic used in digital synthesisers and MIDI implementations.

### Amplitude Envelope

Each voice uses a two-stage attack/decay envelope, a simplified form of the classic [ADSR envelope](https://en.wikipedia.org/wiki/ADSR_envelope):

**Attack phase** (`in_attack = true`): `env` rises linearly from 0 to 1 at `atk_inc` per sample. With `ATTACK_SECS = 0.004` and `SAMPLE_RATE = 16 000`:

```
atk_inc = 1.0 / (0.004 × 16000) = 1.0 / 64 ≈ 0.015625
```

The attack completes in 64 samples (4 ms), giving the note an audible click-free onset.

**Decay phase**: `env` is multiplied by `decay` each sample. The decay coefficient is computed via the exponential formula:

```rust
v.decay = libm::expf(-1.0 / (mode.decay_secs() * SR));
```

This produces a time constant equal to `decay_secs`: after that many seconds the envelope has fallen to 1/e ≈ 36.8% of its peak. The voice is silenced when `env < ENV_CUTOFF = 0.0009`.

This is an exact per-sample implementation of a [one-pole IIR lowpass filter](https://en.wikipedia.org/wiki/Low-pass_filter#Simple_infinite_impulse_response_filter) applied to a unit step — the standard technique for exponential envelope generation in digital synthesis.

### Mix and Output Scaling

`fill_stereo` renders 256 stereo frames per call:

```rust
for f in 0..frames {
    let mut mix = 0.0f32;
    for v in self.voices.iter_mut() {
        mix += v.render(&self.sine);
    }
    mix *= MASTER * (self.vol as f32 / VOL_MAX as f32);
    let s = mix.clamp(-1.0, 1.0);
    let val = (s * 30_000.0) as i16;
    out[2 * f] = val;
    out[2 * f + 1] = val;
}
```

`MASTER = 0.30` limits the aggregate gain so the sum of 12 full-amplitude voices cannot exceed ±1.0 without the explicit clamp. The user volume `vol` (0–10) scales the output linearly from silence to `MASTER`. The float sample is scaled to 30 000 (slightly below i16::MAX = 32 767) and cast to `i16` — a small headroom margin against clipping from transients. Both stereo slots receive the same mono value.

After each frame block, the smoothed VU level is updated:

```rust
self.level += (peak - self.level) * 0.30;
```

This is a single-pole lowpass filter (IIR, coefficient 0.30) tracking the peak amplitude of each 256-frame block. The `level()` accessor exposes it to the rest of the firmware.

### LED Audio Visualisation

The onboard WS2812 RGB LED on GPIO21 is animated in the main loop's 25 Hz tick:

```rust
led_phase += 0.18;      // ~0.7 Hz breathing cycle (0.18 rad/iteration × 25 Hz)
let (r, g, b) = ws2812::accent_wave(
    theme::accent(),      // per-mode colour
    synth.level(),        // 0.0..~1.0 audio level
    led_phase,            // slow sinusoidal phase
    led_user,             // user brightness 0.0..1.0
);
```

Inside `accent_wave` (`src/hal/ws2812.rs`):

```rust
let wave = 0.5 + 0.5 * libm::sinf(phase);          // 0..1 smooth breathe
let bright = (0.30 + 0.45 * wave + level * 0.5)
                 .min(1.0) * MAX_BRIGHT * user;
```

The LED therefore has three contributions to its brightness:
1. A constant floor of 0.30 (always visible when on)
2. A slow sinusoidal breathing wave oscillating ±0.225
3. A linear add from the audio level (up to +0.5 at full volume)

`MAX_BRIGHT = 0.5` caps the peak to avoid eye strain from the close-proximity LED. The hue is taken from the current theme accent colour (`theme::accent()`), which changes with the synthesiser mode. WS2812 data is encoded by hand into RMT pulse codes (`encode(r, g, b)`) because no compatible smart-LED crate exists for esp-hal 1.1.1. The WS2812 protocol uses [GRB channel order](https://cdn-shop.adafruit.com/datasheets/WS2812.pdf), with `T0H ≈ 0.35 µs / T1H ≈ 0.70 µs` timed from the 80 MHz RMT clock at divider 1 (1 tick = 12.5 ns).

When the display backlight is dimmed below brightness level 10, the LED is forced off entirely. This is because the WS2812 and the LCD backlight share a power rail, and at low backlight PWM frequencies (near the LED's ~400 Hz photon response) the rail fluctuation causes visible LED flicker.

---

## Audio Player

Source files: `src/apps/player/mod.rs`, `src/apps/player/wav.rs`, `src/apps/player/resample.rs`, `src/apps/player/mp3.rs`

The Player app plays `.wav` and (with `--features player`) `.mp3` files from an SD card directory, streaming them through the same I2S pipeline as the synthesiser. All formats are resampled to the fixed 16 kHz output rate so the I2S clock configuration never changes.

### File Location and Scanning

The player scans `SD:/ECHO/MUSIC/` at startup. Up to `MAX_TRACKS = 48` entries are read. Each entry keeps two representations: an 8.3 FAT short filename (`short`, up to 13 bytes) used to open the file via the `embedded-sdmmc` raw API, and a long filename (`disp`, up to 40 bytes) displayed in the UI. Only `.wav` and (with the feature) `.mp3` extensions are accepted; directories and other extensions are silently skipped.

### Streaming Architecture

The Player uses a producer-consumer ring buffer architecture, matching the Game Boy emulator:

- **Producer** (`pump`, called every main-loop iteration while playing): reads from the SD card, decodes/parses one chunk, resamples to 16 kHz, and writes stereo `i16` pairs into `oring` (the output ring).
- **Consumer** (`audio_fill`, called when the I2S DMA buffer has room): drains pairs from `oring` into the 256-frame `samples` buffer, scaling by the user volume.

Both run in the single-threaded main loop and never overlap, so no synchronisation primitives are needed; plain wrapping indices (`ohead` / `otail`) are sufficient.

The ring (`oring`) holds `ORING_CAP = 8192` `i16` values = 4096 stereo frames = 256 ms at 16 kHz. The I2S DMA buffer adds a further ~0.5 s of slack, so small SD-read latency spikes do not cause audible underruns.

`pump` iterates up to 6 times per main-loop iteration, each time decoding one unit (one 2048-byte WAV chunk or one MP3 frame) if the ring has enough free space for the resampled output. The ring-space gate is:
- For WAV: `1024` output frames of headroom (the read is capped proportionally by the resampler's rate ratio)
- For MP3: `2400` output frames (one MP3 frame at sub-16 kHz can upsample to up to 2304 output frames)

### WAV Decoding

The WAV decoder is pure Rust, with no external dependencies. The [RIFF/WAVE](https://en.wikipedia.org/wiki/WAV) container is a Microsoft variant of the [RIFF](https://www.mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/WAVE.html) format. The file header structure parsed by `wav::parse` is:

```
Offset  Size  Content
0       4     "RIFF" literal
4       4     File size - 8 (LE u32)
8       4     "WAVE" literal
12      ...   Chunks (4-byte id + 4-byte LE size + data, size padded to even)
```

The parser walks RIFF chunks looking for `fmt ` (format) and `data` (PCM payload):

```
"fmt " chunk layout (16+ bytes):
  [0..2]   audio_format  — must be 1 (PCM; WAVE_FORMAT_PCM)
  [2..4]   num_channels  — 1 or 2
  [4..8]   sample_rate   — e.g. 44100
  [8..12]  byte_rate     — sample_rate × block_align
  [12..14] block_align   — channels × bits/8
  [14..16] bits_per_sample — 8 or 16
```

The firmware accepts: `audio_format == 1` (uncompressed PCM), 8-bit or 16-bit, mono or stereo. Other formats return `Err("not PCM")` or `Err("unsup format")`.

The `wav::convert` function converts the raw byte buffer from the SD read into stereo `i16` frames, handling all four format combinations:

| bits | channels | Conversion |
|------|----------|------------|
| 16 | 2 | Read two LE i16s directly |
| 16 | 1 | Read one LE i16, duplicate to both channels |
| 8  | 2 | Read two u8s, subtract 128, left-shift 8 (unsigned PCM → signed, scale to 16-bit) |
| 8  | 1 | Read one u8, same conversion, duplicate |

The 8-bit to 16-bit conversion subtracts 128 (because [8-bit WAV uses unsigned PCM](https://en.wikipedia.org/wiki/WAV#Format_chunk) where the mid-point is 128, unlike 16-bit which is signed) then shifts left by 8 bits to use the full 16-bit range.

> RIFF/WAVE format specification: [McGill University WAVE format](https://www.mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/WAVE.html)

Seek (Left/Right arrow keys, `SEEK_STEP = 10` seconds per press) is implemented by computing the byte offset as `sec × sample_rate × block_align`, aligning it to a frame boundary, and seeking the file handle with `vm.file_seek_from_start`.

### MP3 Decoding via minimp3

MP3 support requires `--features player`. The feature gates compilation of `vendor/minimp3/wrapper.c` in `build.rs`:

```sh
xtensa-esp32s3-elf-gcc -mlongcalls -ffunction-sections -ffreestanding \
    -fno-builtin -O3 -c vendor/minimp3/wrapper.c -o ...
```

[minimp3](https://github.com/lieff/minimp3) is a public-domain (CC0), single-header C library implementing a zero-malloc, STDIO-free frame-by-frame [MPEG-1/2 Layer III](https://en.wikipedia.org/wiki/MP3) decoder. Its API is:

```c
int mp3_decode(
    const uint8_t *input, int in_len,
    int16_t *out,
    int *channels, int *hz, int *frame_bytes, int *bitrate_kbps
) -> samples_per_channel
```

One call decodes exactly one MP3 frame (up to 1152 samples per channel at 44.1 kHz, the standard [MPEG-1 Layer III frame size](https://id3.org/mp3Frame)), consuming `frame_bytes` of input and returning interleaved stereo or mono `i16` PCM.

The `Mp3` struct maintains a **16 KB sliding input window** (`IN_CAP = 16 * 1024`). When the window drops below `REFILL_BELOW = 4096` bytes, it reads more data from the SD card. Decoded bytes are slid off the front with `copy_within`:

```rust
buf.copy_within(consumed..self.in_len, 0);
self.in_len -= consumed;
```

This is a standard streaming approach: maintain enough lookahead for minimp3 to reliably detect frame sync headers (the minimp3 README suggests ~10 frames / ~16 KB).

**ID3v2 tags** are skipped at `Mp3::start`: the first 10 bytes are checked for the `ID3` magic, and if found, the 28-bit [syncsafe integer](https://id3.org/id3v2.4.0-structure) tag size is decoded to skip past album art and metadata before the first MP3 frame:

```rust
let sz = ((h[6] & 0x7f) as u32) << 21
       | ((h[7] & 0x7f) as u32) << 14
       | ((h[8] & 0x7f) as u32) << 7
       | (h[9] & 0x7f) as u32;
```

The `mp3dec_t` decoder state (~6.7 KB) and the per-frame scratch buffer (~16 KB, a stack-heavy structure that was patched from a local variable to `static` to avoid overflowing the bare-metal task stack) are heap-allocated only while a track plays. They are bound to the C core via:

```rust
extern "C" {
    fn mp3_set_buffers(dec: *mut u8, scratch: *mut u8);
}
```

MP3 seek is approximate: for CBR (constant bitrate) content, the byte offset for a target second is estimated as `sec × bitrate_kbps × 125` (1000/8 = 125 bytes per kbit), and the decoder is re-synced from that position.

> MP3 format: [ISO/IEC 11172-3:1993 (MPEG-1 Audio)](https://www.iso.org/standard/22412.html), [ID3v2.4.0 structure](https://id3.org/id3v2.4.0-structure)

### Sample-Rate Conversion

Every audio source — 8 kHz, 22050 Hz, 44100 Hz, or any other WAV rate; whatever rate an MP3 header declares — must be converted to the firmware's fixed **16 000 Hz** output rate. This is done in `src/apps/player/resample.rs` using **linear interpolation**.

[Linear interpolation resampling](https://en.wikipedia.org/wiki/Sample-rate_conversion) works by treating consecutive source samples as defining a straight line, then evaluating that line at output sample positions. The `Resampler` struct:

```rust
pub struct Resampler {
    step: f32,        // source frames per output frame = src_rate / 16000
    pos: f32,         // fractional position of next output sample within [prev, cur]
    prev_l: f32,
    prev_r: f32,
    have_prev: bool,
}
```

`set_rate(src_rate)` computes `step = src_rate / 16000.0`. For a 44100 Hz source, `step ≈ 2.756` (downsampling: each output frame consumes ~2.756 source frames). For an 8000 Hz source, `step = 0.5` (upsampling: each source frame produces 2 output frames).

`feed(l, r, push)` is called once per source frame:

```rust
while self.pos < 1.0 {
    let t = self.pos;
    let ol = self.prev_l + (cl - self.prev_l) * t;   // lerp
    let or = self.prev_r + (cr - self.prev_r) * t;
    let _ = push(ol as i16, or as i16);
    self.pos += self.step;
}
self.pos -= 1.0;
self.prev_l = cl; self.prev_r = cr;
```

While `pos < 1.0`, the output sample at fractional position `t` within the `[prev, current]` source frame interval is emitted. After the source frame is fully consumed, `pos` is reduced by 1.0 (the span of one source frame) and `prev` is updated. The interpolation phase carries across calls so that arbitrary-sized source chunks stream continuously without phase discontinuities.

Linear interpolation is the simplest form of sample-rate conversion; it introduces a small amount of high-frequency rolloff (an inherent lowpass effect of the linear interpolator's sinc response) but is computationally negligible for the LX7 FPU and perceptually transparent at the onboard speaker's bandwidth.

> Sample-rate conversion: [Sample-rate conversion — Wikipedia](https://en.wikipedia.org/wiki/Sample-rate_conversion)

After resampling, the rate is updated when the MP3 header reveals the stream's actual sample rate (which can change between tracks or even within a VBR stream):

```rust
if self.cur_rate != self.mp3.hz && self.mp3.hz != 0 {
    self.cur_rate = self.mp3.hz;
    self.resampler.set_rate(self.mp3.hz);
}
```

On seek or track change, `resampler.reset()` clears the carried `pos` and `prev` state so no interpolation artefacts cross the seek boundary.

### Output Ring and audio_fill

`audio_fill` is the consumer of the output ring. It is called by the main loop in place of `synth.fill_stereo` when the player is in the `Playing` state:

```rust
pub fn audio_fill(&mut self, out: &mut [i16]) {
    let vol = self.volume as i32;   // 0..100
    // drain the ring
    out[i]     = (oring[tail] as i32 * vol / 100) as i16;
    out[i + 1] = (oring[t1]   as i32 * vol / 100) as i16;
    tail = (tail + 2) % ORING_CAP;
}
```

Volume scaling is integer arithmetic: multiply by `vol` (0–100), divide by 100. When paused or when the ring is empty (underrun), the output buffer is zeroed — silence rather than stale or undefined samples.

### Playback Controls

| Key | Action |
|-----|--------|
| Enter | Play / Pause toggle |
| Left arrow | Seek backward 10 seconds |
| Right arrow | Seek forward 10 seconds |
| Up arrow | Volume +10% |
| Down arrow | Volume −10% |
| `[` (row 1, col 11) | Previous track |
| `]` (row 1, col 12) | Next track |
| Backspace | Stop and return to track list |

Auto-advance occurs at end-of-file: `pump` detects that the decoder returned no more data and calls `advance`, which opens the next track in the list without interrupting the DMA ring (it continues draining the already-buffered ~256 ms of audio). If the list is exhausted, playback stops.

The progress display (`draw_playing`) repaints once per second when `pos_secs` changes:

- **WAV position**: `read_pos / (sample_rate × block_align)` (exact byte accounting)
- **MP3 position**: `bytes_done / (bitrate_kbps × 125)` (CBR estimate; VBR may drift)

### Memory Management

All large decode buffers are heap-allocated _only while playing_ and freed on stop, so they coexist with the WiFi/BLE radio heap that `esp-radio` uses. The allocations are done via `try_box`, a fallible helper that uses `Vec::try_reserve_exact` instead of panicking on OOM:

```rust
fn try_box<T: Clone + Default>(n: usize) -> Option<Box<[T]>> {
    let mut v = Vec::<T>::new();
    v.try_reserve_exact(n).ok()?;
    v.resize(n, T::default());
    Some(v.into_boxed_slice())
}
```

If allocation fails (e.g. after a WiFi scan which leaves `esp-radio` holding fragmented heap), `open_session` returns `Err("low memory")` and the UI shows a message prompting the user to press Enter to reboot (which resets the heap). The buffers and their approximate sizes:

| Buffer | Type | Size |
|--------|------|------|
| `oring` | `Box<[i16]>`, 8192 elements | 16 KB |
| `pcm` (MP3 only) | `Box<[i16]>`, 2304 elements | ~4.6 KB |
| `inbuf` (MP3 only) | `Box<[u8]>`, 16 384 bytes | 16 KB |
| `dec_buf` (MP3 only) | `Box<[u32]>`, ~6.7 KB aligned | ~6.7 KB |
| `scratch_buf` (MP3 only) | `Box<[u32]>`, ~16 KB aligned | ~16 KB |

Total MP3 session overhead: ~59 KB. WAV sessions require only the 16 KB ring.

---

## References

- [NXP UM10204 — I2S bus specification (PDF)](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [Pulse-Code Modulation — Wikipedia](https://en.wikipedia.org/wiki/Pulse-code_modulation)
- [Nyquist–Shannon sampling theorem — Wikipedia](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem)
- [I²S bus — Wikipedia](https://en.wikipedia.org/wiki/I%C2%B2S)
- [ES8311 datasheet — Everest Semiconductor](http://www.everest-semi.com/pdf/ES8311%20DS.pdf)
- [NS4150B datasheet — NSIWay](https://www.nsiway.com.cn/product/detail/id/89)
- [WS2812 datasheet — WorldSemi (Adafruit mirror)](https://cdn-shop.adafruit.com/datasheets/WS2812.pdf)
- [Wavetable synthesis — Wikipedia](https://en.wikipedia.org/wiki/Wavetable_synthesis)
- [ADSR envelope — Wikipedia](https://en.wikipedia.org/wiki/ADSR_envelope)
- [Equal temperament — Wikipedia](https://en.wikipedia.org/wiki/Equal_temperament)
- [A440 concert pitch standard — Wikipedia](https://en.wikipedia.org/wiki/A440_(pitch_standard))
- [Pentatonic scale — Wikipedia](https://en.wikipedia.org/wiki/Pentatonic_scale)
- [Blue note — Wikipedia](https://en.wikipedia.org/wiki/Blue_note)
- [Perfect fifth — Wikipedia](https://en.wikipedia.org/wiki/Perfect_fifth)
- [Sawtooth wave — Wikipedia](https://en.wikipedia.org/wiki/Sawtooth_wave)
- [Triangle wave — Wikipedia](https://en.wikipedia.org/wiki/Triangle_wave)
- [Waveshaping — Wikipedia](https://en.wikipedia.org/wiki/Waveshaping)
- [Low-pass filter (IIR) — Wikipedia](https://en.wikipedia.org/wiki/Low-pass_filter#Simple_infinite_impulse_response_filter)
- [RIFF/WAV format — McGill University](https://www.mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/WAVE.html)
- [WAV file format — Wikipedia](https://en.wikipedia.org/wiki/WAV)
- [Sample-rate conversion — Wikipedia](https://en.wikipedia.org/wiki/Sample-rate_conversion)
- [MP3 (MPEG-1 Audio Layer III) — Wikipedia](https://en.wikipedia.org/wiki/MP3)
- [ISO/IEC 11172-3:1993 — MPEG-1 Audio standard](https://www.iso.org/standard/22412.html)
- [ID3v2.4.0 structure specification](https://id3.org/id3v2.4.0-structure)
- [minimp3 — GitHub (lieff)](https://github.com/lieff/minimp3)
