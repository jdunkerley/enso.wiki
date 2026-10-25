# Comments

Enso supports two types of comments:

- **Disable Comments:** Disable comments are ordinary line comments. They
  remove the rest of a line from the program.
- **Documentation Comments:** Documentation comments allow users to attach
  documentation to language constructs. This documentation can later be rendered
  to produce user-accessible HTML documentation, similar to tools included with
  most programming languages.

## Disable Comments

Disable comments are the standard form of comment seen in a programming language
in that they prevent a given piece of code from executing. In Enso, they are
created by prefixing the expression to disable with the `#` character.

Disable comments in Enso do not have their contents validated, and continue from
the `#` character to the end of the line.

```ruby
x = y + z # here is some commented text
```

Disable comments are _not_ allowed inside textual interpolations.

## Freeze Comments

There are no freeze comments. The parser instead has the `FREEZE` and `SKIP`
expression macros, which are compiler hooks for nodes; `FREEZE e` currently
compiles as `e`. See [Syntax-Reference](Syntax-Reference#expressions).

## Documentation Comments

Documentation comments allow users to attach documentation to Enso language
constructs that can later be displayed in a rich format for users of the API.
Such comments are automatically connected to the language construct, and can be
used both for displaying static documentation as well as providing dynamic help
to the user in the IDE itself.

A documentation comment in Enso is a _block_, and the block is started with a
double `#` character at the start of a line. The block continues through every
following line indented deeper than the `##` (see
[blocks](Syntax-Layout#indented-blocks) for more information). By way of
example:

```
## My documentation comment
   continues all the way down
   until I unindent again.
```

Documentation blocks are associated with the _next_ entity in the file (a type,
constructor, method, binding or case branch), except for if they occur as the
_very first_ entity in the file. In this case, they are treated as the module's
documentation.

Documentation comments are _not_ allowed inside textual interpolations.

The tool that generates this documentation aims to be fairly robust, and tries
to assign produce sensible results even if the user makes a mistake. Such
mistakes will be highlighted to the user.

The documentation is using
[Markdown](https://www.markdownguide.org/basic-syntax/) syntax with some
additional features, outlined below.

### YAML frontmatter

Documentation can start with an optional YAML frontmatter section, containing
entry metadata. This section is delimited by `---` lines, as follows:

```
## ---
   icon: data_input
   suggested: 1
   macros:
    - equals: filter=..Equal
   ---
   Documentation continues here in Markdown format.
```

The following keys are supported:

- `added` (string): Used to describe when a given construct was added to the
  library.
- `advanced` (boolean): Items that are _not_ private, but are for power users.
- `aliases` (array of strings): A name or names under which the documented
  entity will display in the searcher.
- `group` (string): Used to group constructs together in the searcher and
  documentation.
- `icon` (string): Used to provide an icon for the construct in the searcher and
  nodes.
- `deprecated` (boolean): Used for constructs that should no longer be used and
  that may be removed in the future.
- `modified` (string): Used for constructs that have had their behaviour change
  after a certain version of the library.
- `private` (boolean): Used to describe constructs that are private in the
  language.
- `removed` (string): Used to describe constructs that have been removed and are
  no longer functional.
- `unstable` (boolean): Used for items that are not yet considered stable.
- `upcoming` (string): Used to describe constructs that will be added in future
  versions of the library.
- `macros` (array of key-value pairs): Used to define macros for automatic
  expansion when the entry is selected in the component browser. Each macro
  consists of a key (name) and a value (expansion).
- `suggested` (number): Used to suggest a priority for the entry in the
  component browser. Lower the number, higher the priority.

Each key in the metadata is optional. The IDE validates these keys in
[`metadata.ts`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/project-view/components/ComponentHelp/metadata.ts).

### Tables

Documentation supports tables, with the syntax described
[here](https://www.markdownguide.org/extended-syntax/#tables).
