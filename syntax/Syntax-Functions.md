# Defining Functions

Enso is a functional language with first-class functions: you can pass functions
as arguments, return them from functions, assign them to variables and store
them in data structures. Functions are curried. Applying a function to fewer
arguments than it takes returns a function that waits for the rest.

This page covers functions in depth.
[Syntax-Reference](Syntax-Reference#operators-and-precedence) has the operator
table and the precise precedence rules, and
[Syntax-Function-Parameters](Syntax-Function-Parameters) covers named, default
and suspended parameters.

## Defining Functions

A function is defined like a variable, with its parameters between the name and
the `=`:

```ruby
sum x y = x + y
```

A definition is sugar for a lambda bound to the name, so `sum` is the same as
`sum = x -> y -> x + y`. A parameter can carry a type (`x:Integer` or
`(x : Integer)`), a default (`x=0`), or both (`(x : Integer = 0)`), and the
return type goes after the last parameter: `sum x y -> Integer = x + y`. A
signature line above the definition (`sum : Integer -> Integer -> Integer`)
documents the type; see [Syntax-Types](Syntax-Types#type-signatures).

A function defined inside a block is local to that block. One defined at the top
level of a module is a method on the module (see below).

## Methods

Enso makes a distinction between functions and methods. A method is a function
associated with a type, and it is dispatched dynamically on the type of its
`self` argument. Methods can be defined in three ways:

1. **In the Body of a Type:** A function defined in the body of a `type`
   definition is a method on that type. If it has a `self` parameter, it is an
   _instance method_. If it does not, it is a _static method_.

   ```ruby
   type Maybe
       None
       Some value

       is_some self = case self of
           Maybe.None -> False
           Maybe.Some _ -> True
   ```

2. **As an Extension Method:** A function defined _explicitly_ on a type, with
   `Type.name`, is an extension method on that type. It too is static or an
   instance method, depending on whether the `self` argument is present.

   ```ruby
   Any.is_a self typ = ...    # Meta.enso in Standard.Base
   ```

3. **As a Module Method:** A function defined at the top level, outside the body
   of a type and without an explicit type, is a method on the module.

   ```ruby
   module_method x y = x + y
   ```

The following methods, defined in the body of the type and as an extension
method, are equivalent:

```ruby
type My_Type
    method self = 42

My_Type.method self = 42
```

An extension method is visible only where its module is imported.
[Types-in-Practice](Types-in-Practice#method-dispatch) describes how a method
call is resolved.

## Calling Functions and Methods

- To call a function `f` on arguments `a` and `b`, write `f a b`.
- To call a method `f` on a value `a` with argument `b`, write `a.f b`.
- An instance method can also be called through its type, with `self` named:
  `A.f self=a b`. Without the name, `A.f a b` looks for a static method and
  panics with `No_Such_Method`.
- Arguments can be passed by name, `f x=1` or `f (x = 1)`, and a trailing `...`
  stops the defaults of the remaining parameters from being applied. See
  [Syntax-Function-Parameters](Syntax-Function-Parameters).

## Lambdas

There are two lambda forms, and both are in current use.

- **`\` lambdas** take any number of parameters: `\a b -> a + b`. Each parameter
  may have a suspension marker `~`, a type, and a default, in that order. When a
  parameter needs spaces, parenthesise it: `\a (b = f _ 1) -> f a`.
- **Arrow lambdas** take one parameter: `x -> x + 1`. A function of several
  arguments is a chain, `a -> b -> a + b`. Unspaced, `x->` captures only the
  identifier before it, so `Vector.new n i-> i * 2` passes a lambda as the
  second argument.

Lambdas can close over variables in their surrounding scope. A lambda body can
be an indented block:

```ruby
handler=\caught->
    ...
```

If a later lambda in a chain shadows an earlier lambda's parameter (e.g.
`a -> a -> a`), the shadowed parameter is inaccessible.

## Code Blocks

A block is a sequence of lines, evaluated in order. Layout has no impact on the
semantics of the code, so the following `a` and `b` are equivalent:

```ruby
a = foo x y

b =
    foo x y
```

The following rules apply to code blocks:

- The value of a block is the value of its last line.
- If the last line is an assignment, the block returns `Nothing`, as all
  assignments do.
- A binding that is never used produces a compiler warning. Binding the value to
  `_` instead suppresses it:

  ```ruby
  test =
      _ = expr1
      expr2
  ```

Blocks are evaluated eagerly. To delay a computation, take it as a suspended
`~` parameter (see
[Syntax-Function-Parameters](Syntax-Function-Parameters#suspended-parameters)).
[Syntax-Layout](Syntax-Layout) describes how indentation forms blocks.

## Control Flow

`if c then a else b` and `case x of` are built into the parser, not defined as
functions. `if_then_else` on `Boolean` is an ordinary method that takes its
branches as suspended parameters.
[Syntax-Reference](Syntax-Reference#expressions) shows both forms.

## Operators

In Enso, an operator is a function with a non-alphanumeric name (e.g. `+`).
User-defined operators are binary, with left and right arguments. The few prefix
operators (unary `-`, `~`, `@`, `..` and `\`) are part of the syntax.

An operator is defined as a method whose name is the operator, with `self` as
the left operand and `that` (by convention) as the right. This is from
`Data/Numbers.enso`:

```ruby
+ self that:Number -> Number = integer_plus self that
```

An operator can also be used as a method name, `a.+ b`, which allows its
arguments to be named: `a.+ (that = b)`. Which characters form an operator name
is listed on [Syntax-Naming](Syntax-Naming#operator-naming).

### Type Ascriptions and Operator Resolution

Just like with any other function definition in Enso operator arguments may be
associated with _type ascriptions_. Having a type `Num` we can add `+` operator
to it as:

```ruby
Num.+ self that:Num -> Num = # add somehow
```

This inlined ascribed arguments increase type safety of the program by checking
the types of values passed as arguments at runtime and yielding a `Type_Error`
automatically when the types don't match. Moreover they support flexibility by
_automatically using conversions_ when the actual argument values don't match,
but there is a way to make them match. Should there be a conversion from an
`Integer`:

```ruby
Num.from (that:Integer) = # convert somehow
```

then one can invoke the `+` on `Num` with `Integer` argument:

```ruby
add_five n:Num = n+5
```

the above statement first converts the `Integer` literal `5` used as second
argument of the operator to `Num` using the above defined `Num.from` conversion
method and then it invokes the `Num.+` operator with `n` and `Num` value
representing `5` obtained from the conversion method. This is a regular behavior
of every Enso function.

However, in order to support extensibility of types, the operators also offer
additional resolution _based on `that` argument_. Consider:

```ruby
five_add n:Num = 5+n
```

Here `Integer.+` expects its `that` argument to be a `Number`, and `n` is a
`Num`, so the argument check fails. For a regular method this would be a
`Type_Error` panic. For a binary operator the runtime instead looks at the type
of `that`: `Num` also defines `+`, and there is a conversion from `Integer` (the
type of `self`) to `Num`. So the runtime converts `5` to `Num` and performs the
addition by invoking `Num.+`. This behavior allows one to write libraries that
extend existing number types with `Complex_Number`, `Rational_Number` and make
them behave as first class citizen numbers. It is implemented in
[`BinaryOperatorNode.java`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime/src/main/java/org/enso/interpreter/node/BinaryOperatorNode.java).

### Custom Equality

The `==` operator is special. A consistency with hash code is necessary to make
any Enso object behave correctly and work effectively in `Hashset` and
`Dictionary` implementations. To guarantee such level of consistency there is a
`Any.==` definition providing _universal equality_, and value types should not
override it. (`Column.==` in `Standard.Table` does, because it compares
element-wise and returns a column.)

The `==` behavior is predefined for builtin types, atoms and other Enso objects.
In addition to that it remains possible to define own _comparators_, including a
comparator capable to work with already existing types. To create such
comparator define:

- conversion between existing type and the new type (as described in
  [previous section](#type-ascriptions-and-operator-resolution))
- a comparator type with `compare` and `hash` methods (see the documentation of
  `Comparable` in `Data/Ordering.enso`)
- **two conversion methods** `Comparable.from` that return the same comparator

To extend the previous definition of `Num` also for equality one might do for
example:

```ruby
type Num_Comparator
    compare a:Num b:Num = # compare somehow
    hash a:Num = # hash somehow

Num.from (that:Integer) = # convert somehow
Comparable.from (that:Num) = Comparable.new that Num_Comparator
Comparable.from (that:Integer) = Comparable.new that Num_Comparator
```

with such a structure the internal implementation of `Any.==` performs necessary
conversions of `Integer` argument in case the other argument is `Num` and
invokes the `Num_Comparator.compare` to handle the comparison. `Decimal` uses
this pattern for `Number` (`Data/Decimal.enso`).

A care must be taken to keep consistency between `hash` values of original and
converted types - e.g. hash of `n:Integer` and hash of `Num.from n` must be the
same (otherwise consistency required for `Hashset` and `Dictionary` would be
compromised).

### Precedence

Precedence is fixed, not user-defined: there is no way to declare it for a new
operator. Most operators have a fixed level, and any other operator ranks by
its first character, so `<*>` ranks with `*`.
[Syntax-Reference](Syntax-Reference#operators-and-precedence) has the table.

Spacing matters for one group of operators. An operator with no space around it
binds more tightly than application, `.` and the other functional operators
(the pipes, the arrows, `=` and `:`). This lets method chains read left to
right without parentheses. These lines are from `Data/Text/Extensions.enso` and
`Data/Vector.enso` in `Standard.Base`:

```ruby
delimiters.at i-1 . codeunit_end       # (delimiters.at (i-1)).codeunit_end
self.map .to_text . join ", " "[" "]"  # (self.map .to_text).join ", " ...
```

Between two value operators (arithmetic, comparison and logic) spacing changes
nothing: `x+y * z` is `x + (y * z)`, and the parser attaches an
inconsistent-spacing warning.

### Sections

An operator section is a nice shorthand for partially applying an operator. It
works as follows:

- When a binary operator is referred to without providing operands, its value is
  a function with two parameters (left followed by right). Write it in
  parentheses:

  ```ruby
  [1, 2, 3].reduce (+) . should_equal 6
  ```

- When a binary operator is applied to a single operand, the result is a
  function accepting the other one: `(1 /)` is `x -> 1 / x`, and `(/ 1)` is
  `x -> x / 1`. Unspaced, a section needs no parentheses: `map *2`.

  ```ruby
  10.map_nothing *2 . should_equal 20
  ```

- A leading `.name` is a section for a method call: `map .to_text` passes
  `x -> x.to_text`.
- `_` in an expression turns the whole expression into a function of it:
  `_ + 1`, `_.foo`.
