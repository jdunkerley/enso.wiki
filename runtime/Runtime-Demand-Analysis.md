# Demand Analysis

Demand analysis is the process of deciding when to compute the value of a
suspended computation in a language which supports suspended computation. It is
implemented by the
[`DemandAnalysis`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-compiler/src/main/scala/org/enso/compiler/pass/analyse/DemandAnalysis.scala)
compiler pass.

## Determining When To Force

As Enso supports dynamic dispatch for methods, we cannot always (even in the
presence of a typechecker), statically determine whether or not the function
that will eventually be called at any given call site. This means that we have
to come up with a more efficient way to handle suspended arguments.

This is done by making the _function application_ responsible for determining
when a value passed to it should be evaluated. It works as follows:

1.  _All_ function arguments are passed suspended.
2.  The function application is provided with knowledge of its argument
    declarations.
3.  As a result, the _application_ is responsible for deciding which arguments
    should be evaluated up front, and which should be deferred.
4.  In conjunction with this, the suspended arguments to the application need to
    be explicitly forced at their use sites in the function body.

## Avoiding Pathological Force-Thunk Chains

The above approach does, when done naively, result in a severe performance
pathology when passing suspended arguments into functions also expecting
suspended arguments. Without intervention, the suspended argument gets wrapped
in a chain of thunks that has a significant performance cost to resolve, when
necessary.

In order to avoid this issue, we do the following:

1.  Where a suspended argument is passed into a function, we pass it _without_
    explicitly forcing it.
2.  All other uses of that argument are forced.

## The Demand Analysis Algorithm

The algorithm for performing demand analysis on Enso code is as follows.

```
for (node <- ir):
    if (node is a usage):
        if (node is not used in a function application):
            node = force(node)
```

In the pass, a "usage" is a name that resolves to a local definition in the
alias analysis graph; such names are wrapped in an `Application.Force` node
unless they appear inside a call argument.

This, however, is not entirely sufficient to support codegen. At the time of
generating truffle code, we want to know whether a given usage in an argument to
a function application needs to be wrapped in a suspension or left alone (as is
the case for a suspended term passed to a function).

This decision is made during code generation, in `IrToTruffle`, rather than by
marking the IR: each call argument is compiled into a thunk (a `CreateThunkNode`
over its own `ClosureRootNode`), except a bare name or a text or number literal,
which is passed as it is unless it carries a type check.
