# Rust Style Guide

The Rust code is the parser and its building blocks: the crates under
[`lib/rust/`](https://github.com/jdunkerley/enso/tree/develop/lib/rust) and the
parser's WASM shim in `app/rust-ffi/`. All are members of the workspace in the
root `Cargo.toml`. How they are built is on
[Rust-Parser-Build](Rust-Parser-Build).

## The tools decide

- **rustfmt** lays out the code, with the repo-wide
  [`rustfmt.toml`](https://github.com/jdunkerley/enso/blob/develop/rustfmt.toml):
  100 columns, 4-space indent, `use_small_heuristics = "Max"`, one parameter per
  line once a signature wraps (`fn_params_layout = "Tall"`), and imports sorted
  within each group. Do not hand-format against it.
- **The toolchain is stable**, pinned in
  [`rust-toolchain.toml`](https://github.com/jdunkerley/enso/blob/develop/rust-toolchain.toml)
  with its `clippy` and `rustfmt` components. Rustup installs it the first time
  `cargo` runs. Code must build on it; nightly is only for the opt-in `nightly`
  feature (see [Tests and benchmarks](#tests-and-benchmarks)).
- **Workspace lints** in the root `Cargo.toml` (`[workspace.lints]`) apply to
  every crate that sets `[lints] workspace = true`, as all of them do.
- **clippy** reads
  [`clippy.toml`](https://github.com/jdunkerley/enso/blob/develop/clippy.toml).
  No CI job runs it, and `develop` carries warnings. Keeping your change
  clippy-clean is the convention all the same.

```bash
cargo fmt                    # format
cargo fmt -- --check         # what CI checks (wasm-checks)
cargo test --workspace       # what CI runs (wasm-checks)
cargo clippy --workspace     # not in CI; keep your change clean
```

`rustfmt.toml`'s `edition` must match the crates' edition. `cargo fmt` passes
each crate's edition on the command line, so a stale value only shows up when
you run a bare `rustfmt`.

## File layout

Crate roots and most modules start with a `//!` module doc comment. Then come
the imports, in groups separated by a blank line. rustfmt sorts within a group
but does not create groups, so keep them yourself:

1. the crate's prelude: `use crate::prelude::*;` (or `use enso_prelude::*;` in a
   crate without its own);
2. glob imports from this crate;
3. single items from this crate;
4. everything else (`std`, external crates).

```rust
use crate::prelude::*;
use crate::source::*;
use crate::syntax::*;

use crate::source::code::Length;
use crate::source::code::Location;

use std::str;
```

Import one item per `use` line, as above. Some files group with braces
(`use crate::syntax::{Finish, Tree};`); both pass rustfmt.

Divide a file into sections, one per concept (a type and its impls), with a
banner. Almost every file in `lib/rust` has them:

```rust
// =================
// === Constants ===
// =================
```

A sub-section inside one uses a single line: `// === Sub Section ===`.

A crate's `lib.rs` lists its extra lint settings under a
`// === Non-Standard Linter Configuration ===` comment, after the module docs
(see
[`parser/src/lib.rs`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/src/lib.rs)).
Most crates set `#![warn(missing_docs)]` there.

## Naming

- Types use `UpperCamelCase`; functions, variables and modules use `snake_case`.
  An acronym is one word: `get_uuid`, `Uuid`.
- Getters usually have no `get_` prefix; setters have a `set_` prefix.
- Names are descriptive. Use one-letter names only where nothing better exists
  (lifetimes, closures over an obvious value).
- Use American English spelling.
- A crate that can be published is named `enso-…` (`enso-parser`,
  `enso-prelude`).

A module that exports traits for glob import puts them in a `traits` sub-module,
which the parent re-exports (`pub use traits::*;`), as in
[`parser/src/source.rs`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/src/source.rs).

## Comments

- **Document everything public** with a `///` doc comment: a one-line summary,
  then any detail a caller needs that the types do not show. `missing_docs`
  warns where it is on. Link other items with ``[`Name`]``.
- Do not document parameters one by one; rustdoc has no syntax for it. Explain
  them in the prose when needed.
- A doc comment says what the item is and does, not how it is implemented.
  Explain an implementation choice in a `//` comment next to the code.
- An `unsafe` function or `#[allow(unsafe_code)]` item gets a `# Safety` section
  saying what the caller must guarantee, as in
  [`parser/jni/src/lib.rs`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/jni/src/lib.rs).
- `TODO` comments say what is missing and why; link the issue if there is one.
- Commented-out code needs a reason, or should be deleted.

## Program design

- **Avoid `unsafe`.** The workspace warns on `unsafe_code`. The JNI entry points
  and two spots in the parser allow it, each with a comment saying why it is
  sound. Keep an unsafe block as small as possible.
- **Do not panic on input.** The parser accepts any text and reports problems in
  the tree. Reserve `unwrap`, `expect` and `assert!` for broken invariants, that
  is, bugs.
- **No new warnings.** Fix a warning rather than allowing it. Where it cannot be
  fixed, allow it on the smallest item and say why in a comment.
- Prefer named intermediate values to one long expression.
- New dependencies get their version in the root `Cargo.toml`
  (`[workspace.dependencies]`), and the crate references it with
  `{ workspace = true }`.

## Tests and benchmarks

- Unit tests go in a `#[cfg(test)] mod tests` beside the code. Integration tests
  go in a crate's `tests/` folder, such as
  [`parser/debug/tests/parse.rs`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/debug/tests/parse.rs),
  which compares parser output, printed as S-expressions, with `insta` inline
  snapshots. A change to the parser's output should come with a case there.
- CI also runs the parser's tests in a browser through `wasm-pack test` (the
  `wasm-checks` workflow).
- Benchmarks use the unstable `test` crate, so they sit behind the `nightly`
  feature of `enso-parser` and `enso-parser-debug`
  (`#![cfg_attr(feature = "nightly", feature(test))]`). They need a nightly
  toolchain and are not built by default. Benchmark a release build, never a
  debug one.

## When you change the AST

The parser's AST is a contract with the engine and the GUI. A change needs the
Java bindings regenerated and the WASM rebuilt. See
[Rust-Parser-Build](Rust-Parser-Build) and
[`lib/rust/parser/CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/CLAUDE.md).
