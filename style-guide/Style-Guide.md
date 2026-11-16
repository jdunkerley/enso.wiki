# Enso Developer Style Guides

This section contains the style guides for developers working on the various
languages that make up the Enso project. In each one, the formatter and linter
configuration is the authority: a guide covers only what they leave open, plus
the conventions the code clearly follows.

- [Scala](Style-Guide-Scala)
- [Java](Style-Guide-Java)
- [Rust](Style-Guide-Rust)
- [TypeScript](Style-Guide-Typescript)
- [Vue](Style-Guide-Vue)
- [Enso](Style-Guide-Enso)
- [Enso doc comments](Style-Guide-Enso-Docs)

Our documentation and configuration have a style guide too:

- [Markdown and YAML](Style-Guide-Markdown)

The IDE's icons have a drawing guide:

- [Icons](Style-Guide-Icons)

## Formatting cheat sheet

[Building-and-Running](Building-and-Running#formatting-and-lint) has the full
table of CI checks and fixes. In short:

| Language                      | Fix                                          | Check                                                       |
| ----------------------------- | -------------------------------------------- | ----------------------------------------------------------- |
| TS, Vue, JSON, Markdown, YAML | `corepack pnpm format`                       | `corepack pnpm ci:prettier`, `ci:lint`, `ci:typecheck`      |
| Scala, Java, sbt              | `sbt "scalafmtAll; javafmtAll; scalafmtSbt"` | `sbt "scalafmtCheckAll; javafmtCheckAll; scalafmtSbtCheck"` |
| Rust                          | `cargo fmt`                                  | `cargo fmt -- --check`                                      |
| Enso                          | (no formatter)                               | `sbt checkEnsoSyntax`, `sbt lintEnso`                       |
