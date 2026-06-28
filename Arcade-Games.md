# Arcade Games

The Echoputer firmware ships four classic arcade games — Snake, 2048, Tetris, and Pong — all living under `src/apps/games/`. A common sub-launcher (`mod.rs`) groups them and presents a navigable list to the user. Each game is a self-contained Rust module that implements the same four-method interface. None of them require heap allocation, floating-point libraries (except Pong, which uses the hardware FPU), or external crates: pseudo-randomness comes from a shared linear-congruential generator (LCG) written inline, and all text formatting is done with small stack-allocated byte buffers rather than `format!`.

---

## The Games Sub-Launcher (`src/apps/games/mod.rs`)

When the home menu selects "Games", the firmware calls `Games::enter()`, which sets `active = None` and draws a vertical list. Navigation is handled by `on_key`, which is called by the main event loop on every keyboard scan.

### State Machine

```rust
pub struct Games {
    sel: usize,
    active: Option<usize>, // None = list visible; Some(i) = game i is running
    snake: Snake,
    g2048: G2048,
    tetris: Tetris,
    pong: Pong,
}
```

`active` is the entire switch:

| `active` | Behaviour |
|---|---|
| `None` | Arrow keys move the list cursor; Enter launches |
| `Some(0)` | All keys and ticks are forwarded to `Snake` |
| `Some(1)` | Forwarded to `G2048` |
| `Some(2)` | Forwarded to `Tetris` |
| `Some(3)` | Forwarded to `Pong` |

All four game instances live inside `Games` for the lifetime of the firmware; they are only instantiated once with `Games::new()`. This avoids re-initialisation overhead and lets a half-played game survive when the user navigates away and back.

### Launch and Back Navigation

Pressing Enter with `active = None` calls `launch(sel, d)`, which calls the chosen game's `enter()` method to reset it and paint its first frame. The G0/Backspace key is handled by `Games::back()`:

- If a game is active: sets `active = None`, redraws the list, returns `true` (consumed).
- If already at the list: returns `false`, signalling the caller (the home menu) to pop up one level.

### Game Boy Entry Point

When the `emu` feature is compiled in, `GAMES` gains a fifth entry "Game Boy". Selecting it makes `on_key` return `true` — a signal to the parent that it should hand off to the emulator. The emulator requires access to the SD volume and handles its own screen lifecycle, so it cannot be driven through the same `enter`/`on_key`/`tick` interface; the boolean return is the hand-off signal. See [[Game Boy Emulator]] for details.

### The `tick` Dispatch

The main event loop calls `Games::tick()` on every iteration. This unconditionally forwards to the active game's `tick()`:

```rust
pub fn tick<D: DrawTarget<Color = Rgb565>>(&mut self, d: &mut D) -> bool {
    match self.active {
        Some(0) => self.snake.tick(d),
        Some(1) => self.g2048.tick(d),
        Some(2) => self.tetris.tick(d),
        Some(3) => self.pong.tick(d),
        _ => false,
    }
}
```

A return value of `true` indicates the framebuffer changed this tick (the main loop uses this to throttle unnecessary work). Games that are not time-driven (2048) always return `false` from `tick`.

### Shared Keyboard Model

Across the whole firmware, keys are decoded from the Cardputer's keyboard matrix into `(row, col): (u8, u8)` pairs at the HAL layer. The games module uses four named constants imported from the crate root:

| Constant | Key |
|---|---|
| `K_UP` | Up arrow |
| `K_DOWN` | Down arrow |
| `K_LEFT` | Left arrow |
| `K_RIGHT` | Right arrow |
| `K_ENTER` | Enter/OK |

All four games match on these constants in `on_key`. The Cardputer ADV does not have a dedicated joystick; the arrow cluster on the keyboard serves as the directional input. See [[Hardware and Pinout]] for matrix layout details.

### Rendering Model

All games draw into the same `embedded-graphics` [`DrawTarget`](https://docs.rs/embedded-graphics/latest/embedded_graphics/draw_target/trait.DrawTarget.html), which the HAL binds to the ST7789 LCD via DMA. No game maintains a second framebuffer or dirty-region tracker; they write pixels directly. The shared `theme` module (`src/theme.rs`) provides the coordinate system:

- Display: 240 × 135 px, RGB565.
- Top bar: rows 0–17 px (title text, battery indicator, per-game score if needed).
- Play area: rows 20–122 px (just below the top bar divider at y = 17).
- Hint line: y ≈ 123 px (bottom status/key hint).

---

## Snake (`src/apps/games/snake.rs`)

### Background

Snake is one of the oldest video-game archetypes, tracing to [Blockade](https://en.wikipedia.org/wiki/Blockade_(video_game)) (Gremlin, 1976) and popularised globally by the 1998 Nokia 6110 implementation. The player steers a growing line that must not collide with walls or itself. The game is a canonical example of a [deque](https://en.wikipedia.org/wiki/Double-ended_queue)-based simulation, though many implementations, including this one, use a fixed-size ring array for the body.

### Grid Geometry

```
CELL   = 6 px   (each cell is a 6×6 px square, painted as 5×5 with a 1 px gap)
COLS   = 240 / 6 = 40
ROWS   = (123 - 20) / 6 = 17
MAX_LEN = COLS × ROWS = 680 cells
```

The board occupies `y = [20, 122)`, leaving the top bar free for the score.

### State

```rust
pub struct Snake {
    body: [Cell; MAX_LEN],  // head-first; body[0] is the head
    len: usize,
    dir: Dir,               // current heading (applied at the step boundary)
    next_dir: Dir,          // latched from the last key press
    food: Cell,
    score: u16,
    over: bool,
    rng: u32,               // LCG state
    last_step: Instant,     // timestamp of the last grid advance
}
```

`Cell` is `(u8, u8)` — `(col, row)`. The body is stored head-first in a flat array of length `MAX_LEN = 680`. On each step, the entire body is shifted one slot right via `copy_within`, and a new head is prepended at index 0. When the snake is not eating, the old tail cell is explicitly cleared before the shift so pixel erasure tracks the body exactly.

### Movement and Steering

The direction is _latched_: `on_key` writes to `next_dir`, and `tick` applies `next_dir` to `dir` at the start of each step. This prevents a common bug where two arrow keys pressed within a single step interval would let the player fold the snake back onto its own neck. The `Dir::opposite()` method enforces the constraint:

```rust
fn opposite(self, other: Dir) -> bool {
    matches!(
        (self, other),
        (Dir::Up, Dir::Down) | (Dir::Down, Dir::Up) |
        (Dir::Left, Dir::Right) | (Dir::Right, Dir::Left)
    )
}
```

Any input that would be a direct reversal of the _current_ heading (not `next_dir`) is silently dropped.

### Timing and Speed Progression

The step interval starts at 150 ms and decreases by 4 ms per food item eaten, floored at 70 ms:

```rust
fn step_ms(&self) -> u64 {
    STEP_START_MS.saturating_sub(self.score as u64 * 4).max(STEP_FLOOR_MS)
}
```

At score 20 the interval reaches 70 ms (≈14 steps/second). `tick` checks `Instant::elapsed()` against this value and returns immediately if the deadline has not yet passed, avoiding any redraw.

### Collision Detection

After computing the candidate new head `(nx, ny)`:

1. **Wall check**: if `nx < 0 || ny < 0 || nx >= COLS || ny >= ROWS` → game over.
2. **Self check**: scan `body[0..len]`. The tail (`body[len-1]`) is exempt when _not_ eating, because it will be vacated this same step. The condition is:

```rust
let hits_self = self.body[..self.len]
    .iter()
    .enumerate()
    .any(|(i, &b)| b == new_head && !(i == self.len - 1 && !ate));
```

This correctly handles the edge case where the new head lands on the current tail cell while the snake is not growing.

### Food Placement and the LCG

Food is placed with `place_food()`: the LCG picks a random starting index in `[0, COLS*ROWS)`, then scans forward from that index until an unoccupied cell is found. This guarantees termination (a fully occupied board is a win by definition) while avoiding clustering.

The LCG is [Numerical Recipes](https://en.wikipedia.org/wiki/Linear_congruential_generator) parameters:

```
state = state × 1_664_525 + 1_013_904_223   (mod 2³²)
```

The seed `0x1357_9BDF` is fixed at compile time, but the generator is advanced on _every_ `tick` and on _every_ `on_key` call (even when no direction key was pressed), so the effective seed at food-placement time depends on the elapsed real time and the user's key timing — making the outcome effectively unpredictable in practice.

### Rendering

The board is not cleared on every step. Instead:

- **Normal move**: `clear_cell(tail)` then `draw_cell(new_head, accent)`.
- **Eating**: `draw_cell(new_head, accent)`, then `draw_cell(new_food, FOOD)` and a score redraw. No cell is erased.
- **Game-over**: a full-board paint is only done at `enter()` (fresh game) and on game-over. The game-over overlay is a centred card drawn with `theme::card()`.

The food colour is a fixed `Rgb565::new(31, 10, 6)` — a warm red — distinct from both the per-app accent (used for the snake body) and the neutral background.

---

## 2048 (`src/apps/games/g2048.rs`)

### Background

2048 was designed by [Gabriele Cirulli](https://en.wikipedia.org/wiki/2048_(video_game)) and released in March 2014 as an open-source web game. It is itself inspired by Threes (Asher Vollmer, 2014). The core mechanic — sliding tiles on a 4×4 grid so equal neighbours merge into their sum — can be fully specified in about twenty lines of code, making it popular in constrained environments. The theoretical maximum reachable tile is 131,072, though 2048 (the namesake tile) is the conventional goal.

### Board Representation

The 4×4 grid is stored as a 2D array of _exponents_, not values:

```rust
grid: [[u8; 4]; 4],   // 0 = empty; v != 0 → tile value is 1 << v
```

| `exp` | Tile value |
|---|---|
| 0 | (empty) |
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 11 | 2048 |

This representation keeps the grid in 16 bytes and makes the merge operation trivially an increment (`merged = a + 1`, since `2^(a+1) = 2^a + 2^a`). Score is accumulated as actual power-of-two values to match the canonical 2048 scoring convention.

### Slide-and-Merge Logic

All four directions share a single `slide_line` function that packs tiles toward index 0 (the "left" end of the logical line), then merges adjacent equal pairs exactly once each:

```rust
fn slide_line(line: [u8; N]) -> ([u8; N], u32) {
    // 1. Compact: remove zeros, keep relative order.
    // 2. Merge: for each pair (i, i+1) where packed[i] == packed[i+1],
    //    emit exp+1 and skip i+1. A tile merges at most once.
    // Returns (new_line, score_gained).
}
```

For directions other than Left, the line is reversed before and after the call:

- **Left**: rows read left-to-right → packed toward col 0.
- **Right**: rows reversed → packed toward the original col 3.
- **Up**: columns extracted top-to-bottom → packed toward row 0.
- **Down**: columns reversed → packed toward original row 3.

A move is applied only if it changes the board (`old != new`). An unchanged board does not spawn a tile and does not redraw.

### Tile Spawning

After a successful move, `spawn()` is called. It counts empty cells, picks one uniformly at random via the LCG, and places:

- exponent 1 (value 2) with 90% probability,
- exponent 2 (value 4) with 10% probability.

These proportions match the reference implementation.

### Game-Over Detection

`can_move()` returns `true` if any empty cell exists, or if any horizontally or vertically adjacent pair of tiles has the same exponent. Only after `spawn()` finds no empty cell and `can_move()` returns `false` is the game declared over.

### Tile Colouring

Each tile is painted with a hue from `palette::wheel()`, the firmware's 16-step hue wheel. The exponent is mapped to a wheel slot:

```rust
fn tile_colour(exp: u8) -> Rgb565 {
    palette::wheel((exp as usize + 1) * 2)
}
```

Exponent 1 → slot 4, exponent 2 → slot 6, and so on, so each doubling shifts the hue by two slots. Text on each tile uses a perceived-luminance threshold to choose between `theme::BG` (dark text on a bright tile) and `theme::FG` (light text on a dark tile):

```rust
let luma = (30 * r8 + 59 * g8 + 11 * b8) / 100;  // BT.601 coefficients
```

### Board Geometry

```
N        = 4
CELL     = 23 px   (tile side)
GAP      = 2 px    (inter-tile gap; also the board border)
BOARD_PX = 4×23 + 5×2 = 102 px (board side)
BOARD_LEFT = (240 - 102) / 2 = 69 px
BOARD_TOP  = 22 px
```

The board background is painted as a single `theme::BORDER`-coloured rectangle; the gap colour comes from this background showing through between the 23×23 tile fills.

### Tick Behaviour

2048 is fully turn-based. `tick()` never redraws and always returns `false`. It advances the LCG on every call so that the time elapsed between moves influences the random tile spawning point, matching the entropy approach used by Snake and Tetris.

---

## Tetris (`src/apps/games/tetris.rs`)

### Background

Tetris was designed by [Alexey Pajitnov](https://en.wikipedia.org/wiki/Tetris) at the Dorodnitsyn Computing Centre (Moscow) in 1984 and is arguably the most-ported video game in history. The [Tetris Guideline](https://tetris.wiki/Tetris_Guideline) published by The Tetris Company specifies the canonical seven tetrominoes, their standard colours, the Super Rotation System (SRS), and scoring — most modern implementations follow it. This implementation is a close but simplified variant: the wall-kick system is a single ±1/±2 cell lateral nudge rather than the full SRS table, and the colour assignment uses the firmware's palette wheel rather than the guideline's fixed hues.

### Well Geometry

```
CELL     = 6 px
COLS     = 10, ROWS = 16
WELL_W   = 60 px, WELL_H = 96 px
WELL_LEFT = (240 - 60) / 2 = 90 px
BOARD_TOP = 20 px
```

The well is the standard 10-wide format but only 16 rows deep (the canonical well is 20 rows, which would not fit in the 103 px playfield). A 1 px bright border surrounds the well for visual clarity.

### Piece Encoding

All seven tetrominoes are encoded as 4-rotation bitmasks over a 4×4 grid. Bit `i` (counting from MSB at bit 15) represents the cell at `row = i/4`, `col = i%4`:

```rust
const PIECES: [[u16; 4]; 7] = [
    // I: [0x0F00, 0x2222, 0x00F0, 0x4444],
    // O: [0x6600, 0x6600, 0x6600, 0x6600],
    // T: [0x4E00, 0x4640, 0x0E40, 0x4C40],
    // S: [0x6C00, 0x4620, 0x06C0, 0x8C40],
    // Z: [0xC600, 0x2640, 0x0C60, 0x4C80],
    // J: [0x8E00, 0x6440, 0x0E20, 0x44C0],
    // L: [0x2E00, 0x4460, 0x0E80, 0xC440],
];
```

The I-piece, for example, in rotation 0 (`0x0F00`):

```
0000  (row 0)
1111  (row 1) ← the four filled bits of 0x0F00 = 0b0000_1111_0000_0000
0000
0000
```

Collision detection iterates all 16 bit positions of the active mask:

```rust
fn collides(&self, t: u8, r: u8, ox: i32, oy: i32) -> bool {
    let m = Self::mask(t, r);
    for i in 0..16 {
        if m & (0x8000 >> i) == 0 { continue; }
        let cx = ox + (i % 4);
        let cy = oy + (i / 4);
        if cx < 0 || cx >= COLS || cy >= ROWS { return true; }
        if cy >= 0 && self.well[cy as usize][cx as usize] != 0 { return true; }
    }
    false
}
```

Cells with `cy < 0` (above the ceiling) are allowed so a piece can spawn or rotate partially off the top without immediately ending the game.

### Well State

```rust
well: [[u8; 10]; 16],  // 0 = empty; v != 0 means the cell holds piece type (v-1)
```

Storing `piece_type + 1` lets settled cells retain their original piece colour through `piece_color(v - 1)`, so the stack is rendered in per-type hues rather than a uniform colour.

### Rotation with Wall Kicks

`try_rotate()` attempts rotation `rot+1` in place; if that collides, it tries offsets `+1, -1, +2, -2` cells horizontally (in that order). This is a simplified version of the [Super Rotation System](https://tetris.wiki/Super_Rotation_System) wall-kick tables. If all five attempts fail, the rotation is rejected silently.

### Gravity and Soft/Hard Drop

| Key | Action |
|---|---|
| Left / Right | Lateral move by one cell |
| Up | Rotate (with kick) |
| Down | Soft drop: one row + reset gravity clock |
| Enter | Hard drop: fall to floor immediately, then lock |

The gravity interval starts at 500 ms and decreases by 18 ms per line cleared, floored at 120 ms:

```rust
fn step_ms(&self) -> u64 {
    DROP_START_MS.saturating_sub(self.lines as u64 * 18).max(DROP_FLOOR_MS)
}
```

Soft drop resets `last_step` so gravity does not fire immediately after a manual step, giving the player time to adjust position. Hard drop calls `step_down()` in a loop until it returns `false`, then calls `land()`.

### Line Clearing and Scoring

`clear_lines()` scans the well from bottom to top. When a full row is found, all rows above it shift down by one and the top row is cleared to zeros. The same row index is re-tested after the shift (because the row that was above is now at the same index). The scoring table follows the original Nintendo Tetris line-clear values:

| Lines cleared | Score |
|---|---|
| 1 | 40 |
| 2 | 100 |
| 3 | 300 |
| 4 (Tetris) | 1200 |
| 0 (lock only) | 1 |

The small per-lock bonus rewards active play even when lines are not cleared.

### Rendering Strategy

The game does a full well repaint (`draw_well`) on every changed frame. `draw_well` fills the play area with the background colour, then iterates the settled well to draw its coloured cells, then overlays the active piece. A separate `draw_frame` call draws the 1 px bright border. The HUD (score + line count) is drawn in the topbar band. No sprite-delta tracking is needed because the well repaint is fast on the ST7789 DMA path.

### Piece Colours

```rust
const SLOT: [usize; 7] = [8, 4, 11, 6, 0, 13, 2];
// I:8  O:4  T:11  S:6  Z:0  J:13  L:2  (palette wheel slots)
```

The slots are spread across the 16-step hue wheel to maximise contrast between adjacent pieces without clustering. The mapping is not the guideline's cyan/yellow/purple/green/red/blue/orange, but each piece type is consistently distinct.

---

## Pong (`src/apps/games/pong.rs`)

### Background

[Pong](https://en.wikipedia.org/wiki/Pong) (Atari, 1972) was the first commercially successful arcade video game, itself inspired by the tennis game on the Magnavox Odyssey (1972). Its physics are intentionally simple — a square ball bouncing between two rectangular paddles and two walls — but the deflection model (vertical kick proportional to where the ball meets the paddle) provides enough control to make it a two-player or one-player-vs-AI skill game. The original cabinet hardware used analogue circuits to implement collision detection; this implementation uses floating-point arithmetic on the ESP32-S3's hardware FPU.

### Coordinate System

Pong is the only game in Echoputer that uses `f32` coordinates throughout. All sprite positions are screen-space floats; they are truncated to `i32` only at paint time. This gives smooth subpixel motion at the fast 18 ms tick cadence.

```
FIELD_TOP  = 20.0   (top of playfield, px)
FIELD_BOT  = 123.0  (bottom, at the hint line)
FIELD_H    = 103.0
FIELD_W    = 240.0
```

### Game Objects

| Parameter | Value |
|---|---|
| `PADDLE_W` | 4 px |
| `PADDLE_H` | 22 px |
| `PLAYER_X` | 4.0 (left gutter) |
| `AI_X` | 232.0 (right gutter: 240 − 4 − 4) |
| `BALL` | 4×4 px square |
| `BALL_SPEED_X` | 2.6 px/step |
| `BALL_VY_MAX` | 3.4 px/step |
| `PADDLE_SPEED` | 5.5 px/key |
| `AI_SPEED` | 2.2 px/step cap |
| `WIN_SCORE` | 5 |
| `STEP_MS` | 18 ms |

### Phase State Machine

```rust
enum Phase {
    Idle,  // ball parked at centre; waiting for ENTER or auto-serve
    Play,  // ball in flight
    Over,  // a player reached WIN_SCORE
}
```

After a point is scored, `point_reset()` parks the ball at centre, sets `Phase::Idle`, and starts a 900 ms timer (`idle_since`). If the player does not press Enter within that window, `tick()` calls `serve()` automatically, preventing the match from stalling. The loser always receives the next serve (their `serve_dir` is −1 for the player's side, +1 for the AI's).

### Ball Physics

Each `tick()` at 18 ms cadence:

1. The AI paddle tracks the ball's vertical centre with a speed cap of 2.2 px/step, which is intentionally slower than the ball's maximum vertical component (3.4 px/step), making it beatable.
2. The ball position is advanced by `(vx, vy)`.
3. **Top/bottom wall bounce**: `vy` is negated (with sign clamping to enforce direction).
4. **Paddle collision** (left paddle check):
   - Only tested when `vx < 0` (ball moving left).
   - Overlap test on both axes using the paddle's bounding rectangle.
   - On hit: `ball_x` is corrected to the paddle face, `vx` is negated, and `deflect()` is called.
5. **Scoring**: if `ball_x + BALL < 0` the ball escaped left (AI scores); if `ball_x > FIELD_W` it escaped right (player scores). A score reaching `WIN_SCORE` triggers `finish()`.

### Deflection Model

```rust
fn deflect(&mut self, paddle_y: f32) {
    let ball_center  = self.ball_y + BALL / 2.0;
    let paddle_center = paddle_y + PADDLE_H / 2.0;
    let rel = (ball_center - paddle_center) / (PADDLE_H / 2.0);  // -1 .. +1
    self.vy = Self::clampf(rel * BALL_VY_KICK, -BALL_VY_MAX, BALL_VY_MAX);
}
```

`BALL_VY_KICK = 3.0` and `BALL_VY_MAX = 3.4`. A hit at the paddle centre produces `vy ≈ 0` (flat trajectory); hitting the top or bottom edge produces the maximum vertical deflection. This scheme — identical to the 1972 original — lets a skilled player aim the ball by paddle positioning and is the foundation of the strategy.

### Rendering: Sprite-Delta Approach

Pong does not repaint the whole playfield on every tick. Instead it tracks the last-drawn positions of all sprites:

```rust
last_player_y: f32,
last_ai_y: f32,
last_ball_x: f32,
last_ball_y: f32,
```

On each tick, only the pixels that changed are updated:

1. Erase the old AI paddle rectangle, draw at the new position.
2. Erase the old ball square, call `repair_net()` to restore any net dash that the ball erasure destroyed, then draw the ball at the new position.
3. The player paddle is updated only inside `redraw_player()`, called from `on_key` on up/down key events.

A full `draw_board()` is only called at `enter()`, after a point is scored (`point_reset()`), or after the match ends (`finish()`).

#### Net Repair

The centre net is rendered as dashed 2×4 px rectangles at 8 px spacing in the column `[cx, cx+1]` where `cx = (theme::W / 2) - 1 = 119`. As the ball crosses the net, its 4×4 erase rectangle overwrites net dashes. `repair_net()` detects whether the ball's old footprint overlapped the net column and redraws all dashes in the affected range:

```rust
fn repair_net<D: DrawTarget<Color = Rgb565>>(&self, d: &mut D, x: f32, _y: f32) {
    let cx = (theme::W / 2) - 1;
    if xi + BALL as i32 > cx && xi < cx + 2 {
        // redraw all net dashes
    }
}
```

---

## Common Patterns Across All Games

### The LCG

All four games use the same [linear congruential generator](https://en.wikipedia.org/wiki/Linear_congruential_generator) with parameters taken from [Numerical Recipes](https://en.wikipedia.org/wiki/Numerical_Recipes) (Park–Miller family):

```
state_{n+1} = state_n × 1_664_525 + 1_013_904_223   (mod 2³²)
```

This generator has a period of 2³² and passes basic statistical tests for uniform distribution over its full period. It is intentionally not a cryptographic PRNG — for game randomness, speed and simplicity matter more than unpredictability. Each game advances the generator on every `tick()` call (not just on key presses) so the result at any "interesting" moment (food spawn, tile spawn, serve direction) is seeded by both the user's key timing and the wall-clock elapsed time, making it practically non-deterministic.

### No-alloc String Formatting

Because the firmware uses `#![no_std]` with no heap, standard `format!` is unavailable. All games implement their own integer-to-decimal conversion into stack buffers, reversing digit extraction from the modular pattern:

```rust
fn fmt_u16(v: u16, buf: &mut [u8; 8]) -> &str {
    // extract digits in reverse, then write forward into buf
}
```

The bilingual score prefix is assembled by copying the i18n byte slice then the digit bytes into a combined buffer. The `i18n::t()` function selects EN or TR strings at compile time based on the active locale feature flag. See [[Architecture and Boot]] for the i18n system.

### `theme` Integration

Every game uses the same set of theme primitives:

| Call | Purpose |
|---|---|
| `theme::clear(d)` | Fill entire display with `BG` |
| `theme::topbar(d, title)` | Draw the coloured header bar |
| `theme::fill(d, x, y, w, h, col)` | Rectangle fill (the atomic drawing primitive) |
| `theme::text(d, s, x, y, font, col)` | Left-aligned text |
| `theme::text_center(d, s, cx, cy, font, col)` | Centre-aligned text |
| `theme::card(d, x, y, w, h, border)` | Raised surface with optional accent border |
| `theme::hint(d, s)` | Bottom hint line |
| `theme::accent()` | Per-app accent colour (different for each game) |

The per-app accent is set by the games dispatcher before entering a game, giving each title a distinct personality while sharing the same rendering code.

---

## References

- [Blockade (1976) — Wikipedia](https://en.wikipedia.org/wiki/Blockade_(video_game)) — origin of the Snake genre.
- [Snake (video game) — Wikipedia](https://en.wikipedia.org/wiki/Snake_(video_game)) — genre history and Nokia popularisation.
- [2048 (video game) — Wikipedia](https://en.wikipedia.org/wiki/2048_(video_game)) — game origin and design lineage.
- [Tetris — Wikipedia](https://en.wikipedia.org/wiki/Tetris) — history and Pajitnov origin.
- [Tetris Guideline — Tetris Wiki](https://tetris.wiki/Tetris_Guideline) — canonical specification for tetrominoes, SRS, and scoring.
- [Super Rotation System — Tetris Wiki](https://tetris.wiki/Super_Rotation_System) — full SRS wall-kick tables (the firmware implements a simplified subset).
- [Pong — Wikipedia](https://en.wikipedia.org/wiki/Pong) — Atari 1972 original; paddle-deflection model.
- [Linear Congruential Generator — Wikipedia](https://en.wikipedia.org/wiki/Linear_congruential_generator) — theory and parameter tables.
- [Numerical Recipes (Press et al.) — Wikipedia](https://en.wikipedia.org/wiki/Numerical_Recipes) — source of the LCG parameters `1664525 / 1013904223`.
- [embedded-graphics DrawTarget trait](https://docs.rs/embedded-graphics/latest/embedded_graphics/draw_target/trait.DrawTarget.html) — the display abstraction used by all games.
- [BT.601 luma coefficients — Wikipedia](https://en.wikipedia.org/wiki/Luma_(video)) — perceived luminance formula used by G2048 tile text colouring.
- [Double-ended queue — Wikipedia](https://en.wikipedia.org/wiki/Double-ended_queue) — data structure underlying Snake body management.
