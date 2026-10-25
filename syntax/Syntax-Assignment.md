# Assignment Expressions

The `=` operator binds a value to a name in a block, defines functions and
methods, and, in a call, names an argument. This page covers its uses as
assignment.

## How Assignment Works

Assignment in Enso operates as follows:

- An assignment is an _expression_.
- The left-hand-side introduces a pattern context.
- The value on its right-hand-side is bound to the name on its left-hand-side.
- A single line must contain at most one assignment: `x = y = z` is an error.
- An assignment may only appear as the _root expression_ of a line of code in a
  file.
- An assignment returns the value `Nothing`, and does not return the value that
  is assigned to it. A block whose last line is an assignment therefore returns
  `Nothing`.

The assignment operator has myriad uses, and is used to define variables,
functions and extension methods. Each different case will see an appropriate
desugaring applied (see below).

Please note that not _all_ occurrences of the `=` operator are assignments in
the general sense. The above rules do not apply when using said operator to pass
arguments by name or to give a parameter a default value.

## Function Definitions

If the left hand side of an assignment is syntactically a prefix application
chain, where the left-most name is a _variable_ name, the assignment is
considered to introduce a _function definition_ (the syntax sugared version).

For a prefix chain `a b c = ...`, this operates as follows:

- The name `a` is bound in the enclosing scope, and is called the 'function
  name'.
- The names `b` and `c` (the 'function arguments') are converted into nested
  lambda arguments in the function body.

In essence, the above example is equivalent to:

```ruby
a = b -> c -> ...
```

Please note that by the rules of naming specified previously, if an operator
occurs in the same position as `a` it will also be defined.

## Pattern Match Bindings

If the left hand side of an assignment is a constructor applied to names, as in
`Point x_val = my_point`, the parser reads it as a pattern match binding. The
compiler does not support it and reports an error. Use a `case` expression
instead:

```ruby
case my_point of
    Point x_val -> x_val
```

## Extension Methods

If the left-hand-side of an assignment is syntactically a prefix application
chain where the left-most expression is an infix application of `.`, this
assignment is considered to introduce an extension method.

This syntax for extension methods works as follows:

- The target of the method syntax (left argument to `.`) defines the type on
  which the extension method is created.
- If the arguments include `self`, it is an instance method on that type.
  Without `self`, it is a static method.
- All arguments are desugared to lambda arguments.

```ruby
My_Type.method_name self a b c = ...
```

## Top-Level Assignments

In order to aid with disambiguation, any binding made in the root scope without
an explicit target is implicitly defined on a type representing the current
module. For example, a binding `main = ...` in module `Main` defines
`Main.main`.

This works as follows:

- Methods defined at the top level without an explicit target belong to the
  module.
- They are callable by `name` if not ambiguous, but can be disambiguated by
  qualifying them with the module name (`Main.name`).
