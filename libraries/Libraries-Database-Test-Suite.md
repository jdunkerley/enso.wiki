# Testing a Database Backend

`Standard.Database_Test_Suite` is the conformance suite every database backend
runs against itself: the table operations that the in-memory table also runs,
and the database specs (connections, uploads, transactions, the query IR). The
built-in backends (SQLite, PostgreSQL, DuckDB, SQL Server, Snowflake, Redshift)
run it from their own test projects, and a backend published through the library
system can run the same tests.

## The descriptor

A backend describes itself with a `Backend`; the suite derives the table
builders, the shared lazy connection, the test tables and the capability
questions from it:

```enso
import Standard.Database_Test_Suite
from Standard.Database_Test_Suite import Backend, Known_Issue, Suite_Part

duckdb_backend =
    Backend.Value "DuckDB In-Memory" (_ -> Database.connect DuckDB.In_Memory) temporary_tables=False known_failures=[Known_Issue.Filter_After_Distinct] parts=[Suite_Part.Common, Suite_Part.Table_Operations]

add_specs suite_builder =
    Database_Test_Suite.add_specs suite_builder duckdb_backend
```

That is the whole of `test/DuckDB_Tests/src/DuckDB_Spec.enso` apart from its
imports and `main`.

| Argument                  | Default          | Meaning                                                             |
| ------------------------- | ---------------- | ------------------------------------------------------------------- |
| `name`                    | —                | The groups' prefix: `"[DuckDB In-Memory] "`. Specs never read it.   |
| `connect`                 | —                | Opens a new connection; called with `Nothing`.                      |
| `temporary_tables`        | `True`           | Whether the specs' tables are temporary.                            |
| `persistent_connections`  | `True`           | Whether a new connection sees an earlier one's tables.              |
| `known_failures`          | `[]`             | The backend's `Known_Issue`s.                                       |
| `run_advanced_edge_cases` | `True`           | The slower edge cases; `ENSO_ADVANCED_EDGE_CASE_TESTS` forces them. |
| `parts`                   | `Suite_Part.all` | `Common`, `Table_Operations`, `Upload`, `IR`, `Transactions`.       |
| `is_integer_type`         | `.is_integer`    | Which value types count as integers.                                |

## Capabilities come from the dialect

The suite asks the connection's dialect what it supports: `is_feature_supported`
(`Feature`), `flagged` (`Dialect_Flag`), `is_operation_supported`, and
`check_aggregate_support` for aggregates. A backend that behaves differently
answers differently there; the suite has no list of backends, and a policy check
fails any spec that tests a backend's name.

## Known issues

A failure that is a bug is a `Known_Issue`: a closed set, each with a
description and the issue that tracks it. A spec it affects is pending ("Known
issue: … (URL)") for the backends that list it. To add one: a constructor in
`Known_Issue.enso`, its `description` and `issue_url`, the spec asking
`setup.has_known_issue` or `setup.pending_for`, and the backend's
`known_failures`.

## Your own specs

`Database_Test_Suite.add_specs` returns the `Test_Setup` it used. A backend's
own specs take it to share the connection (`setup.default_connection.get`) and
the builders. Without a configured database, register one pending group instead
of calling `add_specs`.

## Where it lives

- `distribution/lib/Standard/Database_Test_Suite/` — the suite (its `CLAUDE.md`
  has the step-by-step guide).
- `test/SQLite_Tests`, `test/Postgres_Tests`, `test/DuckDB_Tests`,
  `test/Microsoft_Tests`, `test/Snowflake_Tests`, `test/AWS_Tests` — the
  built-in backends; `test/Table_Tests` runs the in-memory table.
- Design: `docs/superpowers/specs/2026-10-31-database-test-suite-design.md`.
