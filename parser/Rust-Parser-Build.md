# Rust Parser Build

The Enso parser is written in Rust, in
[`lib/rust/parser`](https://github.com/jdunkerley/enso/tree/develop/lib/rust/parser).
It has two consumers, and each gets it a different way:

- **The engine (JVM)** loads a JNI shared library, `enso_parser`, and reads
  the AST with Java classes generated from the Rust types.
- **The GUI (browser)** loads a WASM build, `rust-ffi`, and reads the AST with
  TypeScript generated from the same Rust types.

In both cases the parser returns the AST as a serialized byte buffer, not as
objects. The generated code on the other side deserializes it. So the Rust AST
types are a contract, and any change to them has to be carried to both sides.

Cargo is used only for the parser. You rarely run it by hand: sbt builds the
JNI library and the Java, and `corepack pnpm install` builds the WASM and the
TypeScript. The toolchain is pinned in `rust-toolchain.toml`. For the pipeline
inside the parser (lexer, macros, operator resolution), read the module docs
at the top of
[`src/lib.rs`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/src/lib.rs).

## The crates

All are members of the workspace in the root
[`Cargo.toml`](https://github.com/jdunkerley/enso/blob/develop/Cargo.toml).
Each has its own `CLAUDE.md`.

| Crate                       | Path                                      | What it is                                                       |
| --------------------------- | ----------------------------------------- | ---------------------------------------------------------------- |
| `enso-parser`               | `lib/rust/parser`                         | The parser. The AST is `Tree` and `Token` in `src/syntax/`.      |
| `enso-parser-jni`           | `lib/rust/parser/jni`                     | The JNI `cdylib` the engine loads.                               |
| `enso-parser-generate-java` | `lib/rust/parser/generate-java`           | Generates the Java AST classes and deserializers.                |
| `enso-parser-schema`        | `lib/rust/parser/schema`                  | Writes the AST's metamodel as JSON, for the TypeScript codegen.  |
| `enso-parser-debug`         | `lib/rust/parser/debug`                   | Debug CLIs (`check_syntax`, `json_ast`, ...) and snapshot tests. |
| `enso-parser-fuzz`          | `lib/rust/parser/debug/fuzz`              | AFL fuzz harness.                                                |
| `enso-parser-macros`        | `lib/rust/parser/macros`                  | Proc-macros used only by the parser.                             |
| visitor derive              | `lib/rust/parser/src/syntax/tree/visitor` | Derives visitors over `Tree` (`debug` feature).                  |
| `enso-reflect`              | `lib/rust/reflect`                        | `#[derive(Reflect)]`: runtime descriptions of Rust types.        |
| `enso-metamodel`            | `lib/rust/metamodel`                      | Turns those descriptions into Java (`java` feature) and more.    |
| `enso-prelude`              | `lib/rust/prelude`                        | Shared prelude (`use enso_prelude::*`).                          |
| `enso-zst`                  | `lib/rust/zst`                            | Zero-sized type helper, a clearer `PhantomData`.                 |
| `enso-macro-utils`          | `lib/rust/macro-utils`                    | Helpers for writing proc-macros.                                 |
| `rust-ffi`                  | `app/rust-ffi`                            | The `wasm-bindgen` wrapper the GUI loads.                        |

## The JVM path

**The library.** `enso-parser-jni` builds a `cdylib` named `enso_parser`
(`libenso_parser.so`, `enso_parser.dll` or `libenso_parser.dylib`). Its
functions implement the `native` methods of
[`Parser.java`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/generate-java/java/org/enso/syntax2/Parser.java)
(`parseModule`, `parseBlock`, `parseModuleLazy`, ...). Keep the two in step.

**How sbt builds it.** The sbt project `syntax-rust-definition` lives in
`lib/rust/parser` and is the Java module `org.enso.syntax`. Its task
`generateRustParserLib` (in
[`build.sbt`](https://github.com/jdunkerley/enso/blob/develop/build.sbt)) calls
[`project/Cargo.scala`](https://github.com/jdunkerley/enso/blob/develop/project/Cargo.scala),
a thin wrapper that runs `cargo` and logs failures:

```bash
cargo build -p enso-parser-jni --profile <dev|release> \
  --target-dir lib/rust/parser/target/rust/parser-jni
```

- The profile is `release` only when `ENSO_RELEASE_MODE=true`.
- On Linux it builds for `x86_64-unknown-linux-musl`, adding the target with
  `rustup` and turning off static CRT, so the library has no glibc dependency.
- It reruns when `lib/rust/parser/src` or `jni/src` changes, when the library
  is missing, or always under `CI`.

The library is copied to `lib/rust/parser/target/rust/parser-jni/`, and the
distribution build copies it from there into the engine's `component/`
directory (`project/DistributionPackage.scala`). It is kept out of the
module's jar.

**How the engine loads it.** `Parser.java` first tries
`System.loadLibrary("enso_parser")`. If that fails, it walks up from its own
jar looking for `component/<library>`, which finds it in a distribution. Then
it walks up from the jar, and from the working directory, looking for
`target/rust/parser-jni/<library>`, which finds it in a dev checkout. The
engine calls it through
[`EnsoParser.java`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-parser/src/main/java/org/enso/compiler/core/EnsoParser.java),
and
[`TreeToIr.java`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-parser/src/main/java/org/enso/compiler/core/TreeToIr.java)
turns the tree into the compiler's IR. The JVM-hosted ydoc server uses the same
library: `ParserPolyfill` in `lib/java/ydoc-polyfill` exposes it to JavaScript
in place of `rust-ffi`.

**The generated Java.** `enso-parser-generate-java` reflects
`enso_parser::syntax::Tree` with `enso-reflect`, maps it through
`enso-metamodel`'s Java backend, and writes one `.java` file per class (`Tree`,
`Token` and their variants) with their deserializers. sbt's
`generateParserJavaSources` task runs it into the project's managed sources,
`lib/rust/parser/target/src_managed/main/org/enso/syntax2/`. Nothing generated
is checked in. The hand-written support classes (`Parser`, `Message`,
`Either`, ...) are in `lib/rust/parser/generate-java/java/`.

The task reruns only when `lib/rust/parser/src` or `generate-java/src`
changes. It does not watch `lib/rust/metamodel` or `lib/rust/reflect`, so
after editing only those, clean the project
(`sbt syntax-rust-definition/clean`) to force a regeneration. To generate by
hand:

```bash
cargo run -p enso-parser-generate-java \
  --bin enso-parser-generate-java -- <out-dir>
```

## The WASM path

[`app/rust-ffi`](https://github.com/jdunkerley/enso/tree/develop/app/rust-ffi)
wraps the parser with `wasm-bindgen`. It exports `parse_module` and
`parse_block`, which return the serialized AST as bytes, and
`is_ident_or_operator`, `self_arg_separator` and `is_numeric_literal`.

[`build-wasm.mjs`](https://github.com/jdunkerley/enso/blob/develop/app/rust-ffi/build-wasm.mjs)
adds the `wasm32-unknown-unknown` target, installs the pinned `wasm-bindgen`
CLI if needed, runs `cargo build -p rust-ffi --target wasm32-unknown-unknown
--release`, and writes the bindings to `app/rust-ffi/dist/` (git-ignored). It
skips the build when a hash of its inputs (`lib/rust`, the crate, `Cargo.lock`,
`rust-toolchain.toml`) is unchanged; set `ENSO_FORCE_WASM_BUILD=1` to force it.
The `wasm-bindgen` crate is pinned exactly in `app/rust-ffi/Cargo.toml` and
must match `WASM_BINDGEN_VERSION` in `build-wasm.mjs` and the
`wasm-bindgen-cli` version in `gui-checks.yml`, `ide-packaging.yml` and
`release.yml`. Bump them together; `git grep` the old version.

**The TypeScript codegen.** `app/ydoc-shared/generate-ast.mjs` runs
`cargo run -p enso-parser-schema` to write the AST metamodel as JSON, then
compiles and runs
[`app/ydoc-shared/parser-codegen`](https://github.com/jdunkerley/enso/tree/develop/app/ydoc-shared/parser-codegen)
on it. The output is `app/ydoc-shared/src/ast/generated/ast.ts` (git-ignored):
TypeScript classes that read the AST straight from the buffer.
`src/ast/parse.ts` calls `parse_module` and hands the bytes to
`RawAst.Tree.read`. It also skips when its inputs are unchanged; set
`ENSO_FORCE_AST_GEN=1` to force it.

`corepack pnpm install` runs both, WASM first, through
`internal/postinstall.mjs`. To rerun them on their own:

```bash
corepack pnpm --filter rust-ffi run build-wasm
corepack pnpm --filter ydoc-shared run generate-ast
```

## Changing the AST

1. Change the types in `lib/rust/parser/src/syntax/` (`tree.rs`, `token.rs`)
   and the parser code that builds them.
2. Update the snapshot tests in `lib/rust/parser/debug/tests/parse.rs` and run
   `cargo test --workspace`.
3. Rebuild the engine side. `sbt syntax-rust-definition/compile` regenerates
   the Java; the JNI library is a resource generator, so it is rebuilt by
   anything that packages the module, such as `sbt runtime-parser/test`.
   Update `TreeToIr.java` for the new shape and run that test.
4. Rebuild the GUI side: run `build-wasm` and `generate-ast` (above). Update
   the code in `app/ydoc-shared/src/ast/` that reads the changed nodes, then
   run `corepack pnpm --filter ydoc-shared run test:unit`.
5. If the JVM-hosted ydoc server must see a new `rust-ffi` export, add it to
   `ParserPolyfill` and its `parser.js` too.

Ship all of it in one PR: the engine and GUI break if either side lags.

**Generated Java changes order for no reason.** The Java is reproducible for
identical inputs, but the order of its declarations is not stable across a
`rustc` bump or a bump of any crate the parser depends on. The codegen keys
its maps on `std::any::TypeId`, whose hash changes with the compiler and the
crate versions. Expect such a diff, and check it is a pure permutation before
treating it as a real change:

```bash
sort Token.java | sha256sum   # compare between the two outputs
```

Line counts and the set of classes should match too, and so should the
`switch` on the serialization discriminant.

## Testing

| What                     | Command                                               |
| ------------------------ | ----------------------------------------------------- |
| All Rust tests           | `cargo test --workspace`                              |
| Snapshot tests only      | `cargo test -p enso-parser-debug`                     |
| The parser under WASM    | `wasm-pack test --headless --firefox lib/rust/parser` |
| JVM parser tests         | `sbt runtime-parser/test`                             |
| Parse every `.enso` file | `sbt checkEnsoSyntax`                                 |
| GUI AST tests            | `corepack pnpm --filter ydoc-shared run test:unit`    |

- **Unit tests** sit in `#[cfg(test)]` modules in `lib/rust/parser/src/`.
- **Snapshot tests** are in `lib/rust/parser/debug/tests/parse.rs`. They use
  inline `insta` snapshots of an S-expression dump. See
  [Parser-Testing](Parser-Testing) for updating them with `cargo insta`.
- **The WASM test** is the serializer's recursion-limit test in
  `src/format.rs`, run in a browser.
- **The JVM tests** are `EnsoParserTest`, `EnsoParserMultiThreadedTest` and
  `ParserDependenciesTest` in `engine/runtime-parser/src/test/java/`.
- **Format self-tests:** `--bin java-tests` of `enso-parser-generate-java`
  prints `GeneratedFormatTests.java`, which checks that the Java deserializers
  read what Rust wrote. CI compiles and runs it.
- **Fuzzing:** see `lib/rust/parser/debug/fuzz/CLAUDE.md`.

In CI, `wasm-checks.yml` runs `cargo test --workspace`, `cargo fmt -- --check`
and the `wasm-pack` test, all on Linux. There is no clippy job, so a clean
`cargo clippy` is up to you. The format self-tests and `runtime-parser/test`
run in the JVM Tests job of `engine-checks-platform.yml`.
