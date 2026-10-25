# Conversions

Conversions are special [functions](Syntax-Functions) associated with a type,
named `from` and taking a `that` argument with a type ascription (any further
arguments need defaults). Following example:

```ruby
type Complex
    Num re:Float im:Float

Complex.from (that:Float) = Complex.Num that 0
```

defines type `Complex` and a **conversion** from `Float` which uses the provided
`Float` value as real part of a complex number while setting the imaginary part
to zero.

## Type Checks

Conversions are integral part of
[type checking](Types-in-Practice#type-checks-at-runtime) during runtime. Having
the right conversion in scope one can write:

```ruby
complex_pi = 3.14:Complex
```

to create a new instance of type `Complex`. The Enso runtime represents the
`3.14` literal as `Float` value and that would fail the `Complex` type check if
there was no conversion method available. However as there is one, the runtime
uses `Complex.from` behind the scene and `complex_pi` then becomes
`Complex.Num 3.14 0` value.

Type checks may perform no, one or multiple conversions (like in case of
[intersection types](Types-Intersection-Types)).
[Types-in-Practice](Types-in-Practice#conversions) gives the rules a conversion
must follow and the order in which the runtime looks for one.
