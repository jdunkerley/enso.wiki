# Contexts

Some operations, such as writing a file, should run only when the user allows
them. Enso controls this with _execution contexts_: switches that are on or off
while a piece of code runs. They are a standard library and runtime feature, not
part of the type system.

## Context Syntax

There is no special syntax for contexts. Older designs used monadic contexts
with an `in` keyword (`Int in IO`), automatically lifted by the compiler. Since
upstream PR #3828 Enso no longer relies on such a solution. Rather than that,
_contexts_ are manipulated by _standard library_ functions grouped around
`Standard.Base.Runtime.Context`:

```ruby
Runtime.Context.Output.with_enabled <|
    File.new "c:/trash.txt" . delete
```

`T in Ctx` still parses in a type, but the runtime check ignores `Ctx`; see
[Types-in-Practice](Types-in-Practice#what-does-not-exist).

There is still the `!` symbol signalling the [presence of errors](Types-Errors),
e.g. _broken values_: `Text ! File_Error`. However the runtime can handle
_broken values_ even without these _exception type signatures_. Thus the
compiler only verifies that the referenced types are valid.

## Monadic Bind

Enso has no monadic bind. `=` simply binds a value to a name.

## Inbuilt Contexts

The `Runtime.Context` type defines three contexts: `Input`, `Output` and
`Dataflow_Stack_Trace`. Users cannot define their own.

- `with_enabled` and `with_disabled` run an action with the context switched on
  or off.
- `is_enabled` reports the current state, and `check_enabled` and `if_enabled`
  fail with `Forbidden_Operation` when it is off. Standard library operations
  with side effects, such as writing a file, use these.
- The runner's `--execution-environment` option picks the starting state.
  `live` (the default) enables `Input` and `Output`, and `design` disables both.
  `Dataflow_Stack_Trace` starts off in both; see
  [Semantics-Errors](Semantics-Errors#dataflow-errors).

### State

The _state_ concept is implemented by standard libraries with _no support in
the type system_.

State acts as a
[thread local](https://en.wikipedia.org/wiki/Thread-local_storage) variable of
operating system:

- an _initializing code_ can set `State` up
- execute some code
- a code somewhere deep the stack (while _initializing code_ is still on the
  stack)
- may pick the state up
- once the _initializing code_ finishes execution
- the state is gone

It is an example of _tunnelling a value_ from one side (e.g. code) of the
"tunnel" to another, without the "tunnel" (e.g. the code in between) knowing
about it.

See `Standard.Base.Runtime.State` for more details. `State.run` sets the state
up for a computation, and `State.get` and `State.put` read and change it.
