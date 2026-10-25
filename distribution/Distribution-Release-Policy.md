# Release Policy

This page is the policy: what a release is, how versions are numbered, and when
each kind is made. The mechanics (the `promote.yml`, `release.yml` and
`nightly.yml` workflows, and the commands to run them) are on
[CI-and-Workflows](CI-and-Workflows#releases-nightly-rc-and-stable).

> **Once a release has been published it is immutable.** The only edit allowed
> is to its description, to mark it as broken. Nothing else should ever be
> changed.

## What is released

A release is a GitHub release on this fork's
[releases page](https://github.com/jdunkerley/enso/releases), tagged with its
version. It contains:

- the IDE installer for each platform: Windows (`.exe`), Linux (`.AppImage`)
  and, when the self-hosted Mac is online, macOS (`.dmg`);
- a `.sha256` checksum for each installer;
- the feeds `electron-updater` reads (`latest.yml`, `latest-linux.yml`) and the
  blockmaps.

Every installer bundles the engine, the standard libraries and a Java runtime
(see [Distribution-Overview](Distribution-Overview)). Nothing else is
published: no standalone engine, no project manager and no libraries. The asset
names are defined in
[`tools/build-scripts/src/release/assets.ts`](https://github.com/jdunkerley/enso/blob/develop/tools/build-scripts/src/release/assets.ts).
The release notes are a download link for each installer, then the first
section of `CHANGELOG.md`.

## Versioning

Versions are [semantic versions](https://semver.org) of the form
`<year>.<minor>.<patch>[-<prerelease>]`, computed from the repository's tags by
[`tools/build-scripts/src/version/version.ts`](https://github.com/jdunkerley/enso/blob/develop/tools/build-scripts/src/version/version.ts):

- The major version is the year of the release. The first stable release of a
  year is `<year>.1.1`.
- Each further stable release that year increases the minor version, and
  resets the patch to 1.
- A patch release increases the patch version of the latest stable release. It
  is for backwards-compatible fixes.
- The prerelease part marks an rc (`-rc.N`) or a nightly
  (`-nightly.<year>.<month>.<day>`, with an index for a second build that day).
  Both are cut against the _next_ stable version.

So the release after `2026.1.1` is `2026.2.1`, its candidates are
`2026.2.1-rc.1`, `2026.2.1-rc.2` and so on, and the nightlies in between are
`2026.2.1-nightly.2026.10.25`. A build without a release version is
`<next stable>-dev`.

Each release's default edition has the same name as its version; the release
command refuses to run if `ENSO_EDITION` differs from `ENSO_VERSION`.

## Release channels

| Channel | Made                                  | GitHub              | Offered as an update                       |
| ------- | ------------------------------------- | ------------------- | ------------------------------------------ |
| Nightly | Every day at 02:00 UTC, from `develop` | Prerelease          | Only with "Include prerelease versions"    |
| rc      | By hand, before a stable release       | Prerelease          | Only with "Include prerelease versions"    |
| Stable  | By hand                                | Release ("Latest")  | To everyone                                |
| Patch   | By hand, for a fix to the last stable  | Release ("Latest")  | To everyone                                |

See [Getting-Enso](Getting-Enso#updates) for how the IDE picks up updates.

## When to cut an rc

- **Before every stable release.** Run the rc with `publish: false`, so it
  stops at a draft, and test its installers before publishing it. Once a
  prerelease is public, installs that accept prereleases are offered it.
- **With every change to `promote.yml`, `release.yml` or `nightly.yml`.** Each
  file's header asks for an rc release test, since nothing else exercises them
  before the next real release.

A stable release is a separate `stable` run; it rebuilds rather than re-tagging
the rc.

## Making a stable or patch release

1. Make sure `CHANGELOG.md` is up to date. Its first section becomes the
   release notes, so its header should name the release, as in
   `# Enso 2026.1`.
2. Cut and test an rc, then run the release as described on
   [CI-and-Workflows](CI-and-Workflows#releases-nightly-rc-and-stable).
3. A stable or patch release also opens a PR that sets `latest-release` in
   `build-config.yaml` to the new version, so that local builds name themselves
   after it. Merge it.
4. Add a new `# Next Release` section at the top of `CHANGELOG.md` for the work
   that follows.

## Marking a release as broken

Releases are never deleted, as users may depend on a specific version. To mark
one as broken, edit its GitHub description to say so visibly. Nothing else
reads the mark: no workflow or file records it.

## Version support

There are no release branches or backports. A fix is released in the next
nightly, rc or stable release, or, if it cannot wait, in a patch release.
`SECURITY.md` lists only the head of the main branch as supported.
