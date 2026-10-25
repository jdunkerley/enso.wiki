# Enso's Semantics

Much like we have specifications for the [syntax](Syntax) and the
[type system](Types) in Enso, we also need a specification of the
language semantics. These documents specify the executable semantics of the Enso
language.

This specification is broken down into the following sections:

- [**Bindings:**](Semantics-Bindings) The semantics of Enso's binding expressions.
- [**Dispatch:**](Semantics-Dispatch) The semantics of Enso's dispatch system.
- [**Errors:**](Semantics-Errors) The semantics of Enso's various error systems.
- [**Wrapped Errors:**](Semantics-Wrapped-Errors) The semantics of Enso's various
  error systems.
- [**Evaluation:**](Semantics-Evaluation) Enso's evaluation semantics, including
  those of suspended computations.
- [**Modules:**](Semantics-Modules) The semantics of Enso's modules.
- [**Encapsulation:**](Semantics-Encapsulation) The semantics of Enso's encapsulation
  system - access restriction.
- [**Numbers:**](Semantics-Numbers) Enso's number types and how they convert.
- [**Managed Resources:**](Semantics-Managed-Resources) Values whose clean-up the
  runtime manages.
- [**Tail Call Optimization:**](Semantics-Tail-Call-Optimization) How recursive
  calls in tail position run without growing the stack.

## Archive

These pages are upstream designs or notes that don't describe current code:

- [**Diagnostics:**](Semantics-Diagnostics) The semantics of Enso's executable
  compiler diagnostics.
- [**Scoping:**](Semantics-Scoping) Enso's scoping and identifier resolution rules.
