# Inference and Checking

Enso is dynamically typed: type ascriptions are checked at runtime (see
[Types-in-Practice](Types-in-Practice)). On top of that, the compiler has an
opt-in, best-effort static type checker. It infers types where it can and
reports problems it can prove as warnings. It is off by default and never
changes how a program runs.

## Type Checker Implementation

A prototype of a type checker has been developed that does not try to reach all
the design goals written below, but tries to perform best effort type checking
to provide lints and warnings to developers to aid in development.

As static type checking isn't needed for Enso execution, the type checker is
only enabled if the `--enable-static-analysis` flag has been passed to the
runner. The flag also enables the `UnusedImports` lint, and it turns IR caches
off (the runner refuses `--ir-caches` alongside it).

To try out the type checker on a built engine distribution
([Building-and-Running](Building-and-Running)), run:

```bash
built-distribution/enso-engine-*/enso-*/bin/enso --compile path/to/Project --enable-static-analysis
```

CI runs it too. The `Enso Code Lint` job runs `sbt "all lintEnso"`, which
compiles every standard library and test project with
`--enable-static-analysis -Werror` (`project/EnsoLint.scala`), so in CI these
warnings fail the build. To run the same check on one project:

```bash
sbt "lintEnso Base_Tests"
```

### Overall Design

#### What is being checked

Any issues found by the type checker are reported as compilation warnings. They
are not treated as errors for two reasons: firstly, because the type checker is
still a prototype and so it should not block programs in case there is a mistake
in its logic, and secondly, because the program can still run - if the given
problematic block of code that is guaranteed to error is not reached during
execution it may not cause problems.

Currently the type checker reports the following kinds of warnings:

- **type mismatch**, reported whenever during a method call the inferred type of
  an argument passed to the method does not satisfy the type expected by the
  function's signature, e.g. calling function defined as
  `function (x : Integer) = ...` with an argument of type text:
  `function "Txt"`,
- **no such method**, whenever a method is being called on an object with an
  inferred type and the type checker deduces that the inferred type does not
  have a method with the given name, e.g. when calling `x.method_1` and the type
  of `x` is not `Any` and does not define method called `method_1`,
- **not invokable**, whenever a non-function value is being called as a
  function - this often happens if _too many_ arguments have been passed to a
  method,
- **discarded value**, reported whenever a value, whose inferred type is a
  _Function_, is discarded; this usually means that not enough arguments were
  applied to a function.

The type mismatch error is **not** reported for a type-asserting expression,
because it can still be satisfied by a hidden intersection type. See
[the documentation about intersection types for more information](Types-Intersection-Types#narrowing-type-check).

#### "Best-effort" gradual typing

Enso has integrated some form of dynamic type checking by implementing the
argument type checks and type assertions which are checked at runtime. However,
non-negligible amount of code still depends on more 'dynamic' dispatch.
Moreover, Enso allows interoperability with external inherently
dynamically-typed languages like JavaScript or Python, so there are cases where
the types of values cannot really be known 'statically'.

To alleviate in this, the type inference and checking are implemented in a
gradual, best-effort, basis.

The type inference algorithm tries to infer the types wherever it is possible,
but it is designed to give up in a graceful way. Static type errors are only
reported if the type checker can 'prove' that a given operation **will** surely
fail at runtime (if the piece of code is reached). If the operation may fail or
succeed, no errors are reported.

#### Any is Special

This makes `Any` a special type. In terms of the subtyping relationship it is a
[top type](https://en.wikipedia.org/wiki/Top_type), however in terms of the type
checker it is a bit closer to the
[bottom type](https://en.wikipedia.org/wiki/Bottom_type) - because a value of
type `Any` can be of any particular type, that means no error will be reported
because there is no way to guarantee a failure at runtime. Arguments of type
`Any` can be passed to methods expecting all kinds of types (then, they can fail
at runtime, but there is no way to prove a guaranteed failure statically), and
all methods can be called on `Any` (not only those defined on `Any`, as the
actual value passed in can have the given method defined). It behaves similarly
to
[`any` type in TypeScript](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any)
or [`dynamic` type in Kotlin](https://kotlinlang.org/docs/dynamic-type.html).
Because of that, the `Any` type can be used to represent unexpected return
values from polyglot calls.

#### Relation to Intersection Types

[Enso approach to intersection types](Types-Intersection-Types) allows for a
value to have multiple different types, some of which are hidden, adds some
challenges to the type checking. The current state (where the hidden part of the
type can only be uncovered via an explicit cast) provides good balance between
the ability to work with intersection types in the interactive GUI (that is
capable of inserting the necessary casts) and pass them through various checked
methods (which may hide the extra parts, but still being able to uncover them)
and the capabilities of static analysis of types. Good balance is namely
achieved because of:

- allowing `y = x:T`
  [narrowing type check](Types-Intersection-Types#narrowing-type-check) that
  check the type at run-time and allow to 'uncover' the hidden parts of the
  type. They are treated as an `instanceof` check, so they are not validated by
  static analysis but instead serve as _evidence_ that if the code continues
  execution, then indeed `y` must now have type `T`.
- all other places - _invoking methods_ on a type, passing a _value as an
  argument_, using a _value in binary operators_ rely only on the **visible**
  part of the type and thus can be checked in static analysis.
- uncovering hidden values without a check is only possible when explicitly
  requested by an [open type check](Types-Intersection-Types#open-type-check).
  When one uses `x : Integer&Any` check, it is no longer possible to report any
  type mismatch warnings. Type inference knows the value must conform to
  `Integer`, but it cannot rule out that `x` was not created as
  `Integer & Text`. Therefore the static analysis must assume that every value
  can have any combination of types _"in its `&Any` part"_.

Any changes to the related logic must be done very carefully as it is very easy
to introduce a change that will introduce a 'collapse' of the type system that
would make it unable to report any useful warnings.

#### Local Inference and Type Propagation

The type inference relies on existing type signatures and type assertions. Since
function argument types are checked at runtime, the type checker treats them as
assertions that an incoming value is of a given type. Similarly, code following
a type assertion inside an expression (`y = x : T`, or `(x:T).method`) relies on
the fact that the control flow only proceeds if that assertion was satisfied.

The processing is performed by traversing the IR of each method body from
terminal IR nodes upwards. First types of the leafs - literals or variables -
are inferred, and then based on their types, the type of more complex 'nodes'
(e.g. function application) is derived based on very basic inference rules that
stem from the
[simply typed lambda calculus](https://en.wikipedia.org/wiki/Simply_typed_lambda_calculus)
with some additional extensions for calling methods on objects and other
features of the language like pattern matching. Inside of blocks of code, the
inference is run line-by-line; whenever the assignment operator `=` creates a
new binding, the inferred type of that binding is saved in a mapping that can
then be used by subsequent lines of the block that can reference that binding.

Calling of methods on objects is implemented via special logic for application
on `UnresolvedSymbol`. That is because within the IR, the expression `a.f b c`
is actually translated to `UnresolvedSymbol<f> a b c`.

Similar desugaring is also applied to standalone methods and atom constructors:

- calling a standalone method defined in some module `method arg1 arg2` is
  translated into `UnresolvedSymbol<method> <internal-module-ref> arg1 arg2`,
  where `<internal-module-ref>` is a special variable that resolves to the
  module in which the `method` is defined,
- calling an atom constructor `Atom.Constructor arg1 arg2` becomes
  `UnresolvedSymbol<Constructor> Atom arg1 arg2`.

The most important rules for inference are then:

- a name is resolved using the `NameResolutionAlgorithm` to either a local
  binding (and then the type is read from the current `LocalBindingsTyping`), a
  global type/module reference, or an unresolved symbol - in which case it gets
  assigned a special `UnresolvedSymbol` type that is then used in application,
- an application of multiple arguments is broken into multiple single-argument
  applications and processed one-by-one,
- a single application `f x` is processed by looking up the types of `f` and
  `x`; four possibilities are considered:
  - `f` has a function type `A -> B` - then the type of `x` is checked for
    compatibility with `A` (this may yield **type mismatch** warnings) and the
    type of the application expression becomes `B`,
  - `f` has type `UnresolvedSymbol<f>` - then the method is looked up (using
    `MethodTypeResolver`) in the scope associated with the type of `x`; the type
    of such application expression is the full type of the referenced method,
    - If the method is not found, a **no such method** warning is reported.
  - `f` has type `Any` - then the type of the application expression becomes
    `Any`, as the type of `f` is not known,
  - `f` has some non-functional type - then a **not invokable** warning is
    reported.
- a binding `x = e` is processed by inferring the type of `e` and storing it in
  the current `LocalBindingsTyping` under the name `x`,
- a block of expressions is processed by recursively inferring each expression
  in the block (later expressions see updated bindings from processing earlier
  ones) and finally returning the type of the last one,
  - If any expression in the block apart from the last one is discarded, and it
    represents a function type, a **discarded value** warning is reported.
- a lambda expression `(a:A)-> b-> e` gets its type by first adding the types of
  arguments based on their ascriptions to the `LocalBindingsTyping` (an argument
  with no ascription is treated as unknown - `Any`) and then inferring the type
  of `e` in context that includes these additional bindings; then the type of
  the whole expression is built by combining the types of the arguments with the
  return type,
- a singleton or vector literal gets the type based on its value - it can be one
  of `Text`, `Integer`, `Float` or `Vector`,
- when processing a `case of` expression, similarly to a lambda, the bindings
  introduced by the patterns in each case are added to the `LocalBindingsTyping`
  for each case's expression; the type of the whole expression is built by
  computing the union of types inferred for each of the branches.

These rules are implemented in `TypePropagation::tryInferringType` and its
related helper methods.

### Overall structure of the implementation

The implementation consists of three phases:

1. `TypeInferenceSignatures` analyzes the IR of method definitions and
   associates a type signature with each method based on its type ascriptions.
   If a method has no type ascriptions, the argument types and the return type
   will default to unknown type (`Any`) but the method will still get a
   signature at least indicating the _arity_ of the method.
2. `StaticModuleScopeAnalysis` builds a static counterpart of `ModuleScope` that
   holds method definitions available in scopes of each module. The static
   module scope is then used to resolve methods on types during the static
   analysis, in the same way as `ModuleScope` is used at runtime for method
   dispatch. The `BuildScopeFromModuleAlgorithm` and
   `MethodResolutionAlgorithm` classes (in
   [`compiler/common/`](https://github.com/jdunkerley/enso/tree/develop/engine/runtime-compiler/src/main/java/org/enso/compiler/common))
   encapsulate the core logic, so that the same logic is guaranteed to be used
   both at runtime and compile-time.
3. `TypeInferencePropagation` which analyzes each method, tries to infer types
   of each sub-expression and report any issues found. While a type is inferred
   for every sub-expression inside a method body, the types are stored in
   metadata **only for the named bindings** to conserve memory. The rationale is
   mostly that the types of named bindings are worth storing as in the future
   they could be used for features such as auto-complete.

More information can be found in the documentation of the relevant classes.

### Known limitations

The algorithm has several places that are not finished:

- the type matching algorithm (responsible for type mismatch warnings) does not
  handle sum types and intersection types; it bails out
  (`TypeCompatibility.java`),
- method arguments that have default values, and calling method arguments by
  name, are not handled. Supporting them requires extending
  `TypeRepresentation.ArrowType` to hold the name of each argument and a flag
  indicating if it has a default value, and porting the logic of `CurryNode`
  and its relatives to the compiler (argument reordering, deciding when to use
  default arguments, and the `...` operator that stops default application).
- `Private_Access` violations are not checked by this analysis. The
  `StaticModuleScopeAnalysis` pass does not record whether a method or
  constructor (or the whole module) is `private`. Other compiler passes do
  report some private access at compile time; see
  [Types-Access-Modifiers](Types-Access-Modifiers).

The inference does not use type parameters (`Vector a` checks only `Vector`),
and it does not infer the types of un-annotated arguments from how they are
used: such arguments are treated as `Any`.
