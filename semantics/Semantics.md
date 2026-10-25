# Enso's Semantics

These pages describe what Enso programs do when they run, as the engine
implements it today. [Types-in-Practice](Types-in-Practice) covers types, type
checks and method dispatch, and [Syntax-Reference](Syntax-Reference) covers the
syntax.

This specification is broken down into the following sections:

- [**Bindings:**](Semantics-Bindings) The semantics of Enso's binding
  expressions.
- [**Errors:**](Semantics-Errors) Dataflow errors, panics and warnings.
- [**Wrapped Errors:**](Semantics-Wrapped-Errors) Error wrappers such as
  `Map_Error`, and how `Error.catch` unwraps them.
- [**Evaluation:**](Semantics-Evaluation) Enso's evaluation semantics: strict by
  default, with suspended (`~`) arguments.
- [**Modules:**](Semantics-Modules) The semantics of Enso's modules.
- [**Encapsulation:**](Semantics-Encapsulation) The semantics of Enso's
  encapsulation system - access restriction.
- [**Numbers:**](Semantics-Numbers) Enso's number types and how they convert.
- [**Managed Resources:**](Semantics-Managed-Resources) Values whose clean-up
  the runtime manages.
- [**Tail Call Optimization:**](Semantics-Tail-Call-Optimization) How recursive
  calls in tail position run without growing the stack.

Method dispatch is described on
[Types-Dynamic-Dispatch](Types-Dynamic-Dispatch).

## Archive

These pages are upstream designs or notes that don't describe current code:

- [**Diagnostics:**](Semantics-Diagnostics) The semantics of Enso's executable
  compiler diagnostics.
- [**Scoping:**](Semantics-Scoping) Enso's scoping and identifier resolution
  rules.
