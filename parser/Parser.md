# Enso's Parser

Every piece of Enso code goes through one parser, written in Rust in
[`lib/rust/parser`](https://github.com/jdunkerley/enso/tree/develop/lib/rust/parser).
The engine loads it as a JNI library and the GUI loads it as WASM, so both see
exactly the same tree.

The parser never fails. Code the user is still typing has to produce a tree,
so a syntax error becomes an `Invalid` node wrapping the input it could not
make sense of, and the rest of the file parses normally. The tree is also
lossless: every character of the input, whitespace and comments included,
lives in some token, so the GUI can print the source back exactly.

## Where to start

- [**Parser Architecture:**](Parser-Architecture) The pipeline from source text
  to tree: lexing, macro resolution, statements and operator precedence, and
  the `Tree` and `Token` types with their spans and offsets.
- [**Lexer:**](Parser-Lexer) The hand-written lexer: tokens, the offset model,
  and how indentation becomes blocks.
- [**Macro Resolution:**](Parser-Macro-Resolution) The built-in macros
  (`if`/`then`/`else`, `case`/`of`, imports, ...) and how the resolver matches
  them.
- [**Syntax Reference:**](Syntax-Reference) The language as the parser
  accepts it. Read this for what a construct means; the pages above say how
  it is parsed.
- [**Rust Parser Build:**](Rust-Parser-Build) How the parser reaches the
  engine (JNI and generated Java) and the GUI (WASM and generated TypeScript),
  and what to do after changing the AST.
- [**Testing:**](Parser-Testing) The snapshot tests and how to update them.

The crate's own guide is
[`lib/rust/parser/CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/CLAUDE.md),
and each sub-crate (`jni`, `generate-java`, `debug`, `macros`, `schema`) has
one too.

## Looking at parser output

The `enso-parser-debug` crate has small command-line tools. Each reads Enso
source on standard input:

| Binary              | Prints                                                    |
| ------------------- | --------------------------------------------------------- |
| `enso-parser-debug` | The tree as an S-expression, after checking its spans     |
| `lexer`             | The token stream                                          |
| `json_ast`          | The tree as JSON                                          |
| `check_syntax`      | Syntax errors and warnings (also takes file arguments)    |

```bash
echo 'main = 1 + 2' | cargo run -p enso-parser-debug --bin enso-parser-debug
```

To check that a parser refactor changes nothing, dump every `.enso` file in
the repository on both branches and compare. Run it from the repository root:

```bash
./lib/rust/parser/debug/tools/parse_all_enso_files.sh > branch.ast
git checkout develop
./lib/rust/parser/debug/tools/parse_all_enso_files.sh > develop.ast
diff develop.ast branch.ast
```

## Archive

These pages are upstream designs or notes that don't describe current code:

- [**Tech Analysis:**](Parser-Tech-Analysis) A brief overview of the reasons for
  the implementation technologies for the parser.
- [**Operator Resolution:**](Parser-Operator-Resolution) The system for resolving
  operator applications properly.
