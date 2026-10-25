# Encapsulation

_Encapsulation_ is the system of hiding certain internal **entities** (modules,
types, methods, constructors, fields) in one project/library from other
projects/libraries. It is implemented with the `private` keyword. This page
began as an excerpt from upstream discussion #7088.

## Requirements

- Be able to hide an entity on demand. By hiding, we mean that the entity cannot
  be directly imported, and that it cannot be used via FQN.
  - i.e. an entity is hidden both during compile time (project compilation),
    and during runtime.
  - Entity being hidden at runtime implies that it does not have any entry in
    the Suggestion database, therefore, no entry in the Component browser.
- Be able to import all public symbols from a library with
  `from Library import all`.
- Be able to import a selected set of symbols from a library with
  `from Library import Symbol_1, Symbol_2, ...`.
- Import a public symbol directly with
  `import Library.Public_Module.Public_Type`.
- Use a public symbol via FQN: `Library.Public_Module.Public_Type`.

## Implementation

Enso has a `private` keyword. By prepending (syntax rules discussed below) the
`private` keyword to an entity, we declare it as **project private**. A
project-private entity is an entity that can be imported and used in the same
project, but cannot be imported nor used in different projects. Note that it is
not desirable to declare the entities as _module private_, as that would be too
restrictive, and would prevent library authors using the entity within the
project.

On this page, _project-private_ and _private_ are synonymous, and **public**
means an entity that is not private.

## Syntax

All the entities, except modules, are declared private by prepending them with
the `private` keyword. A module is declared private by writing the `private`
keyword at the very beginning of the module, before all the import statements,
ignoring all the comments before. Fields cannot have the `private` keyword, only
constructors. Types cannot have the `private` keyword either - only methods and
constructors. The parser rejects `private` anywhere else; see
[Syntax-Reference](Syntax-Reference).

## Semantics

### Modules

Modules can be specified as private. Private modules cannot be imported from
other projects. Private modules can be imported from the same project.

A private module cannot export anything, and no module can export a private
module. A hierarchy of submodules can mix public and private modules. By
_hierarchy_, we mean a parent-child relationship between modules.

### Types

_Types cannot be specified as private_, only constructors and methods. A type
must have all the constructors private or all the constructors public. This is
to prevent a situation when a pattern match can be done on public constructor,
but cannot be done on a private constructor from a different project. Mixing
public and private constructors in a single type is a compilation error. A type
with all constructors public is called an _open_ type and a type with all
constructors private is called a _closed_ type.

To make a _type private_ put it into a _private module_. Then it is hidden, just
like anything else in the module.

### Methods

Methods on types (or on modules), including extension methods, can be specified
private. Most calls are dispatched at runtime, so whether a private method is
accessed only from within the same project is checked when the method is
resolved, and a violation panics with `Private_Access`. References the compiler
can resolve statically are also checked at compile time.

Conversion and foreign methods cannot be specified as private.

### Polyglot access

Private checks apply to Enso code only. Foreign code is not checked: a
`foreign js` function can read a private field of an Enso object
(`can get private field from JS` in
[`Private_Spec.enso`](https://github.com/jdunkerley/enso/blob/develop/test/Base_Tests/src/Semantic/Private_Spec.enso)).

## Example

Lib/src/Open_Type.enso:

```ruby
type Open_Type
  Constructor field
  private priv_method self = ...
  pub_method self = self.field.to_text
```

Lib/src/Closed_Type.enso:

```ruby
type Closed_Type
  private Constructor field
  private priv_method self = ...
  factory field = Closed_Type.Constructor field
  pub_method self = self.field.to_text
```

Lib/src/Methods.enso:

```ruby
pub_stat_method x y = x + y
private priv_stat_method x y = x - y
```

Lib/src/Internal/Helpers.enso:

```ruby
# Mark the whole module as private
private

```

Lib/src/Main.enso:

```ruby
import project.Open_Type.Open_Type
import project.Closed_Type.Closed_Type
export project.Open_Type.Open_Type
export project.Closed_Type.Closed_Type
```

tmp.enso:

```ruby
from Lib import Open_Type, Closed_Type
import Lib.Methods
import Lib.Internal.Helpers # Fails during compilation - cannot import private module from different project

main =
  # This constructor is not private, we can use it here.
  obj = Open_Type.Constructor field=42
  obj.field # OK - Constructor is public, therefore, field is public
  obj.priv_method # Runtime failure (Private_Access) - priv_method is private
  Open_Type.priv_method self=obj # Runtime failure
  obj.pub_method # OK

  # This constructor is private, we have to use factory method.
  # Note that directly calling `Closed_Type.Constructor` would fail.
  opaque = Closed_Type.factory field=42
  opaque.field # Runtime failure - Constructor is private, so its getters are too
  opaque.priv_method # Runtime failure - priv_method is private
  Closed_Type.priv_method self=opaque # Runtime failure
  opaque.pub_method # OK

  Methods.pub_stat_method 1 2 # OK
  Methods.priv_stat_method 1 2 # Fails - priv_stat_method is private
```

## Implementation notes

There are two kinds of check:

- **Compilation.** Three passes in
  [`pass/analyse/`](https://github.com/jdunkerley/enso/tree/develop/engine/runtime-compiler/src/main/java/org/enso/compiler/pass/analyse).
  `PrivateModuleAnalysis` rejects importing another project's private module,
  exporting a private module, and exports from a private module.
  `PrivateConstructorAnalysis` requires a type's constructors to be all public
  or all private. `PrivateSymbolsAnalysis` reports references to another
  project's private entities that the compiler can resolve statically,
  including pattern matches on private constructors.
- **Method resolution** at runtime (`UnresolvedSymbol.ensureIsAccessible`),
  before a method is called. After the method is resolved there are no further
  checks, so peak performance is not affected.

## Overcoming encapsulation

Sometimes it is useful to be able to access internal entities. Testing is the
most obvious example. The engine runner (`enso`) has a CLI flag called
`--disable-private-check`, which disables all the private checks during
compilation and method resolution. It needs IR caches off: the runner turns them
off and refuses `--ir-caches` with it. The sbt test and lint tasks pass it for
projects named `*_Internal_*_Tests` under `test/`.

## Other notes

- A private module implies that all the entities defined within are private
- A private constructor implies private fields defined in that constructor.
