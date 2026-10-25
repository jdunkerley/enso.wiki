# Function Parameters

One of the biggest usability innovations of Enso is the set of parameter types
that it supports. The combination of named and defaulted parameters with a
curried language creates a tool in which it is very clear to express even
complex APIs.

## Positional Parameters

Much like most programming languages, functions in Enso can be called with their
parameters provided positionally. This is the simple case that everybody is
familiar with.

## Named Parameters

All parameters in Enso are defined with a name. Like all programming languages,
this is necessary for that parameter to be used. However, what Enso allows is
for users to then _call_ those parameters by name.

- A parameter is called by name using the syntax `(name = value)` (or one may
  also take advantage of the operator precedence to write `name=value`).
- Named arguments are applied in the order they are given. This means that if
  you positionally apply to a parameter `foo` and then try to later apply to it
  by name, this will fail due to currying of functions.
- Named arguments _cannot_ be used while using operator syntax. This means that
  an expression of the form `a + b` cannot apply arguments by name. However,
  when calling the operator as a method (`a.+ b`), the call-by-name syntax may
  indeed be used (`a.+ (that = b)`).

This is a great usability boon as in complex APIs it can often be difficult to
remember the order or parameters.

## Defaulted Parameters

Enso also allows users to define their functions with _defaults_ for the
function's parameters. This is very useful for complex APIs as it allows users
to experiment and iterate quickly by only providing the parameters that they
want to customise.

- A parameter is defined with a default using the syntax `(name = default_val)`,
  which, as above, accounts for precedence rules. With a type, it is
  `(name : Type = default_val)` or, unspaced, `name:Type=default_val`.
- Parameter defaults are applied to the function if no argument value is
  provided by position or name for that parameter.
- Parameter defaults are evaluated lazily if the function is lazy in that
  parameter.
- We provide a `...` operator which suspends application of the default
  parameters for the purposes of currying: `self.value ...`.

A default is often an
[autoscoped constructor](Syntax-Types#autoscoped-constructors), as in
`case_sensitivity:Case_Sensitivity=..Default`.

## Suspended Parameters

A parameter marked with `~` is suspended: the argument is passed unevaluated and
is evaluated only where the parameter is used. This is how `Boolean` evaluates
only the branch it takes (`Data/Boolean.enso` in `Standard.Base`):

```ruby
if_then_else self ~on_true ~on_false = ...
```

`~` is valid only in parameter lists, a lambda's included (`\~x -> x`). A type
on a suspended parameter (`~x : T`) is checked when the value is evaluated, not
when the call is made.

## Ideas That Were Not Implemented

Older designs described optional `t?` parameters, `name...` splats and `:=` type
applications. None of them exists, and their syntax is already taken: `...`
suspends defaults, `t?` is the name `t` followed by the operator `?`, and `:=`
lexes as `:` then `=`.

## Underscore parameters

Enso provides the `_` parameter as a quick way to create a lambda from a
function call. It obeys the following rules.

- Replacing any function parameter with `_` will create a lambda that accepts an
  parameter and passes it in the place of the underscore. All other function
  parameters are applied as normal.
- This works both by name and positionally.
- When a function is provided multiple `_` parameters, they are desugared left
  to right as the parameters would be applied to the function definition,
  creating nested lambdas.
