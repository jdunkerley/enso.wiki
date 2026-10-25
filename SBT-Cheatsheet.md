# sbt cheatsheet

This document contains the sbt tasks this build defines, and various references
and notes about sbt build definitions. One of the motivations for this document
is that the
[official sbt documentation](https://www.scala-sbt.org/1.x/docs/index.html) is
not very informative. For how the build is organised, see
[Infrastructure-SBT](Infrastructure-SBT); for setting up and the everyday build,
run and test commands, see [Building-and-Running](Building-and-Running).

## The build's own tasks

Run them as `sbt <task>`, or inside the sbt shell. A task scoped to a project is
written `<project>/<task>`.

| Task                                           | What it does                                                                                      |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `buildEngineDistribution`                      | Builds the engine and standard library into `built-distribution/`, with the indexes               |
| `buildEngineDistributionNoIndex`               | The same without the standard library indexes; faster                                             |
| `runEngineDistribution <args>`                 | Builds without indexes, then runs the `enso` runner with `<args>`                                 |
| `buildEngineBundle`                            | The engine bundle the IDE ships: the engine, a small JDK and `.enso.bundle`                       |
| `ciBuildEngineDistribution`                    | CI's build: the distribution, then the IR cache size and licence package checks                   |
| `engine-runner/buildNativeImage`               | Builds the native `enso` runner into the distribution's `bin/`                                    |
| `syntax-rust-definition/compile`               | Rebuilds the Rust parser library and its generated Java                                           |
| `test`, `<project>/test`                       | Runs the JVM tests of every project, or of one                                                    |
| `<project>/testOnly *Name*`                    | Runs the matching test classes of one project                                                     |
| `Test/compile`                                 | Compiles the test sources without running them                                                    |
| `withDebug <run\|benchOnly\|testOnly> …`       | Runs a task with extra JVM flags ([Infrastructure-SBT](Infrastructure-SBT#the-withdebug-command)) |
| `runtime-benchmarks/bench`, `benchOnly <name>` | Engine JMH benchmarks ([Infrastructure-Benchmarks](Infrastructure-Benchmarks))                    |
| `std-benchmarks/bench`, `benchOnly <name>`     | Standard library JMH benchmarks                                                                   |
| `checkEnsoSyntax`                              | Parses every `.enso` file under `distribution/lib` and `test`; fails on any message               |
| `lintEnso [project]`                           | Runs the Enso linter on the standard libraries and test projects, or on one                       |
| `checkIRCacheSizes`                            | Checks the standard library IR caches against their size limit                                    |
| `gatherLicenses`, `verifyLicensePackages`      | Builds and checks the legal-review report and `THIRD-PARTY` packages                              |
| `openLegalReviewReport`                        | Builds the report and opens it for review in the browser                                          |
| `clean`                                        | Cleans every project, and also deletes `built-distribution/`                                      |

`runEngineDistribution` turns on assertions (`-ea` in `JAVA_TOOL_OPTIONS`) and
runs from the project's parent directory. Two extra arguments are handled by sbt
rather than the runner: `--debug` runs the runner in JVM mode and connects it to
a debugger listening on port 5005, and `--env NAME=value` sets an environment
variable.

```bash
sbt "runEngineDistribution --run test/Base_Tests"
sbt "runtime-integration-tests/testOnly *MyTest*"
sbt "scalafmtCheckAll; javafmtCheckAll; scalafmtSbtCheck"
```

## Resources

- [Official sbt documentation](https://www.scala-sbt.org/1.x/docs/index.html)
- [sbt.Keys](https://github.com/sbt/sbt/blob/1.10.x/main/src/main/scala/sbt/Keys.scala)
  defines all the tasks and settings keys, including their documentation. The
  build's sbt version is held in `project/build.properties`.

## Logging

- Get reference to the logger via `streams.value.log`.
- Log an error via `streams.value.log.error("My error")`
  - Note that this will not cause the task to fail, this will only log an
    `[error]` message. If you want to fail a task, refer to
    [Fail a task](#fail-a-task).

## Fail a task

- Simply throw a `java.lang.RuntimeException`.
  - This will always work - it will crash the whole sbt process with the
    RuntimeException. But it is not the official recommended way.

## Inspect tasks and settings

- `inspect tree project/assembly`
  - This prints all the tasks and settings that will be executed when
    `project / assembly` is run.
  - It may be helpful to increase the width of the ASCII tree with
    `set asciiGraphWidth := 150`.
- See `help inspect`.

## See all the transitive dependencies

- `print dependencyTree`
  - This shows all the transitive dependencies for the default `Compile` scope.
- `print Test/dependencyTree`
  - This shows all the transitive dependencies for the `Test` scope.
- For a JPMS project, `print modulePath` shows what goes on the module path.

## Debugging sbt tasks

- There is a `--jvm-debug <port>` command line option to sbt which allows to
  attach a debugger to the sbt process.
  - This option is not very handy, as you will still not be able to add a
    breakpoint to various task definitions inside `build.sbt`, only to some
    classes in the `project` directory. Moreover, once you run `reload`, the
    debugging will not work for sure.
    - This is because sbt internally compiles everything from `build.sbt` into
      various anonymous classes and the debugger does not see their sources.
- It is better to either use `println` directly, or to use
  `streams.value.log.info` to log messages.

## Exclude internal sbt project from a fat jar

- Fat jar for `fat-project` is assembled via the `fat-project / assembly` task.
- There is `fat-project / assembly / assemblyExcludedJars` setting which is of
  type `Def.ClassPath`.
- To exclude internal `project` one must:
  - Set `project / Compile / exportJars := true`. This ensures that
    `project / Compile / exportedProducts` is a path to the jar.
  - In `fat-project / assembly / assemblyExcludedJars` get the path to the
    `project` jar via `project / Compile / exportedProducts`.
  - Declare dependency on `project / Compile / packageBin` from
    `fat-project / assembly`.
- Note that this is complicated because `assemblyExcludedJars` setting only
  works if it points to an already existing jar file.
