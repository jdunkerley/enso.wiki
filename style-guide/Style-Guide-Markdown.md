# Markdown and YAML Style Guide

Markdown's primary strength is that it's readable in its source form as well as
its rendered form. In the team we seem to have our reading time split evenly
between the two, and so creating a readable format for our markdown
documentation is very important. The same goes for our YAML configuration.

## Automated Formatting

The bulk of the heavy lifting for formatting both Markdown and YAML is done by
the formatter [prettier](https://prettier.io). One command formats the whole
repository; run it before every pull request:

```bash
corepack pnpm format          # prettier --write .
corepack pnpm ci:prettier     # prettier --check, as CI runs it
```

The options are in
[`.prettierrc.yaml`](https://github.com/jdunkerley/enso/blob/develop/.prettierrc.yaml).
Markdown files wrap at 80 columns with `proseWrap: "always"`, so prettier
re-flows every paragraph. YAML uses prettier's defaults. To format only the
GitHub workflows, run `corepack pnpm format:workflows`.

For instructions on how to install it, please see our
[contributing guidelines](https://github.com/jdunkerley/enso/blob/develop/docs/CONTRIBUTING.md#getting-set-up-documentation).

If you notice files in generated code being formatted by prettier, please add
them to the
[`.prettierignore`](https://github.com/jdunkerley/enso/blob/develop/.prettierignore)
file.

When bumping the version of prettier, please commit the resultant documentation
and configuration formatting changes along with the bump as a separate PR from
any functional code changes.

## CI

The `gui-pull-request` workflow runs `ci:prettier` on every pull request, even
one that changes only Markdown. The one exception is a pull request that changes
only `docs/superpowers/**` (specs and plans): it starts no workflow at all, so
run `corepack pnpm ci:prettier` yourself before merging it.

The workflows under `.github/workflows/` are also checked by the `workflow-lint`
workflow (`tools/ci/check-workflows.mjs` and actionlint). See
[CI-and-Workflows](CI-and-Workflows).

This wiki is a separate repository, and nothing checks it. Wrap its pages at 80
columns as prettier would.

## Manual Formatting

Unfortunately, however, prettier doesn't cope with _all_ of the requirements
that we place on our markdown source files to ensure that they're both easy to
read and easy to navigate.

The following elements require manual formatting.

### Headings

Section headings use sentence case: capitalise the first word and proper names
only. Where the title refers to the name of an in-language construct, the
capitalisation should match that of the language construct, and it should be
surrounded in backticks (`` ` ``).

### Table of Contents

Do not write a table of contents by hand. GitHub generates one for every
Markdown file and wiki page.

A document whose structure needs level-four headings to be navigable is usually
indicative of portions of the document needing to be extracted.
