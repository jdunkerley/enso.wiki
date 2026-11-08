# Editions

This document describes the concept of Editions.

## What Is An Edition

An Edition, is in principle, a list of library versions that should be
compatible with each other. An Edition specifies the engine version and a set of
library versions that can be used together.

If a library included in an Edition depends on another library, that other
library must also be included in that Edition and the version at which it is
included must be compatible with the library that depends on it. Each Edition
may only include a single version of each library.

Thus, when a library is to be installed, its version is uniquely determined by
the selected Edition. A curated Edition file will guarantee that all libraries
are compatible which simplifies version resolution - the exact version that is
specified in the Edition is always used.

## The Edition File

The Edition file is a YAML file that can contain the following fields:

- `engine-version` which should be a semantic versioning string specifying the
  engine version that should be associated with that edition,
- `repositories` which defines the repositories which are sources of library
  packages, its format is [described below](#repositories),
- `extends` which can contain a name of another Edition that this Edition
  extends,
- `libraries` which defines the libraries that this Edition should include, its
  format is [described below](#libraries).

Every field is optional, but for an Edition file to be valid it must specify at
least the engine version to be used (either by specifying it directly or
extending another edition that specifies it).

### Repositories

The `repositories` field is a list of repository objects.

Each object must have:

- a `name` field which specifies the name under which this repository will be
  referred to in the rest of the file,
- a `url` field which specifies the URL of the root of that repository.

The `name` can be any string which only needs to be consistent with the names
used in the package definitions. The only reserved name is `local`, which is a
special repository name, as [explained below](#library-resolution).

### Libraries

The `libraries` field defines the set of libraries included in the edition.

Each library is represented by an object that must have:

- a `name` field which is the fully qualified name of the library (consisting of
  its prefix and the name itself),
- a `repository` field which specifies which repository this package should be
  downloaded from. The `repository` field should refer to the `name` of one of
  the repositories defined in the edition or to `local`,
- a `version` field which specifies which exact package version should be used
  when the library is imported; it is normally required, but if the `repository`
  is set to `local`, the version must not be specified as the version will only
  depend on what is available in the local repository,
- an optional `hash` that can be included to verify the integrity of the
  package.

The `hash` field is currently not implemented.

### Extending the Editions

An edition may extend another one by using the `extends` property specifying the
name of the edition that is to be extended. Henceforth we will call the edition
that is being extended 'the parent edition' and the other one 'the local
edition'.

The current edition inherits all configuration of the parent edition, but it can
also override specific settings.

If the `engine-version` is specified in the current edition, it overrides the
engine version that was implied from the parent edition.

If the current edition specifies its libraries, they are added to the set of
available libraries defined by the parent edition. If the current edition
defines a library that has the same fully qualified name as a library that was
already defined in the parent edition, the definition from the current edition
takes precedence. This is the most important mechanism of extending editions
that allows to override library settings.

The libraries defined in the current edition can refer to the repositories
defined both in the current edition and in the parent. However, if the current
edition defines a repository with the same name as some repository defined in
the parent edition, the definition from the current edition takes precedence for
the package definitions of the current definition, **but** the package
definitions in the parent edition are not affected (they still refer to the
definition from the their own edition). So you can shadow a repository name, but
you cannot override it for libraries from the parent edition - instead libraries
whose repository should be changed must all be overridden in the current
edition.

Extending editions can be arbitrarily nested. That is, an edition can extend
another edition that extends another one etc. The only limitation is that
obviously there can be no cycles in the chain of extensions. Multiple extensions
are resolved as follows: first the parent edition is completely resolved (which
may recursively need to first resolve its parents etc.) and only then the
current edition applies its overrides.

### An Example Configuration

```yaml
extends: 2021.4
engine-version: 1.2.3
repositories:
  - name: secondary
    url: https://example.com/
libraries:
  - name: Foo.Bar
    version: 1.0.0
    repository: secondary
```

The edition file shown above extends a base edition file called `2021.4`. It
overrides the engine version set in the parent edition to `1.2.3`. Moreover it
adds a library `Foo.Bar` from the `secondary` repository, or if `2021.4`
included the library `Foo.Bar`, its definition is overridden with the one
provided here.

## Edition Resolution

The edition configuration for a project is loaded from the `edition` section in
its `package.yaml` configuration. This 'per-project' edition has no assigned
names, but it can refer to other editions by their names (when extending them).
These editions are resolved using the logic below:

1. Each `<edition-name>` corresponds to a file `<edition-name>.yaml`.
2. The search paths are scanned in this order, and the first matching file wins:
   1. the `editions` directory of the currently running engine;
   2. the `editions` directories of installed engines;
   3. the custom edition search paths, defined by the `ENSO_EDITION_PATH`
      environment variable; if it is not defined, they default to
      `<ENSO_HOME>/editions`;
   4. the cache of downloaded editions, `$ENSO_DATA_DIRECTORY/editions`.

So a custom edition file cannot shadow an edition of the same name that is
bundled with an engine.

A file named `0.0.0-dev.yaml` in the cache is ignored. `0.0.0-dev` is the
edition every development build bundles and writes into the projects it
creates; a development build finds its own copy in its `editions` directory
first, and for an installed engine any cached copy is a stale file from another
build (upstream's lists every `Standard.*` library at `0.0.0-dev`, from a
repository that no longer serves them). With the cached file ignored, such a
project's edition is not found, and the runtime and the language server fall
back to the default edition, the one the running engine bundles. Other cached
editions are used as before. A development engine run without a language home that relied
on a hand-placed `$ENSO_DATA_DIRECTORY/editions/0.0.0-dev.yaml` falls back too;
put such a file on `ENSO_EDITION_PATH` instead, which is still searched.

If a project's edition cannot be found at all, the runtime runs it on the
default edition, with a warning in the log, and the language server's listings
do the same; the IDE learns of it from
[`library/listLoadFailures`](Language-Server-Protocol-Language-Server#librarylistloadfailures).

See [The Enso Distribution](Distribution-Overview) (stale) for definitions of
the directories. The search order is built in
[`EditionManager.scala`](https://github.com/jdunkerley/enso/blob/develop/lib/scala/edition-updater/src/main/scala/org/enso/editions/updater/EditionManager.scala)
and
[`DistributionManager.scala`](https://github.com/jdunkerley/enso/blob/develop/lib/scala/distribution-manager/src/main/scala/org/enso/distribution/DistributionManager.scala).

### Updating the Editions

The global user configuration file (`global-config.yaml`) can contain an
`edition-providers` list of URLs specifying edition providers that should be
used. If the field is missing there are no edition providers and nothing is
downloaded; add the URLs of your own providers. (Upstream's default,
`https://editions.release.enso.org/enso`, was removed in #412.)

These providers are queried only when the runner installs a project's
dependencies (`--preinstall-dependencies`) and the project's edition is not
found on the search paths above: the missing edition file is then downloaded to
the `$ENSO_DATA_DIRECTORY/editions` directory. The language server and a normal
`--run` only read the editions already on disk. Editions are assumed to be
immutable, so edition files that already exist on disk are not redownloaded.

### In this fork

A built engine bundles one edition, named after `ENSO_EDITION` (by default
`0.0.0-dev`, set in
[`project/Dependencies.scala`](https://github.com/jdunkerley/enso/blob/develop/project/Dependencies.scala)),
in its own `editions` directory. It is generated from
[`distribution/edition.template.yaml`](https://github.com/jdunkerley/enso/blob/develop/distribution/edition.template.yaml),
whose single repository, `release`, is a `jar:` URL for `std_image_repo.zip` on
this fork's GitHub release (nothing publishes the zip yet). The standard
libraries are bundled with the engine as well, so they resolve without any
download. `repository: local` cannot point at a bundled library: it searches
only the user's local library roots. The fork
publishes no editions and runs no edition provider or library repository; see
[Sharing Libraries](Libraries-Sharing) for hosting your own. The edition names
in the examples on these pages (`2021.4` and the like) are upstream's.

## Library Resolution

Below are listed the steps that are taken when resolving an import of library
`Foo.Bar`:

1. If and only if the project has `prefer-local-libraries` set to `true`, the
   library path is searched for sub-directories containing Enso packages. If any
   of such packages has a `package.yaml` that defines `namespace:Foo` and
   `name: Bar`, that local instance of the library is chosen. In this particular
   scenario the version check is skipped - whatever version is present in the
   local library path is used.
2. Otherwise, the list of libraries defined directly in the `edition` section of
   `package.yaml` of the current project is checked, and if the library is
   defined there, it is selected.
3. Otherwise, any parent editions are consulted; if they too do not contain the
   library that we are searching for, an error is reported.
4. Once we know the library version to be used:
   1. If the repository associated with the library is `local`, the local
      library path is searched for the first directory to contain the requested
      library and this path is loaded. If the library is not present on the
      library path, an error is reported.
   2. Otherwise, the edition must have defined an exact `<version>` of the
      library that is supposed to be used.
   3. If the library is already downloaded in the local repository cache (the
      directory `$ENSO_DATA_DIRECTORY/lib/Foo/Bar/<version>` exists), or is
      bundled with the engine, that package is loaded.
   4. Otherwise, the library is missing and must be downloaded from its
      associated repository (and placed in the cache as above).

By default, the local library path consists of two directories:

- `<ENSO_HOME>/libraries/`,
- the parent directory of the currently opened project.

This allows the user to access libraries that are placed next to the current
project (although ones located in the Enso home still take precedence). Still,
to access local libraries they either have to be defined in the edition, or the
`prefer-local-libraries` flag must be set to `true`.

The first of these can be overridden by setting the `ENSO_LIBRARY_PATH`
environment variable. It may include a list of directories (separated by the
system specific path separator); the first directory on the list has the highest
precedence. If the environment variable is defined, it replaces
`<ENSO_HOME>/libraries/`; the parent directory of the project is still searched
after it.

If `prefer-local-libraries` is `false`, and the edition does not define a
library at all, when trying to resolve such a library, it is reported as not
found even if a local version of it exists. That is because auto-discovery of
local libraries is only done with `prefer-local-libraries` set to `true`. In all
other cases, the `local` repository overrides should be set explicitly.

### Installed Libraries

A project's _installed_ libraries are the ones it can resolve without a
download: the edition's libraries (with its parents') that are in the cache or
bundled with the engine, plus, when `prefer-local-libraries` is `true`, every
local library. `InstalledLibraries.find`
([library-manager](https://github.com/jdunkerley/enso/blob/develop/lib/scala/library-manager/src/main/scala/org/enso/librarymanager/InstalledLibraries.scala))
lists them, sorted by name, and two features use it:

- `Meta.lookup_services` returns the service providers of every installed
  library, not only of the imported ones: the loaded libraries' first, then the
  others by name, loading a library when its provider is first resolved. So a
  database backend shows in `Database.connect`'s dropdown, and a file format
  reads, without an import. `loaded_only=True` restricts it to the loaded
  libraries (Note [Service Discovery Over Installed Libraries] in
  `LookupServicesNode`).
- The language server's
  [`library/listPublicTypes`](Language-Server-Protocol-Language-Server#librarylistpublictypes)
  returns the `public-types` each installed library declares in its
  `package.yaml` (see
  [Distribution-Packaging](Distribution-Packaging#other-fields)).
