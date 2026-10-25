# Errors

Enso has three ways to report that something went wrong:

| Mechanism      | Created with     | Travels                     | Handled with                   |
| -------------- | ---------------- | --------------------------- | ------------------------------ |
| Dataflow error | `Error.throw x`  | as a value                  | `.catch`                       |
| Panic          | `Panic.throw x`  | up the stack, unwinding it  | `Panic.catch`, `Panic.recover` |
| Warning        | `Warning.attach` | attached to a normal value  | `Warning.get_all`              |

The standard library uses dataflow errors for expected failures (a missing
file, a bad argument), and warnings for problems that should not stop the
computation. Panics are for bugs and for failures the engine raises itself,
such as `Type_Error`, `No_Such_Method` and `Private_Access`. The definitions are
in
[`Error.enso`](https://github.com/jdunkerley/enso/blob/develop/distribution/lib/Standard/Base/0.0.0-dev/src/Error.enso),
[`Panic.enso`](https://github.com/jdunkerley/enso/blob/develop/distribution/lib/Standard/Base/0.0.0-dev/src/Panic.enso)
and
[`Warning.enso`](https://github.com/jdunkerley/enso/blob/develop/distribution/lib/Standard/Base/0.0.0-dev/src/Warning.enso).

## Dataflow errors

`Error.throw payload` returns an error value. It does not unwind anything: the
error is an ordinary result that the caller can store, pass on or inspect. Any
value can be the payload, though the standard library uses types such as
`Illegal_Argument.Error` and `File_Error`.

An error propagates in these ways:

- **Calling a method on it** returns the same error. The only exception is a
  method defined on the `Error` type itself, such as `catch`, `is_error`,
  `map_error` or `if_not_error` (`InstanceInvokeMethodNode.doDataflowError`).
- **Passing it to a builtin** returns the error without running the builtin, so
  `1 + err` is `err`.
- **Type checks** let it through unchanged, so `f (x : Integer)` accepts an
  error.
- **A statement in a block** that evaluates to an error, and is not bound to a
  name, ends the block, and the error becomes the block's result
  (`BlockNode`).

An error bound to a name and never used is lost. The compiler warns about the
unused variable. Assign to `_` to drop a result deliberately.
[Types-Errors](Types-Errors) walks through these cases with an example.

Handle an error with `catch`:

```ruby
config = read_config path . catch File_Error _->
    default_config
```

`catch` takes the error type to match (default `Any`) and a handler that
receives the payload (default: return the payload). An error of another type
passes through. `.catch` also looks through error wrappers such as `Map_Error`;
see [Semantics-Wrapped-Errors](Semantics-Wrapped-Errors).

Other useful methods: `x.is_error`; `x.map_error f`, which replaces the payload;
`x.if_not_error y`, which returns `y` unless `x` is an error; and
`Error.return_if_error x`, which ends the enclosing block when `x` is an error.

A dataflow error records only the place it was thrown. To record the full stack,
run the code with the `Dataflow_Stack_Trace` context enabled:

```ruby
Runtime.Context.Dataflow_Stack_Trace.with_enabled <|
    compute_something
```

## Panics

`Panic.throw payload` unwinds the stack, like an exception in Java. Code after
it does not run, and a panic is not a value that can be stored.

- `Panic.catch Type action handler` runs `action`. If it panics with a payload
  of that type, the result is `handler caught_panic`, where
  `caught_panic.payload` is the payload and `caught_panic.stack_trace` the
  stack. Other panics continue upwards. `Type` can also be a Java exception
  class.
- `Panic.recover Type action` (or a vector of types) turns a matching panic into
  a dataflow error.
- `Panic.rethrow x` turns a dataflow error into a panic, and returns any other
  value unchanged.

`Panic.catch` does not catch dataflow errors. Given an action that returns
`Error.throw 42`, it returns that error and never calls the handler.

## Warnings

`Warning.attach payload value` returns `value` with a warning attached. Method
dispatch ignores the warning, so the value behaves as before.

Warnings follow the value through computations:

- A method called on a value with warnings returns a result with the same
  warnings. The same holds for builtins, constructors, conversions and polyglot
  calls given such a value (`Warnings_Spec.enso`).
- A warning that reaches a result by several paths is kept once.
- Warnings on an argument that the function never uses do not reach the result.

Read and change them with `Warning.get_all value`, `value.has_warnings`,
`value.remove_warnings`, `value.throw_on_warning` (which turns the first one
into a dataflow error), `Warning.set` and `Warning.clear`. Calls on
`has_warnings` and similar are routed to these `Warning` methods, unless the
value's own type defines a method of that name (`InvokeMethodNode`).

Many standard library methods take an `on_problems` argument of type
`Problem_Behavior`: `Ignore`, `Report_Warning` or `Report_Error`.

A value keeps at most 100 warnings. After that, new ones are dropped and
`Warning.limit_reached value` returns `True`. The runner's `--warnings-limit`
option changes the limit.

## Not implemented

Older design pages describe a typed exception context (`T ! E` checked by the
compiler) and asynchronous exceptions. Neither exists: `! E` in a signature is
documentation, and the runtime check ignores it.
