# Pattern Matching

Pattern matching in Enso follows typical operations promoted by various other
functional languages. Branches are tried in order, and the first one that
matches is taken. The examples in
[`Case_Spec.enso`](https://github.com/jdunkerley/enso/blob/develop/test/Base_Tests/src/Semantic/Case_Spec.enso)
cover each kind of pattern.

## Positional Matching

It is possible to match on the scrutinee by structure for an atom:

```ruby
from Standard.Base import all

type Shape
    Circle radius
    Rect width height

main =
    s = Shape.Rect 2 3

    case s of
        Shape.Circle r -> IO.println r
        Shape.Rect w _ -> IO.println w
```

Patterns nest, and `_` matches anything without binding it:
`List.Cons (List.Cons a List.Nil) List.Nil -> a`.

## Literal Matching

A number or text literal matches an equal value, and `True` and `False` match
the two `Boolean` values:

```ruby
case value of
    0 -> "zero"
    "foo" -> "the text foo"
    True -> "yes"
    _ -> "something else"
```

## Type Matching

Matching purely by the types involved, and not matching on structure.

```ruby
case s of
    c : Shape -> c.to_text
    n : Integer -> n.to_text
    _ -> "other"
```

The name before `:` is bound to the value, as that type. A type pattern also
looks at the hidden types of an intersection value, so `f : Float ->` can
uncover a `Float` that an earlier check hid; see
[Types-Intersection-Types](Types-Intersection-Types#narrowing-type-check). A
positional pattern sees only the visible types.

A bare type name without a binding, such as `Boolean ->`, matches the type
itself, not its values: `case True of Boolean -> ...` does not take that branch.

> [!WARNING]
> **Unsupported:** Name Matching on Labels
>
> Matching on the field names defined within a type, with renaming, is not
> implemented:
>
> ```ruby
> case s of
>   Shape.Rect {width} -> width
> ```

## Naming Scrutinees

There is no pattern that names the whole scrutinee while also matching its
structure. Bind the value to a name before the `case`, or use a type pattern
(`r : Shape ->`) when the type is enough.
