# Operator Resolution

> **Status:** design (not implemented). Read it for ideas, not for how Enso
> works today.

Operator resolution is the process of resolving applications of operators into
specific nodes on the AST.

## Resolution Algorithm

The operator resolution process uses a version of the classic
[shunting-yard algorithm](https://en.wikipedia.org/wiki/Shunting-yard_algorithm)
with modifications to support operator sections.
