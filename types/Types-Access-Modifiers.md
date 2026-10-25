# Access Modifiers

Everybody who ever maintained a large system knows
[encapsulation is essential](Semantics-Encapsulation). While we don't usually
like making things private in a programming language, it is sometimes necessary
to indicate that certain fields should not be touched (as this might break
invariants and such like). To this end, Enso provides an explicit mechanism for
access modification.

Enso targets large user base of _non-programmers_. They are mostly focused on
getting their job done and [encapsulation](Semantics-Encapsulation) of their
own code is the last thing that comes to their mind.

On the other hand, Enso supports and encourages creation of _sharable
libraries_. Maintainers of such libraries are likely to treat API design and its
backward compatibility seriously. As such they need a way to
[encapsulate](Semantics-Encapsulation) internals of their libraries and clearly
_differentiate public API_ and implementations details.

## Access Modification

_By default_ Enso elements (functions, types, methods) are _public_. One has to
use an access modifier to hide and [encapsulate](Semantics-Encapsulation) them.
The reasoning is: those who don't care can access everything they create
without any restriction. Those who care can make things `private` with an
additional effort.

Accessing any member under an access modifier is an error when performed from
another project. The check is enforced in two places:

- **At compile time.** `PrivateModuleAnalysis`, `PrivateConstructorAnalysis`
  and `PrivateSymbolsAnalysis` (in
  [`pass/analyse/`](https://github.com/jdunkerley/enso/tree/develop/engine/runtime-compiler/src/main/java/org/enso/compiler/pass/analyse))
  reject importing or exporting private modules, types that mix private and
  public constructors, and references to another project's private symbols that
  the compiler can resolve statically.
- **At runtime.** A method resolved dynamically, such as `obj.data`, panics with
  `Private_Access` when it is private and called from another project.

The runner's `--disable-private-check` switch _disables both checks_. It needs
IR caches off: the runner turns them off for you and refuses `--ir-caches`
alongside it. It may be useful for experimentation and tests (the build passes
it for test projects named `*_Internal_*_Tests`). However the general suggestion
is: Avoid using it in production.

## Private

Encapsulation is an effective _communication mechanism_ among _distributed
groups_ of developers. The `private` modifier hides implementation details from
clients of the API. The primary groups in the Enso case are those who _publish a
library_ and those who _consume such a library_.

As such Enso supports _library private_ encapsulation. To hide an element
(module, constructor, method) away from _library consumers_ prefix such an
element with the `private` keyword. A module is made private by a `private` line
at its start.

- **Types** cannot be marked `private`. To hide a type, put it in a private
  module.
- **Constructors** of one type must be all private or all public. Private
  constructors also make their fields' getters private, and another project
  cannot pattern match on them.
- **Conversions** (`from` methods) and foreign functions cannot be private.

[Semantics-Encapsulation](Semantics-Encapsulation) has the full rules and an
example.
