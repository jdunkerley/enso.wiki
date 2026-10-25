# The sbt Build

The engine, the language server, the standard library's Java helpers and their
tests are built by sbt. The build is defined in
[`build.sbt`](https://github.com/jdunkerley/enso/blob/develop/build.sbt), with
the helpers it calls in
[`project/`](https://github.com/jdunkerley/enso/tree/develop/project). This page
describes how that build is organised. For the commands, see
[Building-and-Running](Building-and-Running) and
[SBT-Cheatsheet](SBT-Cheatsheet).

The sbt version is held at the one in `project/build.properties`. Its comment
explains why: a newer sbt roughly doubles the native image. The sbt-scalafmt
plugin in `project/plugins.sbt` is held with it. Neither `compile` nor any build
task runs the formatting check, so run it yourself after touching either file:

```bash
sbt "scalafmtCheckAll; javafmtCheckAll; scalafmtSbtCheck"
```

## The project graph

`build.sbt` defines about a hundred projects. The root project, `enso`,
aggregates them, so a bare `sbt compile` or `sbt test` runs across all of them;
name a project to narrow it (`sbt runtime/compile`). The main groups:

| Projects                                                                                        | Where                     | What                                              |
| ----------------------------------------------------------------------------------------------- | ------------------------- | ------------------------------------------------- |
| `runtime`, `runtime-compiler`, `runtime-parser`, `runtime-instrument-*`, `runtime-language-epb` | `engine/`                 | The Truffle interpreter, compiler and instruments |
| `language-server`, `polyglot-api`, `engine-common`                                              | `engine/`                 | The language server and the runtime API it uses   |
| `engine-runner`, `engine-runner-common`                                                         | `engine/runner*`          | The `enso` runner                                 |
| `runtime-integration-tests`, `runtime-benchmarks`                                               | `engine/`                 | End-to-end engine tests and JMH benchmarks        |
| `syntax-rust-definition`                                                                        | `lib/rust/parser`         | The Rust parser's JNI library and generated Java  |
| `*-wrapper`                                                                                     | `lib/java/`               | Third-party libraries repackaged as JPMS modules  |
| `ydoc-server`, `ydoc-api`, `ydoc-polyfill`                                                      | `lib/java/`               | The ydoc server hosted by the language server     |
| `logging-*`, `pkg`, `editions`, `library-manager`, `distribution-manager`, …                    | `lib/scala/`, `lib/java/` | Support libraries                                 |
| `std-base`, `std-table`, `std-database`, …                                                      | `std-bits/`               | Java helpers of the standard library              |
| `std-benchmarks`                                                                                | `std-bits/benchmarks`     | JMH launcher for the standard library benchmarks  |

Each `std-*` project packages its jar into its library's
`distribution/lib/Standard/<Library>/<version>/polyglot/java` directory. The
parser project calls cargo through `project/Cargo.scala`; see
[Rust-Parser-Build](Rust-Parser-Build). The `ydoc-server` project runs
`corepack pnpm` to bundle `app/ydoc-server-polyglot` into its resources; see
[Infrastructure-Ydoc](Infrastructure-Ydoc).

Java sources are compiled with [Frgaal](https://frgaal.org/)
(`project/FrgaalJavaCompiler.scala`, applied through
`frgaalJavaCompilerSetting`), so they can use newer Java language features than
the bytecode target allows.

## The `project/` helpers

[`project/CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/project/CLAUDE.md)
lists them all. The ones you are most likely to meet:

| File                                              | What it does                                                                              |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `Dependencies.scala`                              | Every library version, and the GraalVM and Java pins                                      |
| `GraalVM.scala`                                   | The startup version check, the GraalVM packages, and `ENSO_LAUNCHER` parsing              |
| `JPMSPlugin.scala`, `JPMSUtils.scala`             | Module path, patches, exports and opens for each JPMS project                             |
| `FrgaalJavaCompiler.scala`                        | The Frgaal Java compiler                                                                  |
| `NativeImage.scala`                               | The Native Image task ([Infrastructure-Native-Image](Infrastructure-Native-Image))        |
| `DistributionPackage.scala`, `Distribution.scala` | The `built-distribution/` layout, and `runEngineDistribution`                             |
| `EngineBundle.scala`, `SmallJDK.scala`            | The engine bundle the IDE ships, with its trimmed JDK                                     |
| `GatherLicenses.scala`                            | `gatherLicenses` and the legal-review checks                                              |
| `Cargo.scala`                                     | Runs cargo for the parser                                                                 |
| `Ydoc.scala`                                      | Builds the ydoc server's JavaScript bundle                                                |
| `GenerateFlatbuffers.scala`                       | Runs `flatc` for the language server's binary protocol                                    |
| `EnsoSyntaxCheck.scala`, `EnsoLint.scala`         | `checkEnsoSyntax` and `lintEnso`                                                          |
| `IRCaches.scala`                                  | The IR cache size limit (`checkIRCacheSizes`)                                             |
| `BuildInfo.scala`                                 | Writes the version and git commit that `enso --version` prints                            |
| `BenchTasks.scala`                                | The `bench` and `benchOnly` keys ([Infrastructure-Benchmarks](Infrastructure-Benchmarks)) |
| `WithDebugCommand.scala`                          | The `withDebug` command (below)                                                           |

## The GraalVM version check

`build.sbt` attaches `startupStateTransition` to `Global / onLoad`. It calls
`GraalVM.versionCheck`, which fails the sbt session at load time unless the JVM
running sbt is the Java version and GraalVM version pinned in
`project/Dependencies.scala` (`javaVersion`, `graalVersion`). A non-GraalVM
vendor is only warned about. The message names the expected version and its
download link.

`flatc` is checked later, when a project that needs it generates sources:
`GenerateFlatbuffers` fails the build unless the `flatc` on the `PATH` matches
`flatbuffersVersion`. CI installs it through the `flatc` input of
`.github/actions/setup-jvm`, from `toolchain.flatc` in `build-config.yaml`.

## JPMS modules

The engine runs as a set of JPMS modules, so most projects enable `JPMSPlugin`.
Its docstring is the manual. In short:

- `Compile / moduleDependencies` lists external modules for the module path, and
  `Compile / internalModuleDependencies` lists other projects'
  `exportedModule`s. Check the result with `print modulePath`.
- The plugin cannot see transitive dependencies of `moduleDependencies`; list
  them too.
- A mixed Java/Scala project must exclude `module-info.java` from the normal
  compilation (`mixedJavaScalaProjectSetting`); the plugin then compiles it
  separately.
- A library that is not JPMS-friendly goes through a wrapper project in
  `lib/java/` (`modularFatJarWrapperSettings`): sbt-assembly packs it into one
  jar, and the wrapper's `module-info.java` exports its packages. See
  [`lib/java/CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/lib/java/CLAUDE.md).
- `componentModulesPaths` gathers the jars that go into the distribution's
  `component/` directory and onto the runner's module path.

Two failures that compile cleanly: a
`[JPMSUtils/...] Not all modules ... were found` line in the log means a version
lookup no longer matches resolution, and Scala code that uses a module its
`module-info` does not `requires` compiles and then fails at run time with
`IllegalAccessError`.

## Compile hooks

Some invariants of this project are not tracked by sbt, so the build checks them
to avoid cryptic errors at compilation or run time.

To run a check before compilation, add the task as a dependency of
`Compile / compile / compileInputs`. The `std-*` projects do this with
`SPIHelpers.ensureSPIConsistency`, which forces a recompile when a
`META-INF/services` file names a class whose source is gone:

```scala
Compile / compile / compileInputs := (Compile / compile / compileInputs)
  .dependsOn(SPIHelpers.ensureSPIConsistency)
  .value
```

Attach pre-compile tasks to `compileInputs`, not to `Compile / compile`. The
actual compilation runs in `compileIncremental`. `Compile / compile` depends on
it, but a dependency added to `Compile / compile` is independent of
`compileIncremental`, so sbt may run it in parallel with the compilation.
`compileInputs` runs strictly before it.

To check something _after_ compilation, replace `Compile / compile` with a task
that does its checks and returns `(Compile / compile).value`.
`annotationProcSetting` uses the same pattern to create the generated-sources
directory before javac runs.

## Instruments generation

The Truffle annotation processor generates a file that registers the instruments
a project provides. With incremental compilation, only the changed instruments
are recompiled, and the processor rewrites the file without the unchanged ones.
So each instrument is a project of its own (`runtime-instrument-common`,
`runtime-instrument-id-execution`, `runtime-instrument-repl-debugger`,
`runtime-instrument-runtime-server`), each with its own registration file.

## The `withDebug` command

`WithDebugCommand` adds a `withDebug` command to most engine projects. It runs
`run`, `benchOnly` or `testOnly` with extra JVM flags. Arguments for the task
itself follow `--`:

```bash
sbt:runtime-integration-tests> withDebug testOnly --debugger -- *MyTest*
sbt:runtime-benchmarks> withDebug benchOnly --showCompilations -- <benchmark>
```

| Flag                 | Effect                                                              |
| -------------------- | ------------------------------------------------------------------- |
| `--debugger`         | Connects to a debugger listening on `localhost:5005` (JDWP)         |
| `--dumpGraphs`       | Dumps Graal graphs for IGV                                          |
| `--showCompilations` | Prints Truffle compilation, inlining and performance-warning traces |
| `--printAssembly`    | Prints the disassembled machine code                                |

Without `--debugger`, Truffle background compilation is turned off, so the
traces appear in order.
