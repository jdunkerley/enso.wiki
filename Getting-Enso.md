# Getting Enso

Built Enso comes as an IDE installer from this fork's
[releases page](https://github.com/jdunkerley/enso/releases). Each installer
contains the engine, the standard libraries and a Java runtime, so nothing else
needs installing. There is no separate engine download.

To build Enso from source instead, see
[Building-and-Running](Building-and-Running). User documentation for the
language and the libraries is at [help.enso.org](https://help.enso.org).

## Installers

Each release lists its installers under "Assets", with a `.sha256` checksum
for each:

| Platform              | File                                    | Notes                                                                                  |
| --------------------- | --------------------------------------- | -------------------------------------------------------------------------------------- |
| Windows               | `enso-win-x64-<version>.exe`            | Per-user install to `%LOCALAPPDATA%\Programs\enso`; no admin rights; `/S` installs silently |
| Linux                 | `enso-linux-x86_64-<version>.AppImage`  | Mark it executable and run it                                                          |
| macOS (Apple silicon) | `enso-mac-arm64-<version>.dmg`          | Only when the self-hosted Mac was online for the release                               |

The fork ships unsigned installers, so the operating system may warn when you
first run one.

## Stable, rc and nightly

| Kind    | Example version               | What it is                                                     |
| ------- | ----------------------------- | -------------------------------------------------------------- |
| Stable  | `2026.1.1`                    | A release. GitHub's "Latest" release is the newest stable one. |
| rc      | `2026.1.1-rc.1`               | A release candidate for the next stable release.               |
| Nightly | `2026.1.1-nightly.2026.10.25` | Built from `develop` every day. For testing only.              |

rc and nightly releases are marked as prereleases on GitHub.
[Distribution-Release-Policy](Distribution-Release-Policy) explains the
version scheme, and [Distribution-Nightly](Distribution-Nightly) the nightly
builds.

## Updates

The IDE updates itself through `electron-updater`, using this fork's GitHub
releases as its feed
([`src/updater.ts`](https://github.com/jdunkerley/enso/blob/develop/app/electron-client/src/updater.ts)).
It checks at start-up and then once a day. When a newer version exists it asks
first, downloads only if you agree, and installs it when you restart or quit.

**Settings → Local → Updates → "Include prerelease versions"** decides what is
offered. It is off by default, so only stable releases are offered. Turned on,
rc and nightly releases are offered too. When there is no newer prerelease, an
rc or nightly install is still offered a newer stable release.

Some installs cannot replace themselves: macOS builds, because they are
unsigned, and Linux builds not run as an AppImage. They check GitHub for the
latest stable release and offer a link to download it instead. Development
builds (a version containing `dev`) do not update at all. The update mode is
chosen at build time by `updateMode` in
[`tools/build-scripts/src/ide-build/ideBuild.ts`](https://github.com/jdunkerley/enso/blob/develop/tools/build-scripts/src/ide-build/ideBuild.ts).

## Where things go

The installed app's contents, and where projects, settings and logs are kept,
are described on [Distribution-Overview](Distribution-Overview).
