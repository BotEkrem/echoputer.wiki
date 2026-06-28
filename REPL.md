# REPL

The REPL app is a fully self-contained, interactive scripting shell built directly into the firmware. It ships a hand-written [tree-walking interpreter](https://en.wikipedia.org/wiki/Interpreter_(computing)#Abstract_syntax_tree_interpreters) for a Python-like language — no bytecode compilation, no external runtime, no heap allocator beyond the firmware's own `esp-alloc` slab. It runs entirely in `no_std` using only `alloc` (`Box`, `Rc`, `Vec`, `String`).

Source file: `src/apps/repl.rs`.

---

## Background: Tree-Walking Interpreters and REPLs

A [Read-Eval-Print Loop (REPL)](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) is the classical interface to an interactive interpreter: it reads one unit of input, evaluates it, prints the result, and loops. The implementation style chosen here is a **tree-walking interpreter**: the source text is tokenised into a flat token stream, the token stream is parsed into an [Abstract Syntax Tree (AST)](https://en.wikipedia.org/wiki/Abstract_syntax_tree) in memory, and a recursive `eval`/`exec` function walks that tree to produce values and side-effects — there is no intermediate bytecode, no register allocation, and no JIT. This is the same evaluation strategy used by early Ruby, early PHP, and most educational language implementations; the canonical description appears in Nystrom's [*Crafting Interpreters*](https://craftinginterpreters.com/) (chapters 7–13 cover tree-walking in Java before pivoting to a bytecode VM). CPython itself used a tree-walker through version 2.4 before switching to a bytecode compiler.

The language implemented is a strict subset of [Python 3](https://docs.python.org/3/reference/index.html) — identical syntax and semantics for everything it supports, so no new dialect needs to be learned.

---

## Embedded Safety Limits

Because the firmware runs a cooperative main loop (no preemptive OS scheduler behind it), a runaway script — `while True: pass` or a deeply recursive function — would freeze the display and all other apps. Three constants in `repl.rs` guard against this:

```rust
const STEP_LIMIT: u64 = 200_000; // statement/iteration budget
const DEPTH_LIMIT: u32 = 48;     // max nested function call frames
const RANGE_MAX: i64 = 100_000;  // largest list range() will materialise
```

`STEP_LIMIT` is a global **step budget**: the `Vm::tick()` method increments `steps` on every statement execution and every loop iteration header (`while` condition re-check, `for` item advance). When `steps` exceeds 200 000, `tick()` returns `Err("RuntimeError: step limit (possible infinite loop)")` and the error propagates up through all `exec`/`eval` calls immediately. The budget resets to zero for each fresh `eval_source` call; it is not shared between REPL lines.

`DEPTH_LIMIT` is a **call-stack cap**: `Vm::call_func` increments `depth` on entry and decrements it on exit; if `depth + 1 > 48` it returns `Err("RecursionError: too deep")` before touching the host stack. The ESP32-S3 application core has a limited stack (configurable, typically 8–16 KB for a task). With 48 frames, each holding a parameter list and a local `Env`, the embedded stack consumption is bounded.

`RANGE_MAX` caps how many elements `range()` will materialise into a `Vec<Value>`. Without this, `range(0, 1_000_000)` would exhaust the heap.

---

## Pipeline Overview

```
Keyboard input (bytes)
        │
        ▼
  lex_line()          ← tokeniser (per line)
        │  Vec<Tok>
        ▼
  parse() / parse_suite() / parse_stmt()   ← recursive-descent parser
        │  Vec<Stmt>  (AST)
        ▼
  Vm::exec_block() / Vm::eval()            ← tree-walking evaluator
        │  Vec<String>  (output lines)
        ▼
  Repl::draw()        ← rendered to display
```

---

## Stage 1: Lexer / Tokeniser

`lex_line(s: &str) -> Result<Vec<Tok>, String>` tokenises a single source line. It operates on raw bytes (`s.as_bytes()`) for performance and to avoid UTF-8 overhead in the tight loop. The rules are:

- **Whitespace** (`space`, `tab`, `\r`): skipped.
- **Comments**: `#` terminates the line; everything after is discarded.
- **Numbers**: a digit or `.` followed by a digit begins a numeric literal. If no `.` is encountered the token is `Tok::Num(value, is_int=true)` (stored as `f64` with the `is_int` flag preserved so the parser can reconstruct the correct `Value` type). A `.` anywhere in the span sets `is_int=false`.
- **Strings**: delimited by `'` or `"` (single-line only; no triple-quotes, no escape sequences beyond what the surrounding delimiter implies). The raw bytes between the quotes become a `Tok::Str`.
- **Identifiers / keywords**: `[A-Za-z_][A-Za-z0-9_]*` → `Tok::Name`. Keywords (`if`, `elif`, `else`, `while`, `for`, `def`, `return`, `break`, `continue`, `pass`, `and`, `or`, `not`, `in`, `True`, `False`, `None`) are not special to the lexer; they remain `Tok::Name` and are interpreted by context in the parser.
- **Two-character operators** (checked before single-character): `**`, `//`, `==`, `!=`, `<=`, `>=`, `+=`, `-=`.
- **Single-character operators**: `+ - * / % = < > ( ) [ ] { } , :`.

The complete `Tok` enum:

```rust
enum Tok {
    Num(f64, bool),   // (value, is_int)
    Str(String),
    Name(String),
    Plus, Minus, Star, Slash, DSlash, Percent, DStar,
    Assign, AddAssign, SubAssign,
    EqEq, NotEq, Lt, Le, Gt, Ge,
    LParen, RParen, LBrack, RBrack, LBrace, RBrace,
    Comma, Colon,
}
```

There is no `Tok::Indent` or `Tok::Dedent`; indentation is handled at the **parser** level by measuring the leading-space count of each raw line before tokenising it.

---

## Stage 2: Parser

The parser is a hand-written **recursive-descent** parser, the standard approach for expression grammars — see [Wikipedia: Recursive descent parser](https://en.wikipedia.org/wiki/Recursive_descent_parser) and Aho et al., *Compilers: Principles, Techniques, and Tools* §4.4 (the "Dragon Book").

### Indentation and block structure

`parse(src: &str) -> Result<Vec<Stmt>, String>` splits the source on `\n`, computes the leading-space `indent` of each non-empty line, and stores a `Vec<Line { indent, toks }>`. It then calls `parse_suite` at the indent level of the first line.

`parse_suite(lines, i, indent)` is the block parser: it consumes lines while their indent equals the current level, delegating each to `parse_stmt`, and returns when it encounters a line with a *smaller* indent (the end of the block) or a *larger* one (which is an `IndentationError`).

Compound statements (`if`, `while`, `for`, `def`) end their header line with `:`. The helper `parse_block_after` consumes the header line and then calls `parse_suite` at the next line's (larger) indent to collect the body.

`elif` is not a first-class statement type; `parse_if` recurses — when it sees `elif` at the same indent as the original `if`, it re-enters `parse_if` (which reads `toks[1..]` as the condition regardless of whether the leading keyword was `if` or `elif`), and places the resulting `Stmt::If` in the `orelse` branch. This gives a clean chain of nested `Stmt::If` nodes without a dedicated `elif` AST node.

### Expression parser (`ExprParser`)

Expressions are parsed by `ExprParser`, a struct holding a slice of tokens and a cursor. It implements standard [operator-precedence](https://en.wikipedia.org/wiki/Operator-precedence_parser) via a hierarchy of methods, from lowest to highest precedence:

| Method | Handles |
|---|---|
| `expr` → `or_expr` | entry point |
| `or_expr` | `or` (short-circuit, left-assoc) |
| `and_expr` | `and` (short-circuit, left-assoc) |
| `not_expr` | `not` (prefix, right-assoc) |
| `cmp` | `== != < <= > >=` (single comparison only) |
| `add` | `+` `-` (left-assoc) |
| `mul` | `* / // %` (left-assoc) |
| `unary` | unary `-` (prefix, right-assoc) |
| `power` | `**` (right-associative: calls `unary` for the exponent) |
| `postfix` | `[idx]` subscript, `(args)` call |
| `atom` | literals, names, `(expr)`, `[list]`, `{dict}` |

`and`/`or` are handled at the grammar level; their short-circuit semantics are implemented later in the evaluator.

### AST node types

**Expressions (`Expr` enum):**

```rust
enum Expr {
    Int(i64), Float(f64), Bool(bool), Str(String), NoneLit,
    Var(String),
    List(Vec<Expr>),
    Dict(Vec<(Expr, Expr)>),
    Neg(Box<Expr>),
    Not(Box<Expr>),
    Bin(BinOp, Box<Expr>, Box<Expr>),   // arithmetic
    Cmp(CmpOp, Box<Expr>, Box<Expr>),   // comparison
    And(Box<Expr>, Box<Expr>),
    Or(Box<Expr>, Box<Expr>),
    Index(Box<Expr>, Box<Expr>),         // base[idx]
    Call(Box<Expr>, Vec<Expr>),          // callee(args)
}
```

**Statements (`Stmt` enum):**

```rust
enum Stmt {
    Expr(Expr),
    Assign(String, Expr),               // x = e
    AugAssign(String, BinOp, Expr),     // x += e  /  x -= e
    SetItem(String, Vec<Expr>, Expr),   // a[i][j] = v
    If(Expr, Vec<Stmt>, Vec<Stmt>),     // cond, body, orelse
    While(Expr, Vec<Stmt>),
    For(String, Expr, Vec<Stmt>),       // var, iterable, body
    Def(Rc<FuncDef>),
    Return(Option<Expr>),
    Break, Continue, Pass,
}
```

`FuncDef` is heap-allocated via `Rc` so it can be both stored in the `Stmt::Def` node *and* captured inside the `Value::Func` variant without cloning the body:

```rust
struct FuncDef {
    name: String,
    params: Vec<String>,
    body: Vec<Stmt>,
}
```

---

## Stage 3: Evaluator / Tree Walker

The evaluator is the `Vm` struct:

```rust
struct Vm<'g> {
    global: &'g mut Env,   // persistent across REPL lines
    locals: Vec<Env>,      // call frames (top = current function)
    steps: u64,            // step counter for STEP_LIMIT
    depth: u32,            // call depth for DEPTH_LIMIT
    out: Vec<String>,      // lines produced by print()
}
```

`Env` is a name-to-value scope implemented as a `Vec<(String, Value)>`. Lookup (`get`) scans in reverse (most-recently-set wins), and `set` updates in-place if the name already exists, otherwise appends. There is no hash map — the `Vec` is small (typically < 20 entries per frame) so linear scan is faster than hashing on a microcontroller.

Variable resolution uses a two-scope model: `Vm::get` checks `locals.last()` first, then falls through to `global`. `Vm::set` writes only to the current frame (or global if no frame is active) — there is no `global` keyword and no closure-captured upvalue mechanism. Functions see their own locals and the global scope; they cannot read the caller's locals.

### Value types

```rust
enum Value {
    Int(i64),
    Float(f64),
    Bool(bool),
    Str(String),
    List(Vec<Value>),
    Dict(Vec<(Value, Value)>),
    Func(Rc<FuncDef>),
    None,
}
```

`Dict` is stored as an insertion-ordered `Vec<(Value, Value)>` (linear search for key lookup via `value_eq`). This matches CPython's post-3.7 behaviour of preserving insertion order, and is memory-efficient for the small dictionaries typical in scripts on this device.

`Value` derives `Clone`. `Func` wraps an `Rc<FuncDef>` so cloning a function value is a cheap reference-count bump rather than a deep copy of the AST body.

#### Truthiness (`Value::truthy`)

Follows Python semantics exactly:

| Value | Truthy? |
|---|---|
| `None` | No |
| `Bool(b)` | `b` |
| `Int(0)`, `Float(0.0)` | No |
| any other number | Yes |
| `Str("")`, `List([])`, `Dict({})` | No |
| non-empty string/list/dict | Yes |
| `Func(_)` | Yes |

#### Display vs repr

`Value::display()` (used by `print`) renders strings without quotes. `Value::repr()` (used by REPL auto-echo and container formatting) renders strings with surrounding `'`, Booleans as `True`/`False`, `None` as `None`, functions as `<function name>`, and containers recursively.

Floats use `fmt_float`: if the value is finite, is an exact integer, and fits in 15 significant decimal digits, it prints as `n.0`; otherwise it falls back to Rust's `{}`-format (which uses the [Grisu/Dragon4](https://en.wikipedia.org/wiki/Ryu_(floats)) shortest-representation algorithm).

### Arithmetic and operator semantics

`binop(op, a, b)` handles all seven binary arithmetic operators:

| Operator | Token | Notes |
|---|---|---|
| `+` | `Plus` | Numeric add; also string concat (`str + str`) and list concat (`list + list`) |
| `-` | `Minus` | Numeric subtract |
| `*` | `Star` | Numeric multiply; also `str * int` repetition and `list * int` repetition |
| `/` | `Slash` | Always produces `Float`; raises `ZeroDivisionError` |
| `//` | `DSlash` | Floor division via `libm::floor`; preserves int type when both operands are int |
| `%` | `Percent` | Modulo via `af - bf * floor(af/bf)` (Python-compatible sign); raises `ZeroDivisionError` |
| `**` | `DStar` | Power; if both operands are int and exponent ≥ 0, uses `i64::checked_pow` (staying integer); otherwise `libm::pow` (Float) |

The `both_int` flag tracks whether both sides are `Int` or `Bool` (which coerce to integers) — when true, the result of `+`, `-`, `*`, `//`, `%` is `Value::Int`; when false, `Value::Float`. This matches Python's type-promotion rules.

All floating-point arithmetic delegates to [`libm`](https://github.com/rust-lang/libm) (the `no_std`-compatible maths library), which provides `floor`, `trunc`, `pow` without linking against glibc.

`compare(op, a, b)` handles `== != < <= > >=`. Equality uses `value_eq`, which recurses into list elements and uses numeric coercion for int/float/bool cross-comparisons. Ordering is supported for numbers (via `as_f64`) and for strings (lexicographic byte order).

`and`/`or` short-circuit: `Expr::And` evaluates the left side; if truthy, evaluates and returns the right side; if falsy, returns the left value directly (not `Bool`). `Expr::Or` mirrors this. This matches Python's semantics where `x = a or b` assigns `a` if `a` is truthy, else `b`.

### Control flow signals

Control flow that must cross stack frames (break out of a loop, return from a function) is propagated via the `Flow` enum:

```rust
enum Flow {
    Normal,
    Return(Value),
    Break,
    Continue,
}
```

`exec_block` iterates statements and short-circuits on any non-`Normal` result, passing it up to the caller. `Stmt::While` and `Stmt::For` catch `Flow::Break` (terminating the loop), let `Flow::Return` pass through to the enclosing function, and treat `Flow::Continue` as a normal end-of-body (the loop re-checks its condition).

### Subscript and item assignment

`Expr::Index(base, idx)` calls `index_get`, which:
- For `List`: resolves the index via `norm_index` (supports negative indices: `-1` → last element).
- For `Str`: collects `chars()` into a `Vec<char>`, resolves the index, and returns a single-character string. This is necessary for correct Unicode handling even though REPL input is currently ASCII.
- For `Dict`: linear scan with `value_eq`.

`Stmt::SetItem(base, idxs, val)` supports chains: `a[0][1] = v` first resolves `a[0]` to a mutable reference via `get_item_mut`, then calls `set_one` on that. `set_one` for a `Dict` updates the existing entry if the key is found, or appends a new `(key, value)` pair — this is how new dict keys are created.

### Function calls

`call_func` creates a fresh `Env` frame, binds positional arguments to parameter names (exact arity match enforced; no defaults, no `*args`, no keyword arguments), pushes the frame onto `self.locals`, executes the body, pops the frame, and returns the value from `Flow::Return` or `Value::None` if the function fell off the end.

Builtins are identified by name *before* the `Value` lookup so they are never first-class values:

```rust
fn is_builtin(name: &str) -> bool {
    matches!(name, "print" | "len" | "range" | "abs" | "int" | "float" | "str" | "bool" | "list")
}
```

This means `f = print` will raise a `NameError` — builtins cannot be passed as arguments or stored in variables. User-defined functions *can* be stored (`Value::Func`) and called through any expression.

---

## Builtins Reference

| Name | Signature | Behaviour |
|---|---|---|
| `print` | `print(*args)` | Joins display-form of all args with spaces, appends to `Vm::out`. Returns `None`. |
| `len` | `len(x)` | Length of `str` (in chars), `list`, or `dict`. `TypeError` otherwise. |
| `range` | `range(stop)` / `range(start, stop)` / `range(start, stop, step)` | Materialises a `List` of `Int`s. `step` must be non-zero. Raises `ValueError` if the resulting list would exceed `RANGE_MAX` (100 000). |
| `abs` | `abs(x)` | Absolute value of `int` or `float`. |
| `int` | `int(x)` | Truncates `float` (via `libm::trunc`), passes `int` through, converts `bool` to 0/1, parses `str`. |
| `float` | `float(x)` | Converts any numeric type or parsable `str` to `Float`. |
| `str` | `str(x)` | Returns the display form of `x` (same as `print` would show). |
| `bool` | `bool(x)` | Returns `Bool` using `truthy()` rules. |
| `list` | `list(x)` | Iterates `x` (list, str chars, or dict keys) into a new `List`. |

`help` / `help()` is a special case handled in `eval_source` before parsing: it returns a hard-coded cheat sheet sized to fit the 8 visible scrollback rows on the 135×240 display (39 columns wide).

---

## Control Flow Syntax

All compound statements use indentation-based blocks — a block begins after a `:` on the header line and ends when the indent level returns to the header's level.

### `if` / `elif` / `else`

```python
if x > 0:
    print('pos')
elif x < 0:
    print('neg')
else:
    print('zero')
```

`elif` chains are modelled as nested `Stmt::If` in the `orelse` list; no dedicated AST node is needed.

### `while`

```python
i = 0
while i < 10:
    print(i)
    i += 1
```

`break` and `continue` are supported. `while` ticks the step counter on each condition evaluation.

### `for x in iterable`

```python
for c in 'hello':
    print(c)

for i in range(5):
    print(i)
```

The iterable is fully evaluated first (calls `iter_values`), which materialises it as a `Vec<Value>`. Supported iterables: `list`, `str` (yields individual character strings), `dict` (yields keys). Each iteration ticks the step counter.

### `def` / `return`

```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

Functions are first-class values stored in the current scope as `Value::Func(Rc<FuncDef>)`. Recursion is supported up to `DEPTH_LIMIT` (48) frames.

### Augmented assignment

```python
x = 0
x += 1
x -= 2
```

Only `+=` and `-=` are supported (no `*=`, `/=`, etc.). Augmented item assignment (`a[i] += 1`) is explicitly rejected with a `SyntaxError`.

---

## REPL UI and Block Accumulation

The `Repl` struct drives the on-device interface:

```rust
pub struct Repl {
    input: String,           // current line being typed (max 48 chars)
    history: Vec<String>,    // scrollback buffer (max 80 lines)
    pending: Vec<String>,    // accumulated lines of an unfinished block
    env: Env,                // persistent global scope across all lines
    caps: bool,              // software caps-lock state
}
```

The display shows 8 scrollback rows (`VIS_ROWS = 8`) at 11 px row height (`ROW_H = 11`) above the input line, which renders with a blinking-cursor suffix `_` and is coloured with the per-app accent colour.

### Block accumulation protocol

Python-style blocks cannot be submitted on a single ENTER because the REPL must collect multiple indented lines. The firmware replicates the standard interactive-Python convention:

1. If the current input line ends with `:` (detected by `starts_block`, which strips trailing comments before checking), it is pushed to `pending` and the prompt changes from `>>>` to `...`.
2. Subsequent non-blank lines are appended to `pending`.
3. A **blank line** (empty or whitespace-only) while `pending` is non-empty triggers execution: the pending lines are joined with `\n` and passed to `eval_source`.

For single-line input (no pending block), ENTER immediately calls `eval_source`.

### Expression auto-echo

`eval_source` checks whether the parsed result is exactly one `Stmt::Expr` node. If so, it evaluates the expression and, if the result is not `None`, pushes its `repr()` to the output — exactly like CPython's interactive mode:

```
>>> 2 ** 10
1024
>>> [1, 2] + [3]
[1, 2, 3]
>>> x = 5
>>>
```

Assignments and other statements produce no automatic echo (the result is `None` or the statement has no value).

### Caps toggle

The M5Stack Cardputer ADV has no hardware caps-lock key. The REPL exposes a software toggle via the `Aa` key (reported by the keymap as a distinct scan code). `Repl::toggle_caps` flips `self.caps` and redraws; the hint bar shows `ABC` or `abc` to indicate the current state. Character input goes through `keymap::ch_shift(row, col, caps)` which applies the shift layer when `caps` is true.

### Scrollback

`Repl::push` appends to `history` and drains the oldest entries when `history.len() > MAX_HISTORY` (80). The display always shows the last `VIS_ROWS` (8) entries. Lines are clipped to 39 characters (`clip()`) at display time — the function byte-truncates, which is safe because all REPL-generated text is ASCII.

### Persistent scope

`env: Env` lives in the `Repl` struct and persists for the lifetime of the REPL session. Variables defined in one input survive to the next:

```
>>> x = 42
>>> x * 2
84
```

Leaving and re-entering the REPL app recreates `Repl::new()` and resets the environment.

---

## Self-Test Integration

`eval_source` and `eval_line` are declared `pub` and are pure functions (no display side-effects). The serial self-test harness calls them directly to verify interpreter behaviour on a suite of scripted inputs without requiring device interaction. This lets arithmetic, control flow, and data-structure operations be regression-tested on every build.

---

## Language Quick Reference

```
# types
x = 42          # int (i64)
y = 3.14        # float (f64)
b = True        # bool
s = 'hello'     # str
L = [1, 2, 3]  # list
d = {'a': 1}   # dict

# arithmetic
2 + 3 * 4      # 14      (standard precedence)
7 // 2         # 3       (floor division)
7 % 3          # 1       (modulo)
2 ** 8         # 256     (integer power)
'hi' * 3       # 'hihihi'

# comparison / boolean
x == 1 and y != 0 or not b

# control flow
if x > 0:
    print('pos')
elif x == 0:
    print('zero')
else:
    print('neg')

while x > 0:
    x -= 1

for i in range(5):
    print(i)

# functions
def fact(n):
    if n <= 1:
        return 1
    return n * fact(n - 1)

# builtins
len([1,2,3])      # 3
range(1, 6, 2)    # [1, 3, 5]
int('42')         # 42
str(3.0)          # '3.0'
abs(-7)           # 7
```

---

## References

- [Read-Eval-Print Loop (REPL)](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) — Wikipedia
- [Abstract Syntax Tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) — Wikipedia
- [Tree-walking interpreter](https://en.wikipedia.org/wiki/Interpreter_(computing)#Abstract_syntax_tree_interpreters) — Wikipedia: Interpreter § AST interpreters
- [Recursive descent parser](https://en.wikipedia.org/wiki/Recursive_descent_parser) — Wikipedia
- [Operator-precedence parsing](https://en.wikipedia.org/wiki/Operator-precedence_parser) — Wikipedia
- Robert Nystrom, *Crafting Interpreters* (2021) — [craftinginterpreters.com](https://craftinginterpreters.com/) — chapters 7–13 (tree-walking interpreter in Java), chapters 14–30 (bytecode VM)
- Alfred V. Aho, Monica S. Lam, Ravi Sethi, Jeffrey D. Ullman, *Compilers: Principles, Techniques, and Tools*, 2nd ed. (2006) — §4.4 Top-down parsing; §2.8 Intermediate code generation
- [Python 3 Language Reference](https://docs.python.org/3/reference/index.html) — docs.python.org
- [Python 3 Built-in Functions](https://docs.python.org/3/library/functions.html) — docs.python.org
- [`libm` crate](https://github.com/rust-lang/libm) — `no_std`-compatible IEEE 754 maths functions (Rust)
- [IEEE 754-2019](https://en.wikipedia.org/wiki/IEEE_754) — floating-point arithmetic standard (Wikipedia overview)
- [Alloc crate (`no_std` heap)](https://doc.rust-lang.org/alloc/) — Rust standard alloc library used without std

---

*See also: [[Architecture and Boot]] for the cooperative main loop context; [[Misc Apps]] for other self-contained apps sharing the same app-dispatch mechanism; [[Utility Apps]] for the Calculator which also evaluates expressions but uses a simpler single-pass shunting-yard approach.*
