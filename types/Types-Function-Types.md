# Function Types

> **Status:** design (not implemented). Read it for ideas, not for how Enso
> works today.

As a functional programming language, the type of functions in Enso (`->`) is
key. There are a few things that should be noted about functions in Enso.

## Scoping

Enso's scoping rules should be fairly familiar to most other programming
languages, as it uses standard lexical scoping with shadowing. However, there
are a few unique points to keep in mind:

- There is no separation between the type and term levels. This means that, for
  a given lexical scope, type, function and lambda variables exist in the same
  name space.
- This means that if different names are used on the type and value level to
  refer to the same entity, both names are valid.
- Name clashes between different entities are not allowed.
- Shadowing between different lexical scopes occurs as standard.
- Shadowing in the same lexical scope may only occur in a chain of lambdas, and
  in such a case the shadowed variables must unify.
- Variables from the body are accessible in the type signature.
- Variables from the type signature are accessible in the body.

Scope lookup proceeds from the function body outwards, as is standard for
lexical scoping. For a detailed discussion of scoping, please see
[the scoping documentation](Semantics-Scoping).

## Function Composition

Enso introduces a function composition operator which composes functions after
all arguments have been applied. This operator is `>>` (and its backwards cousin
`<<`). It takes a function `f` with `n` arguments, and a function `g` with `m`
arguments, and the result consumes `n` arguments, applies them to `f`, and then
applies the result of that plus any additional arguments to `g`.

> [!WARNING]
> Enso does support `>>` as well as `<<` operators, but
>
> ```ruby
> computeCoeff = (+) >> (*5)
> doThing = (+) >> (*)
>
> main = computeCoeff 7 3
> Execution finished with an error: Method `*` of comp.computeCoeff.f[comp.enso:11-12] a=7 b=_ could not be found.
>        at <enso> comp.computeCoeff.g(comp.enso:14:9-11)
>        at <enso> Function.>>(Function.enso:66:7-12)
>        at <enso> comp.main(comp.enso:17:8-20)
>
>
> ```

In addition, we have the operator `.`, which acts as standard forward function
chaining in Enso, and its backwards chaining cousin `<|`.

> [!NOTE]
> The actionables from this section are:
>
> - Examples for the more advanced use-cases of `>>` to decide if the type
>   complexity is worth it.
> - Otherwise, standardise on using `>>` and `<<` for standard function
>   composition:
>   - `<< : (b -> c) -> (a -> b) -> a -> c` - backwards composition (standard)
>   - `>> : (a -> b) -> (b -> c) -> a -> c` - forwards composition
