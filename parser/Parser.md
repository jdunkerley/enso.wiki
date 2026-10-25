# Enso's Parser

> **Status:** out of date. Much of this page is stale, and it is being
> rewritten.

The parser is one of the most crucial components of the Enso runtime in that
_all_ code that a user writes must be parsed. This means that a good parser is
fast, responsive, and lightweight; it shouldn't baulk at having thousands of
lines of code thrown at it.

Enso's parser, however, is very special. In order to support interactive use it
has to narrow down the scope of a syntax error as much as possible, while still
providing useful output for the compiler around the rest of the parse errors.
This feature makes it more complex than many common parsers, so making this work
while still preserving performance is of paramount importance.

The various components of the parser's design and architecture are described
below:

- [**Parser Architecture:**](Parser-Architecture) An overview of the architecture
  of the parser as a whole.
- [**Lexer:**](Parser-Lexer) The Enso lexer, responsible for tokenising the input
  stream of source code.
- [**Macro Resolution:**](Parser-Macro-Resolution) The system for defining and
  resolving macros on the token stream.
- [**AST:**](Parser-AST) The parser AST.
- [**Rust Parser Build:**](Rust-Parser-Build) How the parser reaches the engine
  (JNI and generated Java) and the GUI (WASM and generated TypeScript).
- [**Testing**](Parser-Testing) Testing the parser.

## Archive

These pages are upstream designs or notes that don't describe current code:

- [**Tech Analysis:**](Parser-Tech-Analysis) A brief overview of the reasons for
  the implementation technologies for the parser.
- [**Operator Resolution:**](Parser-Operator-Resolution) The system for resolving
  operator applications properly.
