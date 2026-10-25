# Numbers

In order to enhance the user experience, Enso provides a number hierarchy,
encompassing both integers of unbound size and floating-point numbers, plus a
separate arbitrary-precision `Decimal` type.

## Number Types

The base number type in Enso is `Number`. It includes both integers and
floating-point numbers and is the basic type that should be used whenever
numerical computations are performed. Any method defined on the type `Number` is
automatically available on all types of numeric values.

The hierarchy is further split into the `Integer` and `Float` types. `Integer`
is capable of representing values of unbound length. `Float` is capable of
representing IEEE 64-bit (double precision) floating numbers. All three are
builtin types defined in `Data/Numbers.enso` in `Standard.Base`.

Any method defined on `Integer` is available for all integers, while any method
defined on `Float` is available on all floating-point numbers. Methods defined
on `Integer` or `Float` take precedence over methods defined on `Number`, when
name resolution is performed.

`Decimal` (`Data/Decimal.enso`) is not part of this hierarchy. It wraps a Java
`BigDecimal`, so it represents decimal fractions such as `0.1` exactly, at a
higher cost than `Float`. There is no literal for it: create one with
`dec "0.1"`, `Decimal.new` or a conversion such as `Decimal.from 3`.

## Internal Representation

Integers that can be represented in a 64-bit integer type are represented as
such. When a 64-bit representation would overflow (either by the result of
creating a large number literal or an arithmetic operation), it is represented
in a Java `BigInteger` type, thus becoming significantly slower than the 64-bit
representation.

Floats are represented using the Java `double` type.

## Type Conversions

Number literals that do not contain a decimal point are treated as integers.
Other literals are interpreted as floats (even if the fractional part is 0).

Any arithmetic operation where at least one of the operands is a float will
result in a float result.

Moreover, the default division operator `/` is implemented as floating-point
division and always returns a float. If the desired behavior is integral
division instead, the `Integer.div` method implements it.

Another operator worth noting is the exponentiation operator (`^`). It will
always result in a float whenever either operand is a float or the exponent is
negative. It will also return a float result when the exponent is outside the
64-bit integer range.

Arithmetic between an `Integer` and a `Decimal` converts the integer and returns
a `Decimal`. Arithmetic between a `Float` and a `Decimal` fails with an
`Illegal_Argument` error, because the float may not be exact
(`test/Base_Tests/src/Data/Decimal_Spec.enso`).

There is an `Integer.to_float` method that converts an integer to a float. This
is useful in certain high-performance and polyglot applications. `to_decimal`,
on both `Integer` and `Float`, converts to a `Decimal` instead.
