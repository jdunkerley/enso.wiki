# Bindings

A "binding" is a portion of an Enso program that creates a new name and binds a
value to that name.

## Binding Return Value

While some expression-based languages with bindings have the binding return the
value assigned to the binding, we feel that this is far too error prone.
Consider the following code as a demonstration:

```ruby
if x = some_expr_evaluating_to_bool then foo else bar
```

This is the perennially-discussed C++ bug where you fail to type `==` in an
if-statement.

Enso, instead, takes the approach where a binding expression returns the
singleton value of the type `Nothing` (`AssignmentNode` in the runtime). A
binding therefore never stands in for the value it binds: a block whose last
line is a binding returns `Nothing`. Compare values with `==`.
