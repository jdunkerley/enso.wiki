# Enso's Syntax

When working with a programming language, the syntax is the first thing that a
user encounters. This makes it _utterly integral_ to how users experience the
language, and, in the case of Enso, the tool as a whole.

Enso code has two representations: the textual source and the visual graph in
the IDE. Both are views of the same program, and the IDE edits the text through
the same parser that the engine uses. The design of the language's syntax
therefore has to work for both, and these pages explain both the _what_ of
Enso's syntax and, where it prevents a mistake, the _why_.

Enso does not separate the syntax of its type and value levels: a type is an
ordinary value, and a type expression such as `Integer | Text` is written with
the same operators as any other expression.

The various components of Enso's syntax are described below:

- [**Syntax Reference:**](Syntax-Reference) The syntax as the parser accepts it
  today. Start here; where another page disagrees, this one is right.
- [**Encoding:**](Syntax-Encoding) The source encoding of Enso files.
- [**Naming:**](Syntax-Naming) The naming of Enso language constructs.
- [**Layout Rules:**](Syntax-Layout) The layout rules for Enso code.
- [**Literals:**](Syntax-Literals) The syntax for Enso literals.
- [**Comments:**](Syntax-Comments) The syntax for writing comments in Enso.
- [**Imports and Exports:**](Syntax-Imports) The syntax and rules for importing
  modules and exporting module functions.
- [**Assignment:**](Syntax-Assignment) The syntax for various forms of assignment
  expression in Enso.
- [**Top-Level Syntax:**](Syntax-Top-Level) The syntax at the top-level of an Enso
  file.
- [**Functions:**](Syntax-Functions) The syntax for writing functions in Enso.
- [**Function Parameters:**](Syntax-Function-Parameters) The syntax for function
  parameters in Enso.
- [**Types and Type Signatures:**](Syntax-Types) The syntax for writing types and
  type signatures in Enso.
- [**Conversions:**](Syntax-Conversions) The syntax of special _conversion
  functions_ in Enso.

## Archive

These pages are upstream designs or notes that don't describe current code:

- [**Macros:**](Syntax-Macros) The syntax for writing macros in Enso.
- [**Field Access:**](Syntax-Projections) The syntax for working with fields of
  data types in Enso.
