# Enso Style Guide

This guide is for developers writing Enso library code: the standard library in
[`distribution/lib/Standard/`](https://github.com/jdunkerley/enso/tree/develop/distribution/lib/Standard)
and its tests in
[`test/`](https://github.com/jdunkerley/enso/tree/develop/test). It is not aimed
at users writing Enso in the graphical editor. For the syntax itself, see
[Syntax-Reference](Syntax-Reference); for how types and `private` behave at
runtime, see [Types-in-Practice](Types-in-Practice).

Each library also has a `CLAUDE.md` describing its API and pitfalls; the shared
conventions are in
[`distribution/lib/Standard/CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/distribution/lib/Standard/CLAUDE.md).

## The tools decide

There is no Enso formatter. Two checks run in CI (the `engine-checks-platform`
workflow), and both fail on a warning:

```bash
sbt checkEnsoSyntax        # parses every .enso file with the Rust parser
sbt "lintEnso Base_Tests"  # compiles a project with static analysis, -Werror
sbt "all lintEnso"         # every library and test project, as CI runs it
```

`lintEnso` turns unused imports and the type mismatches it can prove into errors
(see [Types-in-Practice](Types-in-Practice#the-static-analysis)). The rest of
the layout is by hand: indent by 4 spaces, and follow the code around you.

## Naming

| What                      | Style         | Example                                |
| ------------------------- | ------------- | -------------------------------------- |
| Types and modules         | `Upper_Snake` | `Illegal_Argument`, `Problem_Behavior` |
| Constructors              | `Upper_Snake` | `Value`, `Error`, `Report_Warning`     |
| Methods, arguments, local | `lower_snake` | `to_display_text`, `on_problems`       |
| Files                     | the type      | `Data/Pair.enso` holds `type Pair`     |

- One top-level type per file, named after it. Modules of helper functions
  (`Widget_Helpers`) and of error types (`Errors/Common.enso`) are the
  exceptions.
- A type with a single plain constructor names it `Value`
  (`Pair.Value first second`); an error type names it `Error`.
- Methods that convert are `to_…` (`to_vector`, `to_text`); conversions into a
  type are `Type.from (that : Other)`.
- A library's errors live in `Errors/` (in `Base`) or an `Errors.enso` module.

## Imports and exports

Inside a library, import each type from its own module through `project`, one
per line, sorted:

```
import project.Data.Text.Text
import project.Error.Error
import project.Errors.Common.Index_Out_Of_Bounds
from project.Data.Text.Extensions import all
from project.Metadata import Display, Widget
```

Use `from … import all` only for extension-method modules, which have nothing
else to name. In another library, or in a test, start with
`from Standard.Base import all` and then import what that does not export
(errors, widget helpers) by full name:

```
from Standard.Base import all
import Standard.Base.Errors.Illegal_Argument.Illegal_Argument
from Standard.Base.Widget_Helpers import make_regex_text_widget
```

A library's public API is what its `src/Main.enso` exports
(`export project.Column.Column`). Adding a type to the API means adding it
there.

## Public and private

Three mechanisms, from strongest to weakest:

- **`private` on a module.** Put `private` alone on the first line, before the
  imports. Code in other projects cannot import the module. Use it for
  everything under `src/Internal/`; about half of the existing `Internal`
  modules do.
- **`private` on a method or constructor.** The compiler and the runtime stop
  other projects from using it: `private _slice_text text char_ranges =`, or
  `private as_java self -> AwsCredential = …` on a type. A type's constructors
  must be all private or all public. Types themselves cannot be `private`; put
  one in a private module instead.
- **`private: true` in the doc comment** (see below). It only hides the entity
  from the component browser. Other Enso code can still call it, so it is still
  part of your API.

`private` means project-private: everything in the same library can use it.
Within a library, a leading underscore (`_slice_text`) marks a helper meant only
for the module that defines it. Put shared implementation in `src/Internal/`,
which other libraries must not import. Tests reach private code from a
`*_Internal_Tests` project (`Base_Internal_Tests`), which runs with the private
check off. Details: [Types-in-Practice](Types-in-Practice#private) and
[Semantics-Encapsulation](Semantics-Encapsulation).

## Signatures

Prefer inline type ascriptions, with the return type after `->`:

```
delete self (recursive : Boolean = False) -> Nothing ! File_Error =
```

Only inline ascriptions are checked at runtime. A separate signature line
(`at : Integer -> Any`) is still common in older code, but it is not checked.
Name the errors a method can return with `!` in the return type. Give arguments
defaults where there is a sensible one, so the component browser can call the
method without them; use `..Constructor` for an enum default
(`on_problems:Problem_Behavior=..Report_Warning`).

## Doc comments

Every public type, constructor and method has a `##` doc comment. It is
Markdown, indented to line up after the `## `. It may start with a YAML
front-matter block between `---` lines, which the GUI reads:

````
    ## ---
       group: Selections
       icon: select_row
       arguments:
         index: always
       ---
       Gets an element from the pair at a specified index (0-based).

       ## Arguments
        - `index`: The location in the pair to get the element from.

       ## Examples
       ### Get the last element.

       ```
             Pair.new 2 4 . at -1
       ```
    @index (t-> Widget.Numeric_Input minimum=0 maximum=t.length-1)
    at self index:Integer=0 = …
````

- **The description** comes first: what the entity does, written for users.
- **Sections** are `## Arguments` (one bullet per argument, ``- `name`: …``),
  `## Returns`, `## Errors`, `## Remarks` and `## Examples`. Each example has a
  `###` title saying what it shows, then a fenced code block.
- **Front-matter keys** are read by the GUI (the schema is in `metadata.ts` in
  `app/gui/src/project-view/components/ComponentHelp/`). The common ones are
  `group` (a component group from a `package.yaml`), `icon` (a symbol in the
  IDE's icon sprite; see [Style-Guide-Icons](Style-Guide-Icons)), `aliases`,
  `advanced`, `private`, `deprecated`, `unstable` and `suggested`.
- **`arguments`** says which arguments the node shows. It is a block map from an
  argument name to `always` (shown on the collapsed node), `selected` (also
  shown while the node is the only one selected) or `when_modified` (shown once
  set, otherwise reached through the ＋ menu; the default, so rarely written):

  ```
  ## ---
     group: Standard.Base.Selections
     icon: join
     arguments:
       on: always
       join_kind: selected
     ---
  join self right:Table on=… join_kind=… = …
  ```

  An argument with no default (or a `Missing_Argument` default) is always shown,
  so it is never listed. The compiler's `ArgumentDisplayCheck` warns about an
  unknown argument, an argument without a default, an unknown value or the flow
  form (`{a: b}`), and `lintEnso` makes that warning fail the standard library
  build. A `Widget` has no `display` or `label`: display is decided here, not by
  the annotation. A constructor's front matter also applies when it is used on
  its own, not only as a widget option.
- Put `private: true` on anything users should not pick in the graphical editor:
  helpers, error constructors, `to_display_text`.

An icon named in an `icon:` tag is effectively permanent: renaming it means
editing the `.enso` files that use it.

## Widgets

An argument's widget is an annotation on the line above the method, named after
the argument:

```
    @selector Widget_Helpers.make_column_name_selector
    @index (t-> Widget.Numeric_Input minimum=0 maximum=t.row_count-1)
    get_value self (selector : Text | Integer = 0) index:Integer=0 -> Any =
```

- The value is a `Widget` (from `Standard.Base.Metadata`), or a function from
  `self` to one, as in `t-> …` above.
- Reuse the shared builders before writing a new one:
  `Standard.Base.Widget_Helpers` (`make_regex_text_widget`, …) and, for tables,
  `Standard.Table`'s `Internal.Widget_Helpers`.
- A type that is often an argument provides its own `default_widget` method
  (`Locale.default_widget`, `Encoding.default_widget`), marked `private: true`.

## Errors

- **Return a dataflow error** for anything the caller can handle:
  `Error.throw (Illegal_Argument.Error "message")`. Use a specific error type
  (`Index_Out_Of_Bounds`, `File_Error`, `No_Such_Column`), not a bare text.
- **A new error type** has an `Error` constructor with its fields and a
  `to_display_text` method, both `private: true`; copy the shape of
  [`Illegal_Argument`](https://github.com/jdunkerley/enso/blob/develop/distribution/lib/Standard/Base/0.0.0-dev/src/Errors/Illegal_Argument.enso).
- **A missing required argument** defaults to `Missing_Argument.throw "name"`,
  as `Data.read path=(Missing_Argument.throw "path")` does.
- **Recoverable problems** (a row that fails to parse) take an
  `on_problems:Problem_Behavior=..Report_Warning` argument, and attach warnings
  or raise according to it.
- **Panics are for bugs**, not for bad input. Catch a Java exception at the
  boundary and turn it into a dataflow error, as
  `Illegal_Argument.handle_java_exception` does.

See [Types-in-Practice](Types-in-Practice#errors-and-warnings) for how errors
and warnings behave.

## Tests

Most libraries `X` have a test project `test/X_Tests/`, using `Standard.Test`. A
spec file mirrors the source path with a `_Spec` suffix
(`test/Base_Tests/src/Data/Pair_Spec.enso`) and exports `add_specs`:

```
from Standard.Base import all
import Standard.Base.Errors.Common.Index_Out_Of_Bounds

from Standard.Test import all

add_specs suite_builder =
    suite_builder.group "Pair" group_builder->
        group_builder.specify "should allow mapping" <|
            Pair.new 1 2 . map (+1) . should_equal (Pair.new 2 3)
        group_builder.specify "should fail out of bounds" <|
            Pair.new 1 2 . at 2 . should_fail_with Index_Out_Of_Bounds

main filter=Nothing =
    suite = Test.build suite_builder->
        add_specs suite_builder
    suite.run_with_filter filter
```

- Register the spec in the project's `src/Main.enso`, which calls every
  `add_specs`.
- Test dataflow errors with `should_fail_with`, and panics with
  `Test.expect_panic_with`.
- A change to a Java helper in `std-bits/` needs the matching test project run:
  nothing checks the boundary at compile time.

How to run a test project, and its traps, are on
[Building-and-Running](Building-and-Running#running-tests).
