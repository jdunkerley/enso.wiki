# Enso Libraries Packaging

Given the nature of Enso as an open-source programming language and platform, it
is crucial that we provide users with an extensible package management system.
This document describes the current state of our packaging efforts.

## Enso Package Structure

The general directory structure of an Enso package is as follows:

```
My_Package
├── package.yaml
├── polyglot
│   ├── java
│   │   └── jar.jar
│   └── js
│       └── library.js
├── src
│   ├── Main.enso
│   └── Sub_Module
│       ├── Helper.enso
│       └── Util.enso
├── visualizations (optional, projects only)
│   └── ...
└── data (optional)
```

### The `src` Directory

The `src` directory contains all Enso sources, organized in a hierarchical
structure. The structure of this directory dictates how particular modules are
imported in all of Enso code.

Note that all files and directories in this subtree must be named according to
the Enso style for referent names (i.e. `Upper_Snake_Case`, see
[the syntax specification](Syntax-Naming#naming-constructs)).

A file located at the path `My_Package/src/Sub_Module/Helper.enso` will be
imported like so:

```ruby
import My_Package.Sub_Module.Helper
```

Please note the following:

- The name of the package appears as the first segment of the name.
- The package name is not specified by the containing directory's name, but
  rather it is described in the `package.yaml` file.

The exact transformation is as follows:

1. The name of the package becomes the first segment of the qualified module
   name.
2. Any subdirectories on the path from the `src` directory to the source file
   are appended as consecutive segments.
3. The name of the source file, with the `.enso` extension stripped, becomes the
   last segment.

### The `polyglot` Directory

The `polyglot` directory contains per-language subdirectories containing files
used by the supported polyglot languages. The contents of each subdirectory is
specified on a per-language basis, in the [polyglot documentation](Polyglot).

The way to populate the `polyglot` directory is _language dependent_. It is
different for JavaScript or Python, etc. A tutorial describing how to
incorporate a
[Java library](Polyglot-Java#download-a-java-library-from-maven-central) is
available.

### The `data` Directory

The `data` directory contains any data files and resources that the user needs
quick access to. Allows referring to resource files in a location-independent
way, by using the `enso_project.data` method.

### The `package.yaml` File

`package.yaml` describes certain package metadata, such as its name, authors and
version. It also includes the list of extra dependencies of the package
(dependencies that are not present in the resolver or need a version override).
The following is an example of this manifest file.

```yaml
license: MIT
name: My_Package
version: 1.0.1
edition:
  extends: 2026.1.1
  libraries:
    - name: Foo.Bar
      version: 1.2.3
      repository: main
prefer-local-libraries: false
authors:
  - name: John Doe
    email: john.doe@example.com
maintainers:
  - name: Jane Doe
    email: jane.doe@example.com
```

The following is the specification of the manifest fields. Fields marked as
**Optional (required for publishing)** are completely optional during
development - if not specified, their default values will be used. However, they
must be specified before publishing the package. A package missing any of these
fields cannot be published.

#### normalized-name

**Optional** _String_: The name that will be used as a prefix to the module
names of the project. If not set, it will be derived from the project `name`.

#### license

**Optional (required for publishing)** _String_: The short license name of this
package. Defaults to empty, meaning the package is not safe for use by third
parties.

#### edition

**Optional (required for publishing)** _Edition_: Defines the Edition settings
of the package that determine the engine version and library resolution
settings. It is a sub-setting that can consist of multiple fields, see
[the Edition documentation](Libraries-Editions#the-edition-file) for the format
description.

The field may also be just an edition name, which is short for an edition that
`extends` it:

```yaml
edition: 2026.1.1
```

If the `edition` field is not specified, a default edition is used.

#### enso-version

**Removed** _String_: The pre-edition way of choosing the engine version. The
current tools no longer read it; use `edition` (and its `engine-version`)
instead.

#### version

**Optional (required for publishing)** _String_: The
[semantic versioning](https://semver.org/) string, in the `major.minor.patch`
format. If not set, it defaults to `dev` (which can be used for development, but
is not a valid version for publishing).

#### authors

**Optional** _List of contacts_: The name(s) and contact info(s) of the
author(s) of this library.

A contact is of the form:

```yaml
name: Contact Name
email: email@example.com
```

Both `name` and `email` fields are optional, but at least one of them has to be
present.

#### maintainers

**Optional** _List of contacts_: The name(s) and contact info(s) of the current
maintainer(s) of this library, in the same format as `authors` above.

#### prefer-local-libraries

**Optional** _Boolean_: A flag that tells the library resolver to prefer local
library versions over the ones specified by the edition configuration. This is
useful to make all local libraries easily accessible, but in more sophisticated
scenarios individual `local` repository overrides should be used instead of
that. See [Library Resolution](Libraries-Editions#library-resolution) for more
details.

If the flag is not specified, it defaults to `false`, delegating all library
resolution to the edition configuration. Newly created projects leave it out.

#### Other fields

- `namespace` (**Optional** _String_): the namespace the package's modules are
  published under. Defaults to `local`; the standard libraries use `Standard`.
- `component-groups` (**Optional**): the groups of components the IDE's
  component browser shows for this library.
- `services` (**Optional**): the service provider implementations this library
  registers, as `provides`/`with` pairs.
- `jvm` (**Optional** _Boolean_): ignored: it chose the JVM over the Native
  Image, which was removed (the project runs on the JVM).
- `labels` (**Optional** _List of strings_): the labels the IDE shows on the
  project.
- `public-types` (**Optional** _List of strings_): the capitalised names the
  library's `src/Main.enso` exports (`public-types: [DuckDB]`). The IDE reads
  them through `library/listPublicTypes` to add an import for a library the
  project does not import yet. Every standard library outside the core set
  (Base, Table, Database, Visualization, Test) declares it, and
  `tools/ci/check-workflows.mjs` (`checkPublicTypes`) fails when the list
  differs from `Main.enso`'s exports. Unlike `labels`, a malformed list fails
  the package.
- `catalogue` (**Optional** _Boolean_, default `true`): whether `enso --compile`
  writes the library's `catalogue.json` (its global suggestions, minus private
  entries and `Internal` modules, with a `sourceHash` of its sources) next to
  `package.yaml`. The language server inserts the catalogues of installed
  libraries the project has not loaded into the suggestion database, so the
  component browser lists their components before an import. An IDE-internal
  library sets `catalogue: false` (`Standard.Visualization`).

The fields are decoded in
[`Config.scala`](https://github.com/jdunkerley/enso/blob/develop/lib/scala/pkg/src/main/scala/org/enso/pkg/Config.scala).

### The `visualizations` Directory

A project (not a library) may contain custom visualizations for the IDE in a
`visualizations` directory at its root. The IDE watches that directory, compiles
each `.vue` file in it, and reloads a visualization when its file changes
([`stores/visualization/index.ts`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/project-view/stores/visualization/index.ts)).

## Build Reproducibility

Builds are reproducible through editions: a project's edition fixes the engine
version and the version of every library it uses. See
[Libraries-Editions](Libraries-Editions).
