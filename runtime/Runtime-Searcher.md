# Searcher

The language auto-completion feature requires an ability to search the codebase
using different search criteria. This document describes the Searcher module,
which consists of the suggestions database kept by the language server, and
where the ranking of results happens.

## Suggestions Database

Suggestions database holds entries for fulfilling the auto-completion requests.
The database is populated by analyzing the sources of the project and of the
libraries it loads.

API data types for the suggestions database are specified in the
[Language Server Message Specification](Language-Server-Protocol-Language-Server)
document.

### Database Structure

The repository interface is the `SuggestionsRepo` trait in
[`lib/scala/searcher`](https://github.com/jdunkerley/enso/tree/develop/lib/scala/searcher/src/main/scala/org/enso/searcher),
and its only implementation is `InMemorySuggestionsRepo`, which the language
server creates at startup (`MainModule`). It is an in-memory map from a numeric
suggestion id to a `Suggestion`, plus a version number that increases on every
change. Nothing is written to disk, so the database is rebuilt every time the
language server starts.

Suggestions are the `org.enso.polyglot.Suggestion` types from `polyglot-api`.
Their kinds are:

| Kind          | What it is                           |
| ------------- | ------------------------------------ |
| `Module`      | a module                             |
| `Type`        | a type definition                    |
| `Constructor` | a type's constructor                 |
| `Getter`      | a field getter generated for a type  |
| `Method`      | a method defined in a module or type |
| `Conversion`  | a `from` conversion method           |
| `Function`    | a function defined in a local scope  |
| `Local`       | a local binding                      |

Each entry carries its module, name, arguments (name, type, whether it is
suspended, and its default value if it has one), return type and documentation.
Methods and constructors also carry their annotations, and functions and locals
the scope where they are defined.

The repository supports reading all entries (`getAll`), inserting entries,
applying a tree of updates for a module (`applyTree`), applying actions such as
removing a module's entries (`applyActions`, `removeModules`), and clearing it
(`clean`).

### Static Analysis

The database is filled by analyzing the Intermediate Representation (`IR`)
parsed from the source.

Language constructs for suggestions database extracted from the `IR`:

- Modules
- Types and their constructors and getters
- Methods and conversions
- Functions
- Local assignments
- Documentation

In addition, it holds the locality information for each entry. Locality
information specifies the scope where the node was defined.

### Library Suggestions

Suggestions for the libraries a project loads are not built from their sources
each time. When a library is loaded, the runtime schedules a
`DeserializeLibrarySuggestionsJob`, which reads the library's suggestions cache
(`SuggestionsCache`, see [IR Caching](Runtime-IR-Caching)) and sends all its
entries to the language server in one notification. If the library has no cache,
the job schedules an `AnalyzeLibraryModuleJob` to build the suggestions from the
library's modules instead.

## Results Ranking

The language server does not search or rank suggestions. The client fetches the
whole database (`search/getSuggestionsDatabase`) and then follows the
`search/suggestionsDatabaseUpdates` notifications. Filtering and ranking happen
in the GUI's component browser, in
[`filtering.ts`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/project-view/components/ComponentBrowser/filtering.ts)
and
[`component.ts`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/project-view/components/ComponentBrowser/component.ts).

### Scope

Matches are scored by how the typed pattern matches an entry: a match on the
first word of the name ranks above a match on a later word, which ranks above a
match on initials. Inexact matches, matches on an alias, and matches on the
owner's name only are penalised.

### Type

When the component browser is opened for a value, entries whose `self` type
differs from the value's type get a small penalty. Ties are broken by group,
then by putting modules last, then by defining module.

## Implementation

The searcher primarily consists of:

- Suggestions database that stores suggestion entries.
- Search requests handler (`SuggestionsHandler`) that serves the database and
  capability requests, and listens to the notifications from the runtime.
- Suggestion builder (aka _indexer_, `SuggestionBuilder` in
  `runtime-suggestions`) that extracts suggestion entries from `IR` in compile
  time.

```

                                  +--------------------------------+
                                  |   SuggestionsRepo (in memory)  |
                                  +-----------------+--------------+
                                                    ^
                                                    |
            Capability, Database   +----------------+---+
 +--------+      Request           |                    |
 | Client +<---------------------->+ SuggestionsHandler |
 +--------+ Database Update        |                    |
            Notifications          +---------+----------+
                                             ^
                                             |
                             +---------------+-----------------+
                             |          RuntimeConnector       |
                             +-------+---------------+---------+
                                     ^               ^
        SuggestionsDatabaseModule-   |               |  SuggestionsDatabase-
        UpdateNotification           |               |  SuggestionsLoadedNotification
                         +-----------+------+   +----+-----------------------------+
                         | AnalyzeModuleJob |   | DeserializeLibrarySuggestionsJob |
                         +-----------+------+   +----------------------------------+
                                     ^
                                     | (after compiling a module)
                         +-----------+-------+
                         | EnsureCompiledJob |
                         +-------------------+

```

### Indexing

Indexing is a process of extracting suggestions information from the `IR`. To
keep the index in the consistent state, the runtime tracks whether each module
has been indexed (`ModuleIndexing`).

- When a module is compiled, `EnsureCompiledJob` schedules an `AnalyzeModuleJob`
  in the background. If the module has not been indexed yet, the job sends all
  suggestions extracted from the IR, with a `Clean` action for the module, so
  that the language server replaces the module's previous entries. If the module
  has been indexed, it sends only the difference between the suggestions before
  and after the recent edits.
- When the language server receives such an update, it applies it on the
  database and sends the appropriate updates to the subscribed clients.
- When a client asks for the database (`search/getSuggestionsDatabase`), the
  language server answers with an empty database, marks every module as not
  indexed in the runtime (`InvalidateModulesIndexRequest`), and the entries then
  arrive as updates. Renaming the project also marks its modules as not indexed.
- When the user deletes a file, we remove all entries with the corresponding
  module from the database and update the users.

Background jobs, including indexing, are held back until the language server
sends `StartBackgroundProcessing`.

### Suggestion Builder

The suggestion builder takes part in the indexing process. It extracts
suggestions from the compiled `IR`. It also converts `IR` locations represented
as an absolute char indexes (from the beginning of the file) to a position
relative to a line used in the rest of the project.

### Runtime Instrumentation

The suggestions database is not refined with runtime types. The types of
computed values reach the client separately, as expression updates of the
execution context (see [Execution Server Flow](Runtime-Execution-Server-Flow)).

### Search Requests

The request handler has direct access to the database. To resolve file paths to
module names (for example when a file is deleted), on startup the language
server loads the package definition from the root directory and obtains the
project name. Then, having the project name and the root directory path, it can
recover the module name from a file path.

The project name can be changed with the refactoring `renameProject` command. To
cover this case, the request handler listens to the `ProjectNameUpdated` event
and updates the project name accordingly.
