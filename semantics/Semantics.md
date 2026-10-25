# Enso's Semantics

Much like we have specifications for the [syntax](Syntax) and the
[type system](Types) in Enso, we also need a specification of the
language semantics. These documents specify the executable semantics of the Enso
language.

> The actionables for this section are:
>
> - As we make more semantic determinations about the language these should be
>   written down here.

This specification is broken down into the following sections:

- [**Bindings:**](Semantics-Bindings) The semantics of Enso's binding expressions.
- [**Diagnostics:**](Semantics-Diagnostics) The semantics of Enso's executable
  compiler diagnostics.
- [**Dispatch:**](Semantics-Dispatch) The semantics of Enso's dispatch system.
- [**Errors:**](Semantics-Errors) The semantics of Enso's various error systems.
- [**Wrapped Errors:**](Semantics-Wrapped-Errors) The semantics of Enso's various
  error systems.
- [**Evaluation:**](Semantics-Evaluation) Enso's evaluation semantics, including
  those of suspended computations.
- [**Modules:**](Semantics-Modules) The semantics of Enso's modules.
- [**Scoping:**](Semantics-Scoping) Enso's scoping and identifier resolution rules.
- [**Encapsulation:**](Semantics-Encapsulation) The semantics of Enso's encapsulation
  system - access restriction.
