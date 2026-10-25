# CI and Workflows

All CI is GitHub Actions, in
[`.github/workflows/`](https://github.com/jdunkerley/enso/tree/develop/.github/workflows).
Every workflow is hand-written YAML; edit it directly. The cross-workflow rules
(for example, that every PR trigger ignores `docs/superpowers/**`) are checked
by
[`tools/ci/check-workflows.mjs`](https://github.com/jdunkerley/enso/blob/develop/tools/ci/check-workflows.mjs),
and
[`.github/CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/.github/CLAUDE.md)
has the conventions for changing a workflow.

## What runs on a pull request

Each area has an entry workflow (`*-pull-request.yml`). It runs a
`*-changed-files.yml` gate, calls the checks workflow only if relevant files
changed, and ends in an aggregator job.

| Workflow (file)                                 | Checks                                                                                                                             | Aggregator              |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| ✨ Engine (`engine-pull-request.yml`)           | `engine-checks.yml` on Linux and Windows: engine distribution build, JVM tests, Standard Library suites; on Linux also Enso lint and the API check | Engine Required Checks  |
| ✨ GUI (`gui-pull-request.yml`)                 | Prettier (always), then `gui-checks.yml`: WASM parser build, compile, typecheck, lint, unit tests, then Playwright in 4 shards     | GUI Required Checks     |
| ✨ IDE (`ide-pull-request.yml`)                 | `ide-packaging.yml`: engine bundle, GUI build, installers for Linux and Windows, package tests, Windows installer smoke test       | IDE Required Checks     |
| ✨ WASM (`wasm-pull-request.yml`)               | `wasm-checks.yml`: `cargo test --workspace`, `cargo fmt -- --check`, `wasm-pack test` of the parser in headless Firefox            | WASM Required Checks    |
| Changelog (`changelog.yml`)                     | an entry in `CHANGELOG.md` or the label (see below)                                                                                | —                       |
| Code Formatting Check (`formatting.yml`)        | `sbt "scalafmtCheckAll; javafmtCheckAll; scalafmtSbtCheck"`                                                                        | —                       |
| 🏷 Standard Library Labels (`std-libs-labels.yml`) | labels a PR that changes a library's `docs/api` signatures (see Labels)                                                          | —                       |
| Workflow Lint (`workflow-lint.yml`)             | actionlint (with shellcheck), then `check-workflows.mjs` and its tests; only when `.github/**`, `tools/ci/**` or the pins change   | —                       |
| Build Scripts (`build-scripts.yml`)             | typecheck, lint and unit tests of `tools/build-scripts`; only when it or what it reads changes                                     | —                       |
| enso4igv (`enso4igv.yml`)                       | builds the IGV/NetBeans plugin and VS Code extension; only when engine, `lib/java`, `lib/scala` or `tools/enso4igv` change         | —                       |
| 🍎 macOS (`macos-pull-request.yml`)             | nothing unless a `CI: macOS …` label is on the PR                                                                                  | —                       |

The Engine, GUI, IDE and WASM workflows also run on every push to `develop`,
where the gates are bypassed and everything runs. The only durations the
repository states: the Changelog check is a script of a few seconds, and
`JVM Tests (windows)` takes about an hour.

### Path gating

The gates use `step-security/changed-files`:

| Gate                       | Starts the checks on                                                                                                       |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `gui-changed-files.yml`    | `app/**`, `lib/rust/**`, the Cargo, pnpm, Node, TS, ESLint and Prettier root files, `.github/workflows/gui*`; not `**/*.md` |
| `ide-changed-files.yml`    | `app/electron-client/**`, `tools/build-scripts/**`, the toolchain and manifest files, `build.sbt`, all of `.github/**`; not `**/*.md` |
| `engine-changed-files.yml` | `distribution/**`, `engine/**`, `lib/**`, `project/**`, `std-bits/**`, `test/**`, `build.sbt`, `build-config.yaml`, `tools/build-scripts/**`, the Cargo files, the engine workflows and `.github/actions/**`; not `CLAUDE.md` outside `distribution/` |
| `wasm-changed-files.yml`   | `.cargo/**`, `app/rust-ffi/**`, `lib/rust/**`, Cargo files, `rust-toolchain.toml`, `rustfmt.toml`, `.github/workflows/wasm*` |

What that means in practice:

- **Markdown-only changes skip the GUI checks and IDE packaging**, except
  under the engine gate's paths. `distribution/` ships in the IDE bundle, so
  any change there, docs included, runs the engine checks and packages the
  IDE. The same holds for other Markdown under `engine/`, `lib/`, `test/` and
  so on; only `CLAUDE.md` files there are ignored. Prettier runs on every PR,
  because it formats Markdown.
- **Changes only to GUI tests or their config run the GUI checks but skip
  packaging.** IDE packaging uses a second list,
  `any_changed_excluding_tests`, that drops `__tests__`, `*.test.ts`,
  `integration-test/**` and the test configs. The two lists in
  `gui-changed-files.yml` must be kept in sync.
- IDE packaging runs if the GUI (excluding tests), IDE or engine gate fired.
- A new workflow or composite action that the engine checks use must be added
  to the list in `engine-changed-files.yml`, or changing it will not run them.

### Specs and plans start nothing

A PR that only changes `docs/superpowers/**` starts no PR workflow, not even
Changelog. Every `pull_request` trigger has `paths-ignore: docs/superpowers/**`
(or a `paths` whitelist that leaves it out). `check-workflows.mjs`, run by
Workflow Lint, fails any workflow that forgets it.

### Required-check aggregators

"Engine Required Checks", "GUI Required Checks", "IDE Required Checks" and
"WASM Required Checks" are `if: always()` jobs that need every other job in
their workflow. Each one:

- fails if a changed-files gate did not succeed (GUI and IDE), or Prettier
  failed (GUI);
- fails if the checks job failed;
- fails if the checks job was skipped or cancelled **but was expected to run**
  (the gate fired, or `CI: Build IDE` is set). A skip because nothing relevant
  changed is a pass.

Judge a PR by its aggregators and keep their names verbatim. The fork's
ruleset requires no status check, so a red aggregator does not block merging.

GUI and IDE re-run on every label event so that `CI: Build IDE` takes effect.
A run started by any other label is inert. It gets its own concurrency group,
skips all jobs, and its aggregator is renamed "… (unrelated label change,
ignored)" so a skipped job cannot hide the real result. See Note [Ignoring
Unrelated Label Events] in `ide-pull-request.yml`.

## Labels

| Label                                                         | Effect                                                                                                                                                          |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CI: No changelog needed`                                     | Passes the Changelog check without an entry.                                                                                                                    |
| `CI: Build IDE`                                               | Forces the GUI checks and IDE packaging, whatever changed.                                                                                                      |
| `CI: Clean build required`                                    | Runs `git-clean` before and after each job (`ENSO_CI_CLEAN_BUILD`), and skips the GUI lint cache. Pushes to `develop` always clean.                              |
| `CI: macOS Engine`, `CI: macOS Libraries`, `CI: macOS GUI`    | Run the engine JVM tests, Standard Library tests, or GUI checks on the self-hosted Mac. The Mac is waited for one minute; if it is offline the run fails. Fork PRs get no secrets and fail here too. |
| `-libs-API-change-<Library>`                                  | Added (not read) by `std-libs-labels.yml` when `distribution/lib/Standard/<Library>/**/docs/api/**` changes.                                                    |

`.github/settings.yml` lists more labels (`CI: Ready to merge` and others). It
is inherited from upstream, not live here, and no workflow reads them.

## The changelog rule

Every PR takes exactly one of the two (root
[`CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/CLAUDE.md)):

- **An entry** for a new feature, or a change users can see or feel (a redrawn
  icon, a new font, a changed default). It goes in `# Next Release` under
  `#### Enso IDE`, `#### Enso Language & Runtime` or
  `#### Enso Standard Library`, as `- [Description][NNN]` with a matching link
  definition, where `NNN` is the PR number.
- **The `CI: No changelog needed` label** for a bug fix, documentation or a
  design doc, and anything invisible to users (refactors, tests, CI, tooling,
  dependency bumps that change no behaviour).

Add the label when you open the PR: a label event re-runs only Changelog. Every
entry lands on the same lines of `CHANGELOG.md`, so each one makes the next PR
conflict and re-run its CI. Keep entries for release-notes readers. When in
doubt, ask.

The check uses `pulls.listFiles`, so it sees only this PR's own files. A PR
stacked on another does not pass on its parent's entry.

**Quirk:** a Changelog run that started before the label was added stays
failed, and re-running that run does not help (it reads the labels from its
original event). Remove and re-add the label to start a fresh run.

## Releases: nightly, rc and stable

Releases publish IDE installers (Windows `.exe`, Linux `.AppImage`, and macOS
when the self-hosted Mac is online) with checksums and `electron-updater` feeds
to this fork's
[GitHub releases](https://github.com/jdunkerley/enso/releases). The fork ships
unsigned. Only the maintainer starts releases; the nightly also runs on a
schedule.

- **`promote.yml`** ("Generate a new version") takes a designator (`stable`,
  `patch`, `rc`, `nightly`), computes the version from the repository's tags
  with `tools/build-scripts`' `release promote`, then calls `release.yml`.
- **`release.yml`** drafts the release (notes are the first section of
  `CHANGELOG.md`), checks licences, builds the engine bundle and GUI, packages
  and uploads the installers, publishes, and for a stable release opens a PR
  moving `latest-release` in `build-config.yaml`. `concurrency: release` keeps
  to one release at a time.
- **`nightly.yml`** calls `promote.yml` with `nightly` every day at 02:00 UTC
  (and can be started by hand). It publishes at once.

Versions, from
[`tools/build-scripts/src/version/version.ts`](https://github.com/jdunkerley/enso/blob/develop/tools/build-scripts/src/version/version.ts):

| Designator | Version                                                                                                     |
| ---------- | ----------------------------------------------------------------------------------------------------------- |
| `stable`   | `<year>.<minor+1>.1` after the latest stable tag of this year, or `<year>.1.1` in a new year                |
| `patch`    | latest stable with patch + 1                                                                                |
| `rc`       | `<next stable>-rc.N`, N one higher than the last rc of that core                                            |
| `nightly`  | `<next stable>-nightly.<year>.<month>.<day>[.<index>]`, UTC date not zero-padded, index for a second run that day |

For example, `2026.1.1-nightly.2026.10.25`. Nightly, rc and dev versions are
marked as GitHub prereleases.

The rc flow: run `promote.yml` with `rc` and `publish: false`. It stops at a
filled draft, so installed apps that accept prereleases are not offered it
before it has been tested. Test the installers, then publish the draft by
running `release.yml` with the same `version` and `release-id: <draft id>`
(Note [Publishing Later] in `release.yml`). A stable release is a separate
`promote.yml` run with `stable`; it rebuilds rather than re-tagging the rc.

```bash
gh workflow run promote.yml -f designator=rc -f publish=false
gh workflow run release.yml -f version=<version> -f release-id=<draft id>
```

Change `release.yml`, `promote.yml` or `nightly.yml` only together with an rc
release test.

## Other manual workflows

All `workflow_dispatch` only:

- **Engine Nightly Checks** (`engine-checks-nightly.yml`): the engine checks
  plus Oracle GraalVM on Linux and macOS on the self-hosted Mac.
- **Extra Nightly Tests** (`extra-nightly-tests.yml`): the Snowflake and
  cloud Standard Library suites. The fork lacks those secrets, so the Snowflake
  suites fail and the cloud suite skips its real-cloud tests.
- **Benchmark Engine** (`engine-benchmark.yml`) and **Benchmark Standard
  Libraries** (`std-libs-benchmark.yml`): `sbt runtime-benchmarks/bench` and
  `sbt std-benchmarks/bench`, or `benchOnly <bench-name>`; `just-check` only
  checks they run.
- **Benchmarks upload** (`bench-upload.yml`): runs when either benchmark
  workflow completes, keyed on their `name:`, so keep those names. It pushes to
  upstream's `engine-benchmark-results` repository and needs the
  `ENSO_BENCHMARK_RESULTS_TOKEN` secret.

## Debugging a red PR

1. Open the aggregator for the area. It prints each job's result and whether
   the checks were expected to run.
2. Before blaming the PR, check whether `develop` fails the same way:

   ```bash
   gh run list --branch develop --workflow engine-pull-request.yml
   gh run view <run-id> --log-failed
   ```

3. Known flake: `LibraryUploadTest` on Windows fails intermittently with
   `HTTPException: Server responded with: [java.net.ConnectException]`. It is a
   harness race. The tell is a log with both
   `Serving the repository … on port` and the `ConnectException`. Re-run the
   job before investigating.
4. GUI integration tests are timing-sensitive. One run proves nothing either
   way. Run the spec several times on both branches and compare.
5. To test a workflow change, push a branch: a PR from a branch of this
   repository runs its own workflow files. For a manual-only workflow use
   `gh workflow run <file> --ref <branch>`.
