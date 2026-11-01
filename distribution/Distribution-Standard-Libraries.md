# Standard Libraries

The source tree has 20 standard libraries, all in the `Standard` namespace. Their
Enso sources are in
[`distribution/lib/Standard/`](https://github.com/jdunkerley/enso/tree/develop/distribution/lib/Standard),
one directory per library, each versioned as `0.0.0-dev` in the sources; the
build copies them into the engine under the release version (see
[Distribution-Overview](Distribution-Overview)). Their Java helpers are in
[`std-bits/`](https://github.com/jdunkerley/enso/tree/develop/std-bits).

## The libraries

| Library        | What it provides                                                                 |
| -------------- | -------------------------------------------------------------------------------- |
| `Base`         | Core types and data structures, files, HTTP, errors, date and time. Every other library imports it. |
| `Table`        | In-memory tables: loading, transforming and analysing tabular data.             |
| `Database`     | Database-backed tables (`DB_Table`) and connections; the Postgres-family dialect base. |
| `Database_Test_Suite` | The conformance suite database backends run against themselves; a test library, not in the IDE installer and for now only in a source build. |
| `Postgres`     | The PostgreSQL backend. |
| `SQLite`       | The SQLite backend (in memory or file) and the `.db` file format. |
| `DuckDB`       | The DuckDB backend, in memory or on a `.duckdb` file.                            |
| `Snowflake`    | The Snowflake backend.                                                           |
| `Microsoft`    | The SQL Server and Azure SQL backend, OneDrive and Azure Blob Storage.          |
| `Generic_JDBC` | Connections through any other JDBC driver, with in-memory results.               |
| `AWS`          | S3, Redshift and SES.                                                            |
| `Google`       | Google Sheets, Google Analytics and Google credentials.                           |
| `Google_Api`   | Deprecated placeholder for the old name of `Google`; kept so old workflows still import. |
| `Saas`         | Salesforce, Strava, and email over SMTP.                                        |
| `Tableau`      | Reading and writing Tableau Hyper (`.hyper`) files.                              |
| `Image`        | Reading, writing and transforming images, through OpenCV.                        |
| `Geo`          | Latitude and longitude, distances, and GeoJSON to table.                         |
| `Examples`     | Sample data used by the examples in documentation comments.                      |
| `Test`         | The test framework that the `test/*_Tests` projects use.                          |
| `Visualization`| Preprocessors for the IDE's visualizations. Not for user code.                   |

Each library has a `CLAUDE.md` next to its `package.yaml`
(`distribution/lib/Standard/<Library>/0.0.0-dev/CLAUDE.md`) describing its
public API and pitfalls, and the index of them is
[`distribution/lib/Standard/CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/distribution/lib/Standard/CLAUDE.md).

## Importing

`Base` is meant to be imported unqualified at the top of every file:

```enso
from Standard.Base import all
```

Other libraries are imported the same way, or by name:

```enso
from Standard.Table import Table
from Standard.Database import all
from Standard.Test import Test
```

A library's public API is what its `src/Main.enso` exports. Modules under
`src/Internal/` are private and should not be imported.

## Builtins

Some types and methods are primitives implemented in the interpreter. They are
still declared in `Base`'s sources, with an `@Builtin_Type` or
`@Builtin_Method` body, and re-exported from there like everything else. Import
them from `Base`, never directly.

## Documentation comments

All public functionality is documented by a `##` comment _above_ its
definition. A typical one, from `Vector.enso`:

````enso
    ## ---
       group: Selections
       icon: order
       ---
       Reverses the vector, returning a `Vector` with the same elements, but in
       the opposite order.

       ## Examples
       ### Reverse a two-element vector.

       ```
             [1, 2].reverse
       ```
    reverse : Vector Any
````

Such documentation blocks contain:

- **Metadata (optional):** a block between `---` lines, read by the IDE, for
  example `group`, `icon`, `advanced: true` or `private: true`.
- **Description:** what the entity does, written for users.
- **Arguments:** an `## Arguments` section with one bullet per argument.
- **Further sections (optional):** headed with `###`, such as implementation
  notes or computational complexity.
- **Examples:** an `## Examples` section with one or more examples, each with a
  one-sentence description.

The type signature describes the expected argument types; it may also give
defaults for the arguments.

### Examples

All documentation blocks should contain examples of how to use the associated
functionality. An example is either:

1. **Stand-alone:** a single Enso expression that can be pasted into any method
   body and will execute.
2. **Example method:** a method named `example_*` that provides the example.
   These are used when specific imports are necessary to run the example, or
   when multiple lines are needed.

All examples assume that `from Standard.Base import all` is in effect in the
file into which they are pasted.

The
[`Examples`](https://github.com/jdunkerley/enso/tree/develop/distribution/lib/Standard/Examples/0.0.0-dev)
library contains data for use in examples. If an example needs non-trivial data
to operate on, put it there.

## General notes

- Enso has access modifiers: a module whose first line is `private`, or a
  method declared `private`, cannot be used from outside its project. See
  [Types-Access-Modifiers](Types-Access-Modifiers). Entities marked
  `private: true` in their documentation metadata are not for public use
  either, even though the language does not enforce it.
- The `Standard.Base.Meta` functionality is considered unstable, as it is
  inherently tied to the internals of the compiler and the interpreter.
