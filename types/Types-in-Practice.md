# Types in Practice

Enso is dynamically typed. Values carry their type at runtime and method calls
are resolved at runtime. Type annotations are optional. Where you write one, the
engine inserts a runtime check, and that check can convert the value. An opt-in
static analysis reports warnings, which CI treats as errors. The other `Types-*` pages
are mostly design notes. This page describes what the engine does today.

## Type definitions

```ruby
type Shape
    Circle radius:Float
    Rect width:Float height:Float

    area self -> Float = case self of
        Shape.Circle r -> r * r * 3.14159
        Shape.Rect w h -> w * h

    unit = Shape.Circle 1.0
```

- A `type` declares constructors (`Circle`, `Rect`). Calling a constructor
  creates an **atom**, and every field gets a getter method (`c.radius`).
- A type with no constructors is a singleton. The type itself is its only value.
- A method in the type body that takes `self` is an instance method. One without
  `self` (`unit`) is static and is called as `Shape.unit`.
- A definition at the top level of a module (`foo x = ...`) is a method on the
  module, called as `foo x` inside the module or `My_Module.foo x` elsewhere.
- `Any` is the top type. Every user-defined type has `Any` as its only parent.
  Longer parent chains exist only among builtins (`Integer` and `Float` →
  `Number` → `Any`); see `fillInTypes` in
  [`Type.java`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime/src/main/java/org/enso/interpreter/runtime/data/Type.java).
- `Nothing` is an ordinary builtin type whose only value is `Nothing`.
- Type parameters (`type Vector a`, `type Dictionary key value`) are accepted
  but never checked. See [What does not exist](#what-does-not-exist).

## Type checks at runtime

Ascriptions are checked in four places:

| Where                         | Syntax                         |
| ----------------------------- | ------------------------------ |
| Method and lambda arguments   | `inc (x : Integer) = x + 1`    |
| Return values                 | `inc x -> Integer = x + 1`     |
| Constructor fields            | `Circle radius:Float`          |
| Any expression                | `y = x : Integer`              |

`IrToTruffle.scala` wraps each argument read, method body or ascribed expression
in a `TypeCheckExpressionNode`. That node delegates to `TypeCheckValueNode`.
Constructor fields are checked through `Layout.CheckFieldSetterNode`. The nodes
are in
[`node/typecheck/`](https://github.com/jdunkerley/enso/tree/develop/engine/runtime/src/main/java/org/enso/interpreter/node/typecheck),
and `IrTruffleUtils` builds them from the ascribed type. If a method is called
statically with `self=`, the `self` value is also checked against the defining
type.

When the value does not match, the check works through these steps in order:

1. If the value already has the type, it passes unchanged. For an intersection
   value, the matching part is extracted (see below).
2. Otherwise the check looks for a conversion `Expected.from (that:Actual)`. If
   it finds one, it calls it and uses the result instead.
3. Otherwise it throws a `Type_Error` **panic**, for example:
   ``Type error: expected `x` to be Integer, but got Text.``

Some values are handled specially:

- Dataflow errors (`Error.throw`) pass through every check untouched.
- Warnings are removed before the check and attached again to the result.
- A suspended argument (`~x : T`) is checked when it is forced, not when the
  call is made.
- An autoscoped constructor (`..First`) is resolved against the expected type.

**Only inline ascriptions are checked.** A separate signature line such as
`plus : Integer -> Integer -> Integer` must name types that resolve, but it is
not checked at runtime. `returnTypeCheckOptOut` in
[`SignatureTest.java`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-integration-tests/src/test/java/org/enso/interpreter/test/SignatureTest.java)
tests this.

What each form of type expression checks
([`TypeCheckAlgorithm.java`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-compiler/src/main/java/org/enso/compiler/pass/analyse/types/TypeCheckAlgorithm.java)):

| Ascription             | What is checked                                                       |
| ---------------------- | --------------------------------------------------------------------- |
| `T`                    | The value has type `T` or a parent of it; otherwise it is converted.  |
| `A \| B`               | Any member matches directly. Otherwise conversions are tried left to right. |
| `A & B`                | Every part is satisfied, and the result is an intersection value.     |
| `Any`                  | Nothing on arguments and returns. As `x:Any` it reveals hidden types. |
| `Vector Integer`       | Only `Vector`. Type arguments are ignored.                            |
| `Integer -> Text`      | Only that the value is a function.                                    |
| `T ! E`                | Only `T`. The error part is ignored.                                  |
| A Java class           | An instance check through interop. No conversion is tried.            |

Unions are common in the standard library, for example
`range:(Index_Sub_Range | Range | Integer)=..First` in `Data/Array.enso`.

## Intersection types

A check against `A & B` produces a value that has both types. Where the value
lacks one of them, the check converts it. The runtime representation is
`EnsoMultiValue`, and `EnsoMultiType` is its interned type set. Both live in
[`runtime/data/`](https://github.com/jdunkerley/enso/tree/develop/engine/runtime/src/main/java/org/enso/interpreter/runtime/data).

- **Visible and hidden types.** Narrowing (`c = cf : Complex`) leaves `Complex`
  visible and hides `Float` without dropping it. Method dispatch tries the
  visible types in order.
- **Argument and return checks see only visible types.** Explicit `x : T` and
  `case` type patterns also look at hidden types
  (`AscriptionReason.isAllTypes`).
  A hidden `Float` can therefore be recovered with `f = c : Float`, but passing
  `c` to `g (a : Float)` fails.
- `x : A & Any` checks `A` and keeps every other type visible.

[Types-Intersection-Types](Types-Intersection-Types) has the full rules.

## Conversions

```ruby
type Celsius
    Value degrees:Float

Celsius.from (that:Float) = Celsius.Value that

warm (t : Celsius) = t.degrees > 20.0
main = warm 25.0
```

In `main`, `25.0` is converted by `Celsius.from`. The compiler enforces these
rules for a conversion: the source argument is named `that` (or `_`) and has a
type ascription; any extra arguments have defaults; and the conversion is not
`private`. The result is checked against the target type. You can call one
explicitly (`Celsius.from 25.0`) or through `Any.to` (`25.0.to Celsius`). If no
conversion exists, the call panics with `No_Such_Conversion`.

A lookup is keyed on the target type and the source value's type. It tries the
source type, then each of its parents, and falls back to `Any`, so a
`T.from (that:Any)` catches everything. For each of those types it searches
these modules in order
([`MethodResolutionAlgorithm.lookupConversionDefinition`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-compiler/src/main/java/org/enso/compiler/common/MethodResolutionAlgorithm.java)):

1. The module that defines the source type.
2. The module that defines the target type.
3. The module where the call is made.
4. The modules it imports, including what they re-export.

## Method dispatch

`x.f` dispatches on the runtime type of `x` only. For that type and then each
parent up to `Any`, `lookupMethodDefinition` searches:

1. The module that defines the type.
2. The current module.
3. The imports, including re-exports. When several imports define the method,
   the first one wins at runtime.

Extension methods are module-level definitions on another module's type, such
as `Any.is_a self typ` in `Meta.enso` or `Any.to_json` in
`Data/Json/Extensions.enso`. They are visible only where their module is
imported. Because the defining module comes first, an extension cannot replace a
method defined alongside its type. Methods on `Any` apply to every value,
including types themselves.

When nothing is found the call panics with `No_Such_Method`. Calling an instance
method on the type needs `self=`: `Vector.contains self=[1,2,3] 1` works, but
`Vector.contains [1,2,3] 1` panics (`Any_Spec.enso`). Binary operators have one
extra rule. If `that` fails the operator's type check, the runtime tries to
convert `self` to the type of `that` and call that type's operator
(`BinaryOperatorNode.java`). There is no other multiple dispatch.

[Types-Dynamic-Dispatch](Types-Dynamic-Dispatch) has worked examples.

## `private`

`private` can mark a module (as the first statement in the file), a constructor
or a method. It is **project-private**: code in the same project can use the
symbol, and code in other projects cannot.

- At compile time, `PrivateModuleAnalysis` rejects exporting a private module,
  exporting anything from a private module, and importing another project's
  private module. `PrivateConstructorAnalysis` requires a type's
  constructors to be either all private or all public. `PrivateSymbolsAnalysis`
  reports references to another project's private symbols that the compiler can
  resolve statically. All three are in
  [`pass/analyse/`](https://github.com/jdunkerley/enso/tree/develop/engine/runtime-compiler/src/main/java/org/enso/compiler/pass/analyse).
- At runtime, a dynamic call such as `obj.data` (a private field getter) panics
  with `Private_Access` (`UnresolvedSymbol.ensureIsAccessible`).

The runner's `--disable-private-check` turns off both the compile-time passes
and the runtime check. It needs IR caching off: the runner disables IR caches
for you and refuses `--ir-caches` alongside it. The sbt test and lint tasks pass
it for projects named `*_Internal_*_Tests` under `test/`
(`EnsoProjects.usesPrivateAccess`), which is how `Base_Internal_Tests` reaches
private code. See `Private_Spec.enso` in `test/Base_Tests/src/Semantic/`.

## Errors and warnings

- `Error.throw payload` returns a dataflow error as a value. It propagates
  through calls and passes type checks unchanged, and you handle it with
  `.catch`.
- `Panic.throw` unwinds the stack and is caught with `Panic.catch` or
  `Panic.recover`. Type mismatches and `No_Such_Method` are panics.
- `Warning.attach` attaches a warning to a value without changing it.

[Semantics-Errors](Semantics-Errors) is the main page on errors and warnings;
see also [Types-Errors](Types-Errors) and
[Semantics-Wrapped-Errors](Semantics-Wrapped-Errors).

## The static analysis

`--enable-static-analysis` (runner `Main.java`; `RuntimeOptions`, off by
default) adds the `TypeInferenceSignatures`, `StaticModuleScopeAnalysis`,
`UnusedImports` and `TypeInferencePropagation` passes (`Passes.scala`). It
reports four warnings: type mismatch, no such method, not invokable, and
discarded value. It never changes how a program runs. The passes are in
[`pass/analyse/types/`](https://github.com/jdunkerley/enso/tree/develop/engine/runtime-compiler/src/main/java/org/enso/compiler/pass/analyse/types).

```bash
built-distribution/enso-engine-*/enso-*/bin/enso --compile path/to/Project --enable-static-analysis
```

Its findings are only warnings, but **CI fails on them**. The `Enso Code Lint`
job runs `sbt "all lintEnso"`. That task (`project/EnsoLint.scala`) compiles
every standard library and test project with
`--enable-static-analysis -Werror`, so a type mismatch it can prove, or an
unused import, fails the build. To run the same check locally:

```bash
sbt "lintEnso Base_Tests"
```

The inference rules are documented on
[Types-Inference-And-Checking](Types-Inference-And-Checking).

## What does not exist

The old design pages describe features that the engine does not have:

- **Typesets and `{ x : T }` literals.** The IR class `Application.Typeset`
  remains, but the parser front end never creates it, and code generation would
  turn it into "Typeset literals are not yet supported at runtime".
- **`<:` subsumption, row types, lenses, interfaces or type classes.** None of
  these appear in the parser or the engine.
- **Checked type parameters.** `Vector Integer` checks only `Vector`, and a
  lowercase type variable such as `x:a` is not checked at all.
- **Effect contexts with `in`.** `T in Ctx` is a compile error (removed in
  #384). Execution contexts are a runtime library feature
  (`Runtime.Context.Output.with_enabled`), not types.
- **User-defined subtyping.** Every user type's parent is `Any`.
- **General multiple dispatch.** Only binary operators and conversions consider
  a second type.
- **Static enforcement.** No type error stops a program from compiling or
  running, except under `-Werror`.
