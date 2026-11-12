# Building and Running

This repository holds two products, the Enso engine and the Enso IDE, built by
three tools. There is no orchestrator above them, so use the tool that owns the
part you are changing:

- **`corepack pnpm`** builds the TypeScript monorepo: the GUI, the Electron
  client, ydoc and the rest of `pnpm-workspace.yaml`.
- **`sbt`** builds the Scala/Java engine and the standard library's Java helpers
  (`build.sbt`).
- **`corepack pnpm --filter build-scripts run <command>`** runs the tasks that
  span tools
  ([`tools/build-scripts`](https://github.com/jdunkerley/enso/tree/develop/tools/build-scripts)).
- **`cargo`** builds the Rust parser, and nothing else. sbt and
  `corepack pnpm install` run it for you.

Always use `corepack pnpm`, never bare `pnpm` or `npm`. The pnpm version is
pinned by `packageManager` in the root `package.json`, and the `postinstall`
script re-invokes the package manager in a way that a separately installed pnpm
can break.

## Prerequisites

| Tool                            | Pinned in                                                         |
| ------------------------------- | ----------------------------------------------------------------- |
| Node                            | `.node-version`                                                   |
| pnpm, through corepack          | `packageManager` in `package.json`                                |
| GraalVM JDK, as the default JVM | `graalVersion` in `project/Dependencies.scala`                    |
| sbt                             | `sbt.version` in `project/build.properties` (held; see its note)  |
| `flatc` on the `PATH`           | `toolchain.flatc` in `build-config.yaml`                          |
| Rust, through rustup            | `rust-toolchain.toml` (installs itself on the first `cargo` run)  |
| GraalPy (optional)              | `toolchain.graalpy` in `build-config.yaml`; only `Examples_Tests` |

Node 25 and later no longer bundle corepack: run `npm install -g corepack` once.
The native `enso` runner needs a C compiler (`gcc`, Xcode, or MSVC on Windows).
On Windows you also need Developer Mode (for symlinks) and a non-WSL `bash.exe`
on the `PATH`, such as Git's `C:\Program Files\Git\bin`.

Check what you have against the pins. `toolchain-check` names each tool that
differs and how to install the right one:

```bash
corepack pnpm install
corepack pnpm --filter build-scripts run toolchain-check
```

## The build-scripts commands

Each runs as `corepack pnpm --filter build-scripts run <command>`.

| Command                          | What it does                                                         |
| -------------------------------- | -------------------------------------------------------------------- |
| `version`                        | Computes `ENSO_VERSION`, `ENSO_EDITION` and `ENSO_RELEASE_MODE`      |
| `toolchain-check`                | Compares the installed toolchain with the pins                       |
| `stdlib-api-check`               | Regenerates each `docs/api` with the built engine and diffs it       |
| `ide-build`                      | Packages an installer from an existing `dist/gui` and `dist/backend` |
| `ide-local`                      | Builds the whole IDE installer from this checkout (below)            |
| `stdlib-test <suite>`            | Runs a CI Standard Library suite (`--only A_Tests`, `--dry-run`)     |
| `junit-compare <old> <new>`      | Compares two JUnit result directories, project by project            |
| `release <action>`               | The release workflow's steps; run only `promote` locally             |
| `test:unit`, `typecheck`, `lint` | The package's own checks                                             |

To put the version in your shell:
`eval "$(corepack pnpm --silent --filter build-scripts run version)"`.

## Building an IDE installer locally

```bash
corepack pnpm install
corepack pnpm --filter build-scripts run ide-local
```

This runs `sbt buildEngineBundle` (the launcher scripts are the only launchers),
copies the bundle to `dist/backend`, builds the GUI into `dist/gui`, and
packages both with electron-builder into `dist/ide`. Expect about an hour from a
clean checkout. `--mode <vite mode>` picks the GUI's Vite mode.

- **On Windows, run it from a Visual Studio "Developer PowerShell" or "x64
  Native Tools Command Prompt".** The native images need MSVC, and the command
  stops at once without it.
- It deletes `dist/backend`, `dist/gui` and `dist/ide` when it starts, so a
  failed run never leaves an old installer behind. The engine still builds
  incrementally; run `sbt clean` first for a clean one.

## Running the IDE in dev mode

```bash
corepack pnpm install
corepack pnpm run compile
corepack pnpm run dev:gui
```

`dev:gui` starts the GUI's Vite dev server (`dev:vite` in `app/gui`) with hot
reload. Its project-manager-shim looks for an `enso` runner in
`ENSO_ENGINE_PATH`, then under `built-distribution/`, then `dist/backend`.
Nothing is downloaded: with no engine, the dev server warns at start-up and
project requests fail until you run `sbt buildEngineDistribution` (no restart
needed). `ENSO_ENGINE_ARGS` passes extra arguments to the runner, such as
`--log-level trace`.

To run the Electron app instead, put an engine bundle in `dist/backend` (one
`ide-local` run does it), then run `corepack pnpm --filter enso run watch:linux`
(or `watch:macos`, `watch:windows`).

## Building and running the engine from source

```bash
sbt buildEngineDistribution
sbt "runEngineDistribution --run path/to/Project"
```

The engine lands in
`built-distribution/enso-engine-<version>-<os>-<arch>/enso-<version>/`, with the
runner in its `bin/`.

| sbt task                         | Use                                                                       |
| -------------------------------- | ------------------------------------------------------------------------- |
| `buildEngineDistribution`        | The engine and the standard library indexes                               |
| `buildEngineDistributionNoIndex` | The same without the indexes; faster                                      |
| `runEngineDistribution <args>`   | Builds (without indexes), then runs the runner with `<args>`              |
| `buildEngineBundle`              | The engine bundle the IDE ships                                           |
| `syntax-rust-definition/compile` | Regenerates the parser's Java; see [Rust-Parser-Build](Rust-Parser-Build) |

`runEngineDistribution` turns on assertions and runs from the project's parent
directory for you. The runner is always the launcher scripts in
`distribution/bin`: the Native Image and the `ENSO_LAUNCHER` option that chose
it were removed (see
[Infrastructure-Native-Image](Infrastructure-Native-Image)). GraalVM detection
is in
[`project/GraalVM.scala`](https://github.com/jdunkerley/enso/blob/develop/project/GraalVM.scala).
For sbt itself, see [SBT-Cheatsheet](SBT-Cheatsheet).

## Running tests

| What                  | Command                                                  |
| --------------------- | -------------------------------------------------------- |
| TypeScript unit tests | `corepack pnpm run ci:unit-test` (after `compile`)       |
| GUI Playwright tests  | `corepack pnpm --filter enso-gui run test:integration`   |
| Playwright's browser  | `corepack pnpm --filter enso-gui run playwright:install` |
| Electron end-to-end   | `corepack pnpm -r --filter enso ide-integration-test`    |
| Engine JVM tests      | `sbt test`, or `sbt "<project>/testOnly *Name*"`         |
| An Enso test project  | `sbt "runEngineDistribution --run test/Base_Tests"`      |
| Rust tests            | `cargo test --workspace`                                 |
| The parser in WASM    | `wasm-pack test --headless --firefox lib/rust/parser`    |

Each directory under
[`test/`](https://github.com/jdunkerley/enso/tree/develop/test) is an Enso
project. CI runs them through `stdlib-test`. Running one with the built runner
by hand has two traps, and both give a confident, meaningless result:

1. **The working directory must be the project's parent.** With assertions on,
   as the test jobs run, any other directory fails with
   `AssertionError: Initializing with unexpected working directory`. So
   `cd test` first.
2. **A filter that matches nothing still exits 0** and prints `0 tests failed.`
   Check that tests ran, for example by comparing the log length with an
   unfiltered run.

```bash
cd test && JAVA_TOOL_OPTIONS="-enableassertions" \
  ../built-distribution/enso-engine-*/enso-*/bin/enso \
  --no-ir-caches --run "$PWD/DuckDB_Tests"
```

Suites that need a database or a cloud account read their connection details
from environment variables (`ENSO_POSTGRES_*`, `ENSO_SQLSERVER_*`,
`ENSO_SNOWFLAKE_*`, `ENSO_REDSHIFT_*` and others), and skip those tests without
them. Each suite's `README.md` lists its variables; each database backend's
project has its own, for example
[`test/Postgres_Tests/README.md`](https://github.com/jdunkerley/enso/blob/develop/test/Postgres_Tests/README.md)
(PostgreSQL) and
[`test/Microsoft_Tests/README.md`](https://github.com/jdunkerley/enso/blob/develop/test/Microsoft_Tests/README.md)
(SQL Server). `Base_Tests` also needs the HTTP test helper running, as
[`test/Base_Tests/README.md`](https://github.com/jdunkerley/enso/blob/develop/test/Base_Tests/README.md)
describes.

## Verifying on Linux from Windows

Some bugs show only on Linux. A prettier plugin corrupts Vue files only there,
and the Playwright screenshots are compared only there. Check changes in WSL as
well as on Windows.

Inside WSL you need GraalVM, sbt and Node on the `PATH`. A non-interactive
`wsl -e bash -lc` may not load your `~/.bashrc`, and then quietly picks up the
Windows binaries through `/mnt/c`.

Give cargo its own target directory. WSL sees the checkout at `/mnt/c/...`. If
both hosts share `target/`, every switch re-links the whole workspace, and each
host evicts the other's artefacts:

```bash
export CARGO_TARGET_DIR=$HOME/enso-target
cargo test --workspace
```

## Bumping GraalVM or sbt

Most pins live in one place: Node in `.node-version`, pnpm in `packageManager`,
Rust in `rust-toolchain.toml`, TypeScript in the `catalog:` of
`pnpm-workspace.yaml`. GraalVM and sbt are copied in several places, and only
some copies are checked. When you bump either:

- [ ] Change `graalVersion` and `graalMavenPackagesVersion` in
      `project/Dependencies.scala`, or `sbt.version` in
      `project/build.properties`.
- [ ] Change `toolchain:` in `build-config.yaml` in the same commit. It sets
      what CI installs (`.github/actions/setup-jvm`) and what `toolchain-check`
      compares against. Workflow Lint (`tools/ci/check-workflows.mjs`) fails if
      it differs from the sbt files.
- [ ] Update `test/Base_Tests/data/native_libs.json` and
      `test/Cloud_Tests/data/native_libs.json`, whose keys name
      `truffle-api-<graalVersion>.jar`. Nothing checks them; they fail only in
      the Standard Library test jobs.
- [ ] Regenerate `distribution/**/THIRD-PARTY/NOTICE` with `sbt gatherLicenses`.
      Nothing checks it, so it goes stale silently.
- [ ] `git grep` the old version before pushing. It is the only check for the
      unchecked copies.
- [ ] Run the sbt formatting check below. No build task runs it, and a plugin
      that refuses your sbt version shows up only there.

## Formatting and lint

The commands CI runs, and how to fix what they find.
[CI-and-Workflows](CI-and-Workflows) describes the workflows themselves.

| Language                | CI check                                                     | Fix                                           | Workflow                 |
| ----------------------- | ------------------------------------------------------------ | --------------------------------------------- | ------------------------ |
| TS, Vue, JSON, MD, YAML | `corepack pnpm run ci:prettier`                              | `corepack pnpm run format`                    | `gui-pull-request`       |
| TypeScript and Vue      | `corepack pnpm run ci:lint`, `ci:typecheck`                  | `corepack pnpm --filter <pkg> run lint --fix` | `gui-checks`             |
| build-scripts           | `corepack pnpm --filter build-scripts run typecheck`, `lint` |                                               | `build-scripts`          |
| Scala, Java, sbt        | `sbt "scalafmtCheckAll; javafmtCheckAll; scalafmtSbtCheck"`  | `sbt "scalafmtAll; javafmtAll; scalafmtSbt"`  | `formatting`             |
| Rust                    | `cargo fmt -- --check`                                       | `cargo fmt`                                   | `wasm-checks`            |
| Enso                    | `sbt checkEnsoSyntax`, `sbt lintEnso`                        |                                               | `engine-checks-platform` |
| Workflows               | `node tools/ci/check-workflows.mjs`, actionlint              |                                               | `workflow-lint`          |

`ci:lint` and `ci:typecheck` need `corepack pnpm run compile` first.
`corepack pnpm run ci-check` runs `compile` and then every `ci:` script
(prettier, lint, typecheck and unit tests) in one go. No CI job runs clippy, but
keep it clean by convention.
