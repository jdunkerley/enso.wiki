# Enso's Syntax

When working with a programming language, the syntax is the first thing that a
user encounters. This makes it _utterly integral_ to how users experience the
language, and, in the case of Enso, the tool as a whole.

Enso is a truly novel programming language in that it doesn't have _one_ syntax,
but instead has two. These syntaxes are dual: visual and textual. Both are
first-class, and are truly equivalent ways to represent and manipulate the
program. To that end, the design of the language's syntax requires careful
consideration, and this document attempts to explain both the _what_, of Enso's
syntax, but also the _why_.

Furthermore, Enso is novel in the fact that it does not enforce any artificial
restriction between the syntaxes of its type and value levels: they are one and
the same. This enables a staggering level of uniformity when programming in the
language, allowing arbitrary computations on types, because in a
dependently-typed world, they are just values.

The various components of Enso's syntax are described below:

- [**Syntax Reference:**](Syntax-Reference) The syntax as the parser accepts it
  today. Start here; where another page disagrees, this one is right.
- [**Encoding:**](Syntax-Encoding) The source encoding of Enso files.
- [**Naming:**](Syntax-Naming) The naming of Enso language constructs.
- [**Layout Rules:**](Syntax-Layout) The layout rules for Enso code.
- [**Imports and Exports:**](Syntax-Imports) The syntax and rules for importing
  modules and exporting module functions.
- [**Literals:**](Syntax-Literals) The syntax for Enso literals.
- [**Assignment:**](Syntax-Assignment) The syntax for various forms of assignment
  expression in Enso.
- [**Types and Type Signatures:**](Syntax-Types) The syntax for writing types and
  type signatures in Enso.
- [**Top-Level Syntax:**](Syntax-Top-Level) The syntax at the top-level of an Enso
  file.
- [**Functions:**](Syntax-Functions) The syntax for writing functions in Enso.
- [**Function Parameters:**](Syntax-Function-Parameters) The syntax for function
  parameters in Enso.
- [**Conversions:**](Syntax-Conversions) The syntax of special _conversion
  functions_ in Enso.
- [**Comments:**](Syntax-Comments) The syntax for writing comments in Enso.

## Archive

These pages are upstream designs or notes that don't describe current code:

- [**Macros:**](Syntax-Macros) The syntax for writing macros in Enso.
- [**Field Access:**](Syntax-Projections) The syntax for working with fields of
  data types in Enso.
