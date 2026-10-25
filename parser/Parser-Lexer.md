# Lexer

The lexer is
[`lib/rust/parser/src/lexer.rs`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/src/lexer.rs),
hand-written. It reads the source `&str` once, from left to right, with one
character of lookahead and no backtracking. It produces tokens and also
decides the block structure from indentation, so nothing after it needs to
measure whitespace.

It accepts any input. Something it cannot classify, such as a stray backtick,
becomes an `Invalid` token, and later stages report the error. That keeps the
GUI working on half-typed code.

For where the lexer sits in the pipeline, see
[Parser-Architecture](Parser-Architecture). For what each token means in the
language, see [Syntax-Reference](Syntax-Reference).

## Output

The lexer does not build a token list. It is generic over a consumer and calls
it as it goes:

| Trait                    | Called with                                      |
| ------------------------ | ------------------------------------------------ |
| `TokenConsumer`          | every ordinary token                             |
| `NewlineConsumer`        | each line break                                  |
| `BlockHierarchyConsumer` | `start_block` and `end_block`                    |
| `GroupDelimiterConsumer` | `(` and `)`, as `open_group` and `close_group`   |

In the parser the consumer is the macro resolver. `lexer::run` collects into a
`Vec<Token>` instead, writing block events as zero-width `BlockStart` and
`BlockEnd` tokens. The `lexer` binary of `enso-parser-debug` prints that list:

```bash
echo 'main = 1 + 2' | cargo run -p enso-parser-debug --bin lexer
```

## Tokens

A token (`Token<'s, T>` in `src/syntax/token.rs`) has three parts: its left
offset (the whitespace before it), its code, and a variant. The variants are
listed in `with_token_definition!` in `token.rs`. The lexer produces:

| Input                               | Token variants                                              |
| ----------------------------------- | ----------------------------------------------------------- |
| identifier                          | `Ident`, or `Wildcard` for `_`                              |
| `private`                           | `PrivateKeyword`                                            |
| operator characters                 | `Operator`, or one of the special operator variants below   |
| `...`                               | `SuspendedDefaultArguments`                                 |
| digits; `0b`, `0o`, `0x`            | `Digits`; `NumberBase` followed by `Digits` with its base   |
| `(` `[` `{` and `)` `]` `}`         | `OpenSymbol`, `CloseSymbol`                                 |
| `"..."`, `'...'`, `"""`, `'''`      | `TextStart`, `TextSection`, `TextEscape`, `TextEnd`, ...    |
| line break, with any `#` comment    | `Newline`                                                   |
| anything else                       | `Invalid`                                                   |

**Identifiers** are runs of anything that is not whitespace or an operator
character, so non-ASCII names work. A trailing run of `'` is the identifier's
`lift_level`. The `Ident` variant also records whether the name starts with
`_` (`is_free`) or with an uppercase letter (`is_type`). `_` on its own is a
`Wildcard`.

**Keywords.** `private` is the only word the lexer treats as a keyword. `type`,
`foreign`, `case`, `of` and `all` come out as plain identifiers, and the macro
resolver or the statement parser retags them as `TypeKeyword` and so on when
they appear in the right place.

**Operators** are maximal runs of `! $ % & * + , - . / : ; < = > ? @ \ ^ | ~`,
with three exceptions: a run starting with `.` is only dots, a run starting
with `=` is only `=`, and `:`, `,` and `\` always stand alone. `+-` is split
into `+` and a `NegationOperator`. `analyze_operator` then gives the
syntactically special operators their own variants: `=`
(`AssignmentOperator`), `:`, `->`, `,`, `.`, `..` (`AutoscopeOperator`), `@`,
`~` and `\`. Everything else is `Operator`; its precedence is looked up later
by `analyze_non_syntactic_operator`, also in `lexer.rs`.

**Numbers.** The lexer reads only digit runs: decimal digits with single `_`
separators, or a base prefix and its digits. Fractions such as `1.5` and
negative numbers are assembled by the expression parser.

**Text.** `"` opens raw text and `'` opens interpolated text. Two quotes
together are an empty literal. Three or more open a text block, whose content
is the following lines indented deeper than the block the quotes are in. In
interpolated text, `\` starts an escape (`TextEscape` carries the decoded
codepoint) and a backtick opens a splice. Inside a splice the lexer goes back
to lexing code, keeping the text state on a stack, and the closing backtick
returns to the text. Escapes and splices are not recognised in raw text.

**Comments.** A `#` comment runs to the end of the line and becomes part of
that line's `Newline` token, so it never reaches the parser as a separate
token but still survives in the tree. `##` starts a documentation comment,
which is lexed like a text block: its text is the rest of the line plus every
following line indented deeper. The statement parser attaches it to the next
definition.

## Offsets and positions

Whitespace is never a token. The lexer reads the spaces after each token and
stores them as the left offset of the next one. An `Offset` (in
`src/source/span.rs`) holds the whitespace as `Code` and its visible width as
a `VisibleOffset`. A space counts 1 column, a tab 4, and the other Unicode
space characters 1 each (`space_char_visible_size`).

Every `Code` (`src/source/code.rs`) records where it starts as a `Location`:
the offset in UTF-8 bytes and in UTF-16 code units, the line, and the UTF-16
column. The lexer keeps all four up to date as it reads (`next_input_char`).
CR, LF and CRLF all end a line.

## Layout and blocks

The lexer tracks indentation with a current block indent and a stack of the
enclosing ones (`LexerState`). After a run of line breaks it looks at the
visible offset of the next line's first token:

- **Deeper** than the current block: it calls `start_block` and pushes the
  new level. Any increase opens a block; there is no fixed indent width.
- **Shallower**: it calls `end_block` for each level the line has left. A line
  that falls between two levels stays in the inner block rather than closing
  it.
- **Equal**: nothing changes.

The block events go out before the line's `Newline` tokens. Blank and
whitespace-only lines are consumed with the run of line breaks, so they never
open or close a block.

Two edge cases: if the first line of the input is indented, the lexer opens a
block at that indent before the first token. At the end of the input it
closes every open block, and any trailing whitespace is attached to a final
zero-width `Newline` token, so the source can still be printed back.

Text blocks and doc comments do their own indentation tracking (the
`MultilineText` state). Their lines do not open blocks.

## Changing the lexer

- Add a test to the `tests` module at the bottom of `lexer.rs`. Most use
  `test_lexer` with the expected token list, or `lex_and_validate_spans`,
  which checks that the tokens' offsets and lengths cover the input exactly.
- Add a parser snapshot test too, since most lexer changes show up in the
  tree. See [Parser-Testing](Parser-Testing).
- A new token variant is an AST change: the generated Java and TypeScript
  must follow. See
  [Rust-Parser-Build](Rust-Parser-Build#changing-the-ast).

There are micro-benchmarks in the `benches` modules of `lexer.rs` and
`lib.rs`. They need the `nightly` feature and a nightly compiler (the repo
pins a stable one in `rust-toolchain.toml`):

```bash
cargo +nightly bench -p enso-parser --features nightly
```

For a rough whole-parser timing on real code, the `bench_parse` binary of
`enso-parser-debug` parses the files named on its command line and prints the
total time.
