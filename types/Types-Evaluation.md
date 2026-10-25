# Evaluation and Typing

Enso is a language that has strict semantics by default, but it can still be
very useful to be able to opt-in to suspended computations (thunks) for the
design of certain APIs.

To that end, Enso provides a mechanism for this through the type system.

A function argument can be prefixed by `~`. That instructs the Enso runtime
system to provide such an arguments a thunk - a function to be evaluated later.
Such a thunk function is they evaluated when the value of the argument is
accessed/used. Such an evaluation is performed every time the argument value is
used.

An atom argument can be prefixed by `~`. That instructs the Enso runtime system
to defer evaluation of the argument until it is first accessed. Then its thunk
is evaluated and when the evaluation is over, the atom argument value is
replaced by the computed value. Subsequent access to the atom argument will then
use the already evaluated value.

## Specifying Suspension in the Type System

Just use `~` to mark lazily computed function or atom arguments. The rest is
handled by the Enso runtime system.
