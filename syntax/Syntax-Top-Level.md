# Enso Top-Level Syntax

The top-level of an Enso file is non-executable: it holds definitions, and no
expression runs when the module loads. The top level may contain the following
constructs:

- A `private` line, before the imports, making the module project-private
- Imports and exports, including `polyglot java import`
- Type definitions
- Method definitions, including extension methods (`My_Type.name = ...`) and
  conversions (`My_Type.from (that : Other) = ...`)
- Module-level function definitions, which are methods on the module
- Type signatures and annotations for those definitions
- `foreign` function definitions
- Documentation comments

[Syntax-Reference](Syntax-Reference#definitions) shows the syntax of each.

## Main

The entry point for an Enso program is defined in a special top-level binding
called `main` in the file `src/Main.enso` of a project. The engine runner's
`--run` option takes either a project directory, where it runs that `main`, or a
single `.enso` file, where it looks for a definition of `main` in the file it is
provided.

```ruby
main = IO.println "Hello, World!"
```

[Building-and-Running](Building-and-Running#building-and-running-the-engine-from-source)
shows how to build the runner and call it.

## Against Top-Level Evaluation

At points during Enso's development it was up for debate as to whether we wanted
the language to have an executable top-level (akin to scripting languages like
Python). The answer was no. Most of the use cases for top-level code, such as
generating definitions or scripting, were expected to be covered by other means,
and top-level evaluation would let users write a lot of overly-magical code. The
scripting workflow is covered by running a file's `main` with `--run`.
