# Types and Type Signatures

This page describes how types are written in Enso source: type definitions,
ascriptions, signatures and the operators that build type expressions. Enso is
dynamically typed. An ascription inserts a check at runtime, and that check can
convert the value; [Types-in-Practice](Types-in-Practice) describes what each
form checks. [Syntax-Reference](Syntax-Reference) has the full operator table.

A type is an ordinary value, and type expressions use the same operators as any
other expression. To the parser, `|`, `&` and `!` are ordinary operators with a
fixed precedence; the compiler reads them as type operators where a type is
expected.

## Type Definitions

Types are defined with the `type` keyword, followed by the type's name and,
optionally, type parameters. The indented body holds constructors, methods,
signatures and documentation comments. Everything in the body must be indented
under `type`; the first unindented line is back at the top level.

```ruby
type Maybe
    None
    Some value

    is_some self -> Boolean = case self of
        Maybe.None -> False
        Maybe.Some _ -> True

    nothing = Maybe.None
```

- **Constructors** are the capitalised lines (`None`, `Some value`). A
  constructor creates an atom, and each of its fields gets a getter method.
  Constructors are referenced through the type (`Maybe.Some 2`), and they act
  like functions, so `fn = Maybe.Some` followed by `fn 2` works.
- **Methods** that take `self` are instance methods. Those without `self` are
  static (`Maybe.nothing`).
- **`private`** before a constructor or method makes it project-private:
  `private Value (big_decimal : BigDecimal)`. A type's constructors must be all
  private or all public. See [Types-in-Practice](Types-in-Practice#private).
- **Type parameters** (`type Vector a`, `type Dictionary key value`) are
  accepted but never checked.
- **A type with no constructors** is a singleton: the type itself is its only
  value.
- **A nested `type`** inside a type body is a compile error, as is any other
  definition the body does not allow.

### Constructor Fields

Fields go on the constructor's line, like function parameters, or one per line
in an indented block under the constructor name. Each field takes the same forms
as a parameter: `name`, `name:Type`, `(name : Type)`, `name=default` or
`name:Type=default`. This is from `Metadata.enso` in `Standard.Base`:

```ruby
type Widget
    Boolean_Input label:(Nothing | Text)=Nothing display:Display=Display.When_Modified

    Numeric_Input
        label:(Nothing | Text)=Nothing
        display:Display=Display.When_Modified
        minimum:Integer|Nothing=Nothing
```

A field marked `~` is lazy: it is computed on first access.

### Autoscoped Constructors

`..Name` refers to a constructor without naming its type. The constructor is
resolved against the type the value is checked against, so the expected type
must be known: a parameter's ascription, a default, or an `x : T` check. For a
method:

```ruby
describe (m : Maybe) -> Text = case m of
    Maybe.Some v -> v.to_text
    Maybe.None -> "Empty"
```

`describe (..Some 5)` is the same as `describe (Maybe.Some 5)`. The argument is
_recorded but not executed_ until it reaches the ascribed parameter. Arguments
can be named, as in `(0.up_to 7).filter (..Greater than=3)`
(`Data/Range.enso`). `..` needs a capitalised name directly after it, with no
space.

## Type Ascriptions

The type ascription operator `:` attributes a type to a value. It appears in
these places:

| Where                 | Syntax                                         |
| --------------------- | ---------------------------------------------- |
| A parameter           | `inc (x : Integer) = x + 1`, `inc x:Integer =` |
| A return type         | `inc x -> Integer = x + 1`                     |
| A constructor field   | `Circle radius:Float`                          |
| Any expression        | `y = x : Integer`, `(self:Column).name`        |
| A `case` type pattern | `v:My_Type -> ...`, `_:Type_Error -> ...`      |

The return type follows `->` after the last parameter and before the `=`, as in
`id self that:Integer -> Integer = that`. Unspaced, `x:Integer` binds more
tightly than application, so it can stand as one parameter; spaced, it needs
parentheses.

## Type Signatures

At the top level of a module or type, a line of the form `name : Type` is a
signature for the definition of `name` that follows it. For an instance method
the signature leaves out `self`. These are from `Data/Array.enso`:

```ruby
at : Integer -> Any ! Index_Out_Of_Bounds
take : (Index_Sub_Range | Range | Integer) -> Vector Any
```

A signature line must name types that resolve, but unlike an inline ascription
it is not checked at runtime. Inside a function body, a `name : Type` line is an
ascription expression, not a signature.

## Type Operators

| Operator | Meaning                                         | Assoc. |
| -------- | ----------------------------------------------- | ------ |
| `->`     | Function type: `Integer -> Text`                | right  |
| `!`      | Value or error: `Integer ! Index_Out_Of_Bounds` | left   |
| `\|`     | Union: the value has one of the types           | left   |
| `&`      | Intersection: the value has all of the types    | left   |

From loosest to tightest, the order is `=`, `:`, `->`, `!`, `|`, `&`, and then
application, so `Vector Integer` groups before any of them. This return type is
from `Table.select_columns`:

```ruby
-> Table & Any ! No_Output_Columns | Missing_Input_Columns
```

It reads as `(Table & Any) ! (No_Output_Columns | Missing_Input_Columns)`.
Likewise `Any -> Any | Nothing` is `Any -> (Any | Nothing)`, and
`A -> B -> C` is `A -> (B -> C)`.

`in` is not an operator. `T in Ctx` in a type position is a compile error
(`Syntax.TypeContextUnsupported`); type contexts were removed in #384.

## What Is Not Type Syntax

The older design for this page described more than the language has:

- `<:`, `;` and other operators have no meaning in types. They are ordinary
  operators at the generic precedence level.
- `~` is only a prefix marker for suspended parameters and lazy fields, not an
  equality operator on types.
- `:=` is not one token: it lexes as `:` then `=`.
- `{ x: T ; y: Q }` is not a typeset literal. Braces form a tuple, which the
  compiler rejects.
- `unsafe` does not exist, and neither does `import private`. `private` is the
  only access modifier; see [Types-in-Practice](Types-in-Practice#private) and
  [Semantics-Encapsulation](Semantics-Encapsulation).
- Type classes, interfaces and dependent types are not implemented. See
  [Types-in-Practice](Types-in-Practice#what-does-not-exist).
