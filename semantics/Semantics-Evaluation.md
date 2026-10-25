# Evaluation Semantics in Enso

Enso is strict by default. A parameter marked with `~` is suspended instead: the
argument is passed unevaluated and runs when the function uses it.

## Strict Evaluation

- Arguments are evaluated before the function is called.
- The statements of a block run in order, and the block's value is that of its
  last line. A statement whose value is a dataflow error, and which is not bound
  to a name, ends the block early; see [Semantics-Errors](Semantics-Errors).
- A call with fewer arguments than the function needs returns a partially
  applied function and runs nothing.
- Default arguments are filled in once every argument without a default has
  been given, and the function then runs. Writing `...` after a call stops
  this, leaving a function that still accepts the defaulted arguments:

  ```ruby
  f a='a' b='b' c='c' =
      g d = [a, b, c, d]
      g...
  r = f d='X'   # ['a', 'b', 'c', 'X']
  ```

  (from `test/Base_Tests/src/Semantic/Default_Args_Spec.enso`).

## Suspended Arguments

Prefix a parameter with `~` to suspend it:

```ruby
if_then_else self ~on_true ~on_false = ...
```

This is from `Data/Boolean.enso` in `Standard.Base`. The caller's expression is
wrapped in a thunk, and the function body forces it each time it reads the
parameter. A parameter that is never read is never evaluated, so the branch
not taken has no effect. Each read evaluates the expression again; nothing is
cached.

- A default can be suspended too: `lazy self ~a=self ~b=self.y = ...`.
- A type check on a suspended parameter (`~x : Integer`) runs when the value is
  forced, not at the call.
- Errors and warnings in a suspended argument that is never forced do not reach
  the result.
- `~` is only valid in parameter lists, including a lambda's
  (`~x -> 1 + x`). A conversion's source argument (`that`) cannot be suspended.

A separate signature line can also mark a parameter as suspended by giving its
type as `Suspended`:

```ruby
lazy_id : Suspended -> Any
lazy_id = x -> x
```

The `SuspendedArguments` compiler pass reads this. It matches only a bare
`Suspended` by position, and the standard library does not use it. `Suspended`
is not a type, and there is no `force` function.

## Lazy Constructor Fields

A constructor field can be suspended too:

```ruby
type Lazy
    Value ~x ~y
```

Here the field is evaluated the first time it is read, and the result replaces
the thunk, so later reads do not run it again. A structural pattern match
(`Lazy.Value a b ->`) does not force the fields
([`LazyAtomFieldTest.java`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-integration-tests/src/test/java/org/enso/interpreter/test/LazyAtomFieldTest.java)).

## Autoscope

`..Name` names a constructor without its type. It is not resolved until it meets
a type check, which picks the constructor from the expected type:
`(0.up_to 7).filter (..Greater than=3)`. For a suspended parameter, that happens
when the parameter is forced. See [Types-in-Practice](Types-in-Practice) and
[Syntax-Reference](Syntax-Reference).
