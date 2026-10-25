# Dynamic Dispatch

Enso is a language that supports pervasive dynamic dispatch. This is a big boon
for usability, as users can write very flexible code that still plays nicely
with the GUI.

The current implementation of Enso supports single dispatch (dispatch purely on
the type of `self`) when calling a method. When calling (binary) operators Enso
may perform more complicated dispatch when searching for the right operator
implementation to invoke.

Only methods are dispatched. A name bound in a local scope, such as a local
function or a lambda, is called directly. Module-level methods are methods on
the module's associated type (see [terminology](#method-invocation)), so they
are dispatched like any other method.
[Types-in-Practice](Types-in-Practice#method-dispatch) has a short summary.

## Method Lookup

The compiler selects nothing. The method to invoke is _selected at runtime_,
from the runtime type of the receiver. For `x.f`, the runtime takes the type of
`x` and then each of its parents up to `Any`. For each of those types it
searches, in order:

1. the module that defines the type;
2. the module containing the call;
3. the modules the calling module imports, including what they re-export. When
   several imports define the method, the first one wins.

The first definition found is invoked. Should there be no method of the given
name on the value's type or its parents, a `No_Such_Method` panic is raised.

This logic is in `lookupMethodDefinition` in
[`MethodResolutionAlgorithm`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-compiler/src/main/java/org/enso/compiler/common/MethodResolutionAlgorithm.java).
The runtime (`ModuleScope`) and the static type checker (`MethodTypeResolver`)
both use it, so they agree. Because the defining module is searched first, an
extension method defined elsewhere cannot replace a method defined alongside
its type.

There is a special dispatch for
[broken values & warnings](Semantics-Errors). A method called on a dataflow
error runs only if it is defined on the `Error` type, and otherwise returns the
error. A method called on a value with warnings runs on the value without them,
and the result gets the warnings back; `Warning` methods such as
`remove_warnings` are found first unless the value's own type defines one of
that name.

## Multiple Dispatch

General multiple dispatch is not implemented: the arguments other than `self`
never take part in choosing a method. Two places look at a second type:

- **Binary operators.** If the `that` argument of an operator fails the
  operator's type check, the runtime tries to convert `self` to the type of
  `that` and calls that type's operator instead
  ([`BinaryOperatorNode.java`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime/src/main/java/org/enso/interpreter/node/BinaryOperatorNode.java)).
  This is how `1 + (dec 2)` can return a `Decimal`.
- **Conversions.** In `T.from x`, the conversion is chosen by both `T` and the
  type of `x`, as described in
  [Types-in-Practice](Types-in-Practice#conversions).

## Resolving Clashes on `Any`

Special attention must be paid to `Any` and its methods and extension methods.
`Any` is a super type of all objects in Enso. As such the methods available on
`Any` are also available on every object - including special objects like those
representing `type` and holding its _static methods_ (discussed at
[Types-in-Practice](Types-in-Practice#type-definitions) as well).

There is a `to_text` _instance method_ defined on `Any` - what does it mean when
one calls `Integer.to_text`? Should it be treated as:

```ruby
Any.to_text self=Integer # yields Integer text
```

or should be a static reference to `Integer.to_text` method without providing
the argument? In case of _regular types_ like `Integer` the following code:

```ruby
main = Integer.to_text
```

is considered as invocation of _instance method_ `to_text` on object `Integer`
and yields `Integer` text.

The situation is different when a _module static_ method together with `Any`
_extension method_ is defined:

```ruby
# following function makes sure `simplify` can be called on any object
Any.simplify self = "Not a Test module, but"+self.to_text
# following "overrides" the method on Test module
simplify = "Test module"
```

With such a setup following code invokes `Any.simplify` extension method

```ruby
main = "Hi".simplify
```

and yields `Not a Test module, but Hi` text. On contrary the following code
yields `Test module` value:

```ruby
main = Test.simplify
```

When invoking a method on _module object_ its _module static methods_ take
precedence over _instance methods_ defined on `Any`. Thus a module serves
primarily as a _container for module (static) methods_.

## Method Invocation

**Terminology**:

- **parameter** is an identifier in a method definition.
  - Every parameter has a position and a name.
  - Parameters can have default values.
- **argument** is an expression in a method invocation.
  - Arguments can be positional or named.
  - Named arguments are written as `name=expression`.
- **static method invocation** is a method invocation with `self` named argument
  provided.
  - Note that `self=expression` does not have to be specified as the first
    argument, but it is a good convention to do so.
  - Note that with this requirement, we essentially define a special syntax for
    _static method invocation_.
- **instance method invocation** is every method invocation that is not
  _static_.
  - That is, it is a method call without `self` named argument provided.
- **eigen type** of a type `My_Type` is a type of type, usually written as
  `My_Type.type`.
  - Every type has an eigen type.
  - Eigen type of an eigen type is itself.
  - There is always exactly one instance of each eigen type, that is, eigen type
    is singleton itself.
  - The name is motivated by an
    [eigen value of a matrix](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors).
- **singleton type** is a type that has no constructors.
  - There can be no atoms of a singleton type.
  - The only instance of a _singleton type_ is the type itself.
  - `Meta.type_of Singleton_Type` is `Singleton_Type`.
  - This is different to `Meta.type_of Normal_Type`, which is
    `Normal_Type.type`.
- **associated type** of a module `My_Module` is a type for the module
  - It is basically an eigen type for a module.
- **builtin type** is a type annotated with `@Builtin_Type`.
  - Builtin type cannot be defined outside `Standard.Base` library.
  - Builtin types are usually implemented in the engine, and not with pure Enso
    Atom mechanism.
- **parent type** of a type `My_Type` is a type that `My_Type` "extends", i.e.
  `My_Type` inherits all the methods defined on its parent type.
  - Every type has exactly one parent type, except for `Any` type.
  - `Any` has no parent type.
  - All types have implicit parent type `Any`.
  - There are some exceptions for some _builtin types_
    - For example `Float` and `Integer` builtin types have `Number` parent.
    - `Number` has `Any` parent.
- **symbol table**.
  - Every type has an associated symbol table.
  - Symbol table maps symbols to their definitions.
  - All definitions are methods.
    - Atom constructors are methods.
    - Atom fields are methods. More specifically, every atom field has an
      associated getter method.

This section describes the _method invocation_ process, which resolves a
concrete method definition for a concrete call site and evaluates it. For a
method call expression `Receiver.symbol`, this section focuses only on a single
dispatch based on the `Receiver` argument. For multiple dispatch, see the
[Multiple Dispatch](#multiple-dispatch) section.

This section is further divided into
[Instance method invocation](#instance-method-invocation) and
[Static method invocation](#static-method-invocation). Note the differences
between these types of invocations:

- Static method invocation has `self` named argument provided.
- Instance method invocation provides `self` argument implicitly.

### Instance method invocation

Instance method invocation is any method invocation without `self` named
argument specified (see terminology). Before a method is invoked, it needs to be
_resolved_. Method resolution algorithm for the `Receiver.symbol` expression
first determines the _type_ of the `Receiver`, and then finds the method
definition in its _symbol table_:

1. **Determine the type of `Receiver`:**

- 1.1. If `Receiver` is type, the result will be _eigen type_.
- 1.2. If `Receiver` is _singleton type_, the result will be the _type itself_.
- 1.3. If `Receiver` is a value (instance / atom), the result will be the _type
  of the value_.
- 1.4. If `Receiver` is a module, the result will be the _associated type_ for
  the module.
- 1.5. If `Receiver` is a polyglot object, method resolution and invocation will
  be handled according to the [polyglot interoperability](Polyglot)
  rules.
  - Polyglot object can be, for example:
    - A Java class, imported by `polyglot java import ...` statement.
    - Java object instance, created by `Java_Class.new ...` expression.
    - Javascript, Python, or any other allowed foreign language object returned
      by a foreign method call.
    - Refer to [polyglot readme](Polyglot) for more details.
- 1.6. If there is no `Receiver`, we are just looking for a variable in the
  current lexical scope or any parent scopes. See
  [Lexical scope lookup](#lexical-scope-lookup).

2. **Look up symbol in the symbol table of the determined type:**

- 2.1. Lookup the `symbol` in the Receiver's type and all its parent types.
- 2.2. If it is found, continue to 3.
- 2.3. If it is not found, raise `No_Such_Method` panic and stop.

3. **Invoke the method with defaulted self argument**:

- 3.1. `symbol` is a method in Receiver's type (or its parent type) symbol
  table.
- 3.2. Such method is treated as if its first argument is named `self` and has
  the preapplied value of `Receiver`. In other words, the method invocation is
  equivalent to the `method self=Receiver` expression.

### Static method invocation

Static method invocation is any method invocation with `self` named argument
provided (see terminology). Let's consider the following static method
invocation expression: `Receiver.symbol self=receiver`.

4. **Resolve method on Receiver**:

- 4.1. Lookup the `symbol` in `Receiver` (not its type!) and all its parent
  types.
  - Note that if `Receiver` is not a type itself, it has no symbol table, so no
    method is found.
- 4.2. If it is found, continue to 5.
- 4.3. If it is not found, raise `No_Such_Method` panic and stop.

5. **Invoke the method with the provided self argument**:

- 5.1. Method was found on `Receiver` or its parent type.
- 5.2. Treat the method as if its first parameter is named `self` and has no
  default value.
- 5.3. Bind the `receiver` expression to `self` parameter.

### Lexical scope lookup

- If `symbol` is defined in the current lexical scope, select it and stop.
- Iterate parent scopes: from the current lexical scope, up until the method
  body. If `symbol` is defined in the scope, select it and stop.
- Otherwise the compiler resolves `symbol` against the current module and its
  imports (see [Semantics-Modules](Semantics-Modules#referent-name-resolution)).
  A method found this way is called on the module that defines it.
- If nothing defines `symbol`, compilation reports
  ``The name `symbol` could not be found``, and running that code panics with a
  `Compile_Error`.

## Examples

```ruby
@Builtin_Type
type Any
    to_text self = "???"

type My_Type
    Cons
    method self x = x + 1

obj = My_Type.Cons
```

### Example (a)

Evaluation of `obj.method 41`:

- Receiver type is determined as `My_Type` (1.3)
- `method` is looked up in `My_Type` symbol table, and found (2.2)
- `method` is executed as `My_Type.method self=obj x=41` (3.2)
- expression is evaluated to 42.

### Example (b)

Evaluation of `My_Type.method obj 41`:

- Receiver type is determined as `My_Type.type` (1.1)
- There is no `method` in `My_Type.type` symbol table (2.3)
- Raise `No_Such_Method` panic.

### Example (c)

Evaluation of `My_Type.method self=obj 41`:

- Lookup `method` on `My_Type` (4.1).
- `My_Type.method` is found (4.2).
- Execute method as `My_Type.method self=obj x=41` (5.2).
- expression is evaluated to 42.

### Example (d)

Evaluation of `Any.to_text obj`:

- Receiver type is determined as `Any.type` (1.1)
- `to_text` is found in `Any` symbol table (2.2)
  - `Any` is parent of `Any.type`.
- method is executed as `Any.to_text self=Any` (3.2), and the extra argument
  `obj` is applied to its result
- Raise `Not_Invokable` panic.

### Example (e)

Evaluation of `Any.to_text self=obj`:

- Lookup `to_text` on `Any` (4.1).
- `Any.to_text` is found (4.2).
- Execute method as `Any.to_text self=obj` (5.2).
- expression is evaluated to `"???"`.

### Example (f)

Evaluation of `My_Type.to_text`:

- Receiver type is determined as `My_Type.type` (1.1)
- `to_text` is found in `Any` symbol table (2.2)
  - `Any` is parent of `My_Type.type`.
- method is executed as `Any.to_text self=My_Type` (3.2)
- expression is evaluated to `"???"`.
