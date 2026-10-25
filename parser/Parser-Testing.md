# Snapshot Tests

The parser's main tests are a set of snapshot tests, in the `enso-parser-debug`
crate (`lib/rust/parser/debug/tests/parse.rs`). These tests cover the Rust
parser itself; the backend and frontend each have integration tests within
their own testing frameworks. For the other test layers (unit tests, the WASM
test, the JVM and GUI tests, fuzzing) and their commands, see
[Rust-Parser-Build](Rust-Parser-Build#testing).

## Running the Tests

The tests can be run with `cargo test -p enso-parser-debug`. In CI they run as
part of `cargo test --workspace` in the WASM Checks workflow, which runs on
pull requests that change Rust code.

## Updating the Tests

The tests use the Insta snapshot testing framework. Each test parses a snippet
and compares an S-expression dump of the tree with an inline snapshot, the
`@"..."` string next to it in `parse.rs`. When expected test results have
changed, Insta can be used to update the test files.

First Insta must be installed:

`cargo install cargo-insta`

Then, to review the changes in test case results:

`cargo insta test -p enso-parser-debug --review`
