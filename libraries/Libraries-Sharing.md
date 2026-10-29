# Sharing Libraries

This document explains how to share Enso libraries.

**The fork runs no library repository.** Nothing in its build or release
publishes libraries, and its releases carry only IDE installers. There are two
ways to share a library:

- privately, as an archive that the recipient unpacks into their libraries
  directory;
- through a library repository that you host yourself, for example with the
  simple library server.

The `enso` runner used below is the one built from source:
`built-distribution/enso-engine-<version>-<os>-<arch>/enso-<version>/bin/enso`,
after `sbt buildEngineDistribution` (see
[Building and Running](Building-and-Running#building-and-running-the-engine-from-source)).

## Sharing Privately

To prepare the project for sharing, make sure that it has a proper `namespace`
field set in `package.yaml`. It should be set to something unique, like your
username.

To share an Enso library, all you need to do is to package the project into an
archive (for example ZIP) and share it (through e-mail, cloud drive services
etc.) with your peers. Now to be able to use the library that was shared with
you, you need to extract it to the directory `~/enso/libraries/<Project_Name>`
(where on Windows `~` should be interpreted as your user home directory, and
`~/enso` can be moved with `ENSO_HOME`).

Now you need to set up your project properly to be able to use this unpublished
library. The simplest way to do that is to set `prefer-local-libraries` in your
project's `package.yaml` to `true`. This will make all libraries from
`~/enso/libraries` take precedence over published libraries set-up in the
edition. Alternatively, if you do not want to override all libraries, but only
some of them, you can add a local library override, by adding a proper entry in
the `libraries` section of the `edition` in your project's `package.yaml`, like
shown below:

```yaml
edition:
   (...)
   libraries:
     - name: <namespace>.<Project_Name>
       repository: local
```

Now, you can use your library by adding a proper import to your project:

```
import <namespace>.<Project_Name>
```

A library placed next to the project that uses it (in the same parent directory)
is on the local library path too. See
[Library Resolution](Libraries-Editions#library-resolution) for the full rules.

## Publishing to a library repository

A library repository is a set of files served over HTTP, in the layout described
in [Library Repositories](Libraries-Repositories). The runner can compile a
library into that layout and upload it to a repository's upload endpoint.

### Compiling

```bash
enso --compile <path to library root>
```

This compiles the library and writes two files into its root: `manifest.yaml`,
listing the archives and the library's direct dependencies (found from its
imports), and `main.tgz`, an archive of the library's files.

### Uploading

```bash
enso --upload <URL> --in-project <path to library root>
```

`<URL>` is the repository's upload endpoint; for the simple library server it is
`http://<host>:<port>/upload`. `--in-project` is required. The upload builds a
fresh `main.tgz`, rewrites `manifest.yaml`, and posts `package.yaml`,
`manifest.yaml` and `main.tgz` with the library's `namespace`, `name` and
`version` as query parameters. The `version` in `package.yaml` must be a valid
semver string, and a repository refuses a version that it already has
(`409 Conflict`), so bump the version for each upload.

Pass `--auth-token <token>` if the repository needs authentication (it is sent
as an `Auth-Token` header), and `--hide-progress` to suppress progress bars.

### Hosting a repository

[`tools/simple-library-server`](https://github.com/jdunkerley/enso/tree/develop/tools/simple-library-server)
is a small Node.js server that serves a directory as a library and edition
repository. Uploads are off by default:

```bash
corepack pnpm install
ENSO_AUTH_TOKEN=<token> node tools/simple-library-server/main.js \
  --root <repo root> --port 8080 --upload constant-token
```

`--upload no-auth` accepts uploads without a token. Uploaded libraries land in
`<repo root>/libraries/<namespace>/<name>/<version>`, so the repository URL to
put in an edition is `http://<host>:<port>/libraries`. To use the library, a
project needs an edition that lists it with that repository;
[Try it out locally](Libraries-Repositories#try-it-out-locally) walks through a
whole round trip.

### The code

| Part                       | Where                                                                                                                                                              |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Runner options             | [`engine/runner/.../Main.java`](https://github.com/jdunkerley/enso/blob/develop/engine/runner/src/main/java/org/enso/runner/Main.java)                             |
| Upload and manifest        | [`lib/scala/library-manager/.../libraryupload`](https://github.com/jdunkerley/enso/tree/develop/lib/scala/library-manager/src/main/scala/org/enso/libraryupload)   |
| Downloading and resolution | [`lib/scala/library-manager/.../librarymanager`](https://github.com/jdunkerley/enso/tree/develop/lib/scala/library-manager/src/main/scala/org/enso/librarymanager) |
| Server                     | [`tools/simple-library-server/main.js`](https://github.com/jdunkerley/enso/blob/develop/tools/simple-library-server/main.js)                                       |

`LibraryUploadTest` in `lib/scala/library-manager` runs an upload against the
simple library server.

## Libraries in jar repositories

[`distribution/edition.template.yaml`](https://github.com/jdunkerley/enso/blob/develop/distribution/edition.template.yaml)
puts every library in one `jar:` repository, `release`: the
`std_image_repo.zip` asset on this fork's GitHub release. The build creates
`manifest.yaml` and `main.tgz` (the source archive) only for the libraries
listed in `uploadedLibraries` in `project/Editions.scala`, which is just
`Standard.Image` today (`librariesToUpload` in `build.sbt`). The release
workflow does not publish the zip yet. Every standard library, `Standard.Image`
included, is bundled with the engine and resolves from its `lib/` without a
download. `repository: local` cannot point at a bundled library, because it
searches only the user's local library roots.
