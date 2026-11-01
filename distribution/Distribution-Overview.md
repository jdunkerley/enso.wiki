# The Enso Distribution

Enso ships as one thing: the IDE installer. It contains the Electron app and,
as a resource, the **engine bundle**: an engine, its standard libraries, and a
small Java runtime to run it with. There is no launcher, no portable
distribution and no separate engine download. Users get the installer as
described on [Getting-Enso](Getting-Enso); how the IDE's processes fit together
is on [IDE-Architecture](IDE-Architecture).

## Inside an installed IDE

electron-builder copies the engine bundle into the app's resources as `enso/`
(`extraResources` in
[`electron-builder-config.ts`](https://github.com/jdunkerley/enso/blob/develop/app/electron-client/electron-builder-config.ts)):

| Platform | Where the bundle ends up                                                   |
| -------- | -------------------------------------------------------------------------- |
| Windows  | `%LOCALAPPDATA%\Programs\enso\resources\enso`                              |
| macOS    | `Enso.app/Contents/Resources/enso`                                         |
| Linux    | `resources/enso` inside the AppImage, mounted read-only while the app runs |

The bundle's layout, built by `sbt buildEngineBundle`
([`project/EngineBundle.scala`](https://github.com/jdunkerley/enso/blob/develop/project/EngineBundle.scala)):

```
enso/
├── .enso.bundle          # Empty marker: "this directory is a bundle".
├── dist/
│   └── <version>/        # The engine distribution, described below.
└── runtime/
    └── graalvm-ce-java<graalVersion>-<graalMavenPackagesVersion>/
                          # A small JDK built by jlink (project/SmallJDK.scala).
```

The two GraalVM versions in the runtime's name are `graalVersion` and
`graalMavenPackagesVersion` in `project/Dependencies.scala`.

The IDE's project-manager-shim starts the engine's `bin/enso`. It takes
`ENSO_ENGINE_PATH` if that is set, and otherwise searches for
`resources/enso/dist/*/bin` next to the executable (`findEnsoExecutable` in
[`ensoRunner.ts`](https://github.com/jdunkerley/enso/blob/develop/app/project-manager-shim/src/projectService/ensoRunner.ts)).
The engine in turn finds the bundle by walking up from its own executable to the
first directory holding `.enso.bundle`, and adds that bundle's `dist/` and
`runtime/` to its search paths (`detectBundle` in
[`DistributionManager.scala`](https://github.com/jdunkerley/enso/blob/develop/lib/scala/distribution-manager/src/main/scala/org/enso/distribution/DistributionManager.scala)).
Bundle directories may be read-only, as they are in an AppImage, so nothing may
be written to them at run time.

## The engine distribution

One engine version, as `sbt buildEngineDistribution` lays it out
(`createEnginePackage` in
[`project/DistributionPackage.scala`](https://github.com/jdunkerley/enso/blob/develop/project/DistributionPackage.scala)):

```
<version>/
├── bin/
│   └── enso            # The runner: a Native Image (enso.exe on Windows)
│                       # when ENSO_LAUNCHER is `native`, as for the IDE;
│                       # otherwise the scripts from distribution/bin.
├── component/          # The engine's JAR modules, the Rust parser's JNI
│                       # library (enso_parser) and other native libraries.
├── editions/
│   └── <edition>.yaml  # The default edition (edition.template.yaml).
├── lib/
│   └── Standard/
│       └── <Library>/<version>/  # Each library, with its IR caches.
├── python-home/        # GraalPy's resources.
├── manifest.yaml       # From distribution/manifest.template.yaml.
└── THIRD-PARTY/        # Licence notices; see Distribution-Licenses.
```

In the sources the libraries live at
`distribution/lib/Standard/<Library>/0.0.0-dev/`; the build copies them under
the engine's version. They are listed on
[Distribution-Standard-Libraries](Distribution-Standard-Libraries). The IDE's
engine bundle leaves out the libraries named in `EngineBundle.librariesNotBundled`
(today `Database_Test_Suite`); they stay in the engine distribution sbt builds.

The shell `bin/enso` script prefers the bundle's JDK at
`../../runtime/graalvm-*/bin/java` and falls back to `java` on the `PATH`, so a
bundled engine starts even when no Java is installed.

## Built from source

sbt writes everything under `built-distribution/`:

| Task                      | Output                                                                       |
| ------------------------- | ---------------------------------------------------------------------------- |
| `buildEngineDistribution` | `built-distribution/enso-engine-<version>-<os>-<arch>/enso-<version>/`        |
| `buildEngineBundle`       | `built-distribution/engine-bundle-<version>-<os>-<arch>/enso/`                |

`<version>` is `ENSO_VERSION`, or `0.0.0-dev` when that is unset
(`project/Dependencies.scala`). `<os>` is `linux`, `macos` or `windows`, and
`<arch>` is `amd64` or `aarch64`. `ide-local` copies the bundle to
`dist/backend` and packages it; see
[Building-and-Running](Building-and-Running#building-an-ide-installer-locally).

## Where user data lives

| What                                                         | Where                                                                                                   |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| Projects                                                     | `enso-projects` in the user's Documents folder; on Linux, the XDG documents directory, or `~/enso` without one |
| IDE settings, `labels.json`, `recent.json`, `version_info.json` | Electron's `userData` directory: `Enso` under `%APPDATA%`, `~/Library/Application Support` or `~/.config` |
| Secrets                                                      | `~/.enso/secrets.json` (or `ENSO_SECRETS_FILE`), key in the OS keychain; see [Local-Secrets](Local-Secrets) |
| Local libraries and custom editions                          | `<ENSO_HOME>/libraries` and `<ENSO_HOME>/editions`                                                       |

The projects directory comes from `getProjectsDirectory` in
[`projectManagement.ts`](https://github.com/jdunkerley/enso/blob/develop/app/project-manager-shim/src/projectManagement.ts);
`ENSO_TEST_PROJECTS_DIR` overrides it, for tests.

`<ENSO_HOME>` is the `ENSO_HOME` environment variable, or `enso` in the user's
home directory. `ENSO_LIBRARY_PATH` and `ENSO_EDITION_PATH` replace its
`libraries` and `editions` search paths.

The engine also keeps its own directories, each overridable by an environment
variable (`LocallyInstalledDirectories` in `DistributionManager.scala`):

| Variable                 | Linux                                                       | macOS                                         | Windows                      |
| ------------------------ | ----------------------------------------------------------- | --------------------------------------------- | ---------------------------- |
| `ENSO_DATA_DIRECTORY`    | `$XDG_DATA_HOME/enso`, default `~/.local/share/enso`        | `~/Library/Application Support/org.enso`      | `%LocalAppData%\enso`        |
| `ENSO_CONFIG_DIRECTORY`  | `$XDG_CONFIG_HOME/enso`, default `~/.config/enso`           | `~/Library/Preferences/org.enso`              | `%LocalAppData%\enso\config` |
| `ENSO_RUNTIME_DIRECTORY` | `$XDG_RUNTIME_DIR/enso`, or the data directory              | the data directory                            | the data directory           |
| `ENSO_LOG_DIRECTORY`     | `$XDG_CACHE_HOME/enso`, or `log` in the data directory      | `~/Library/Logs/org.enso`                     | `%LocalAppData%\enso\log`    |

The data directory holds downloaded libraries (`lib/`), cached editions
(`editions/`), lock files (`lock/`, under the runtime directory) and profiling
output (`profiling/`). The IDE gives each project's engine its own subdirectory
of the log directory, which the Logs panel reads (`getEngineLogDirectory` in the
shim's `distributionManager.ts` mirrors the engine's rule).
