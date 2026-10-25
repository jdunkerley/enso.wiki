# Native Image

[`NativeImage`](https://github.com/jdunkerley/enso/blob/develop/project/NativeImage.scala)
defines a task that is used for compiling a project into a native binary using
Graal's Native Image. It compiles the project and runs the Native Image tool
which builds the image. Native Image is used for building the engine runner
(`enso`) that the IDE ships, and the ydoc server's image. Whether
`buildEngineDistribution` builds the native runner is chosen by the
`ENSO_LAUNCHER` option: development builds use launcher scripts by default,
while IDE packaging and releases build the native image (see
[Engine Configuration](#engine-configuration)).

## Requirements

### GraalVM JDK

The `native-image` executable is part of the GraalVM JDK release. The version
used is pinned in `project/Dependencies.scala`. Native Image also needs a C
compiler: `gcc`, Xcode, or MSVC on Windows (see
[Building-and-Running](Building-and-Running#prerequisites)).

### Additional Linux Dependencies

To be able to [link statically](#static-builds) on Linux, we need to link
against a `libc` implementation. The default `glibc` contains
[a bug](https://sourceware.org/bugzilla/show_bug.cgi?id=10652) that would cause
crashes when a statically linked image downloads files from the internet.
Instead, [`musl`](https://musl.libc.org/) implementation is suggested by Graal
as an alternative. The sbt task automatically downloads a bundle containing all
requirements for a static build with `musl`. It only requires a `tar` command to
be available to extract the bundle.

To use `musl`, the task adds `--static --libc=musl` to the build and puts the
bundle's `x86_64-linux-musl-gcc` on the `PATH` of the native-image process. This
may need an update when moving to a newer version of Graal. More information may
be found in
[the Native Image documentation](https://github.com/oracle/graal/blob/master/substratevm/STATIC-IMAGES.md).

To make the bundle work correctly with GraalVM, a shell script called
`x86_64-linux-musl-gcc` which loads the bundle's configuration is created by the
task and the paths starting with `/build/bundle` in `musl-gcc.specs` are
replaced with absolute paths to the bundle location. The bundle is kept in the
project's `build-cache/` directory.

## Static Builds

The task is parametrized with `staticOnLinux` parameter which if set to `true`,
will statically link the built binary, to ensure portability between Linux
distributions. No image sets it today: the runner, the ydoc server and the test
images all pass `staticOnLinux = false`, so the musl bundle is never downloaded.
For Windows and macOS, the binaries should generally be portable.

## No Cross-Compilation

As Native Image does not support cross-compilation, the native binaries can only
be built for the platform and architecture that the build is running on.

## Configuration

As the Native Image builds a native binary, certain capabilities, like
[reflection](https://github.com/oracle/graal/blob/master/substratevm/REFLECTION.md),
may be limited. The build system tries to automatically detect some reflective
accesses, but it cannot detect everything. It is possible for the built binary
to fail with `java.lang.ClassNotFoundException` or the following error:

```
java.lang.InstantiationException: Type `XYZ` can not be instantiated reflectively as it does not have a no-parameter constructor or the no-parameter constructor has not been added explicitly to the native image.`
```

To avoid such issues, additional configuration has to be added to the Native
Image build so that it can include the missing constructors.

This can be done manually by creating a file `reflect-config.json`. The build
task looks for the configuration files in every subdirectory of
`META-INF/native-image` on the project classpath. The runner's are in
[`engine/runner/src/main/resources/META-INF/native-image/org/enso/runner`](https://github.com/jdunkerley/enso/tree/develop/engine/runner/src/main/resources/META-INF/native-image/org/enso/runner).

Creating the configuration manually may be tedious and error-prone, so GraalVM
includes
[a tool for assisted configuration](https://github.com/oracle/graal/blob/master/substratevm/CONFIGURE.md).
The link describes in detail how the tool can be used. The gist is, the JVM
version of the application can be run with a special agentlib in order to trace
reflective accesses and save the generated configuration to the provided
directory. To run the tool it is easiest to assemble the application into a JAR
and run it with the following command:

```bash
java \
  -agentlib:native-image-agent=config-merge-dir=/path/to/native-image-config \
  -jar /path/to/application.jar \
  <application arguments>
```

For example, to update the settings for the engine runner, run it via `bin/enso`
from a distribution built with the default `shell` launcher (adjust the path for
your platform):

```bash
env JAVA_TOOL_OPTIONS="-agentlib:native-image-agent=config-merge-dir=./engine/runner/src/main/resources/META-INF/native-image/org/enso/runner" ./built-distribution/enso-engine-*/enso-*/bin/enso --run tmp.enso
```

The command may need to be re-run with different arguments to ensure that all
execution paths that use reflection are covered. The configuration files between
consecutive runs will be merged (a warning may be issued for the first run if
the configuration files did not exist, this is not a problem).

It is possible that different classes are reflectively accessed on different
platforms. In that case it may be necessary to run the agent on multiple
platforms and merge the configs. If the conflicts were conflicting (i.e. some
reflectively accessed classes existed only on one platform), it may be necessary
to maintain separate configs for each platform. For some types of accesses it
may be possible to force the platform-specific code paths to run on another
platform and gather these accesses semi-automatically.

Moreover, some reflective accesses may not be detected by the tool
automatically, so they may need to be added manually. One of them is an access
to the class `[B` (an array of bytes) when using Akka, which has to be added to
`reflect-config.json` by hand.

### Engine Configuration

The Native Image generation for the engine `enso` runner is on by default for
release builds (`ENSO_RELEASE_MODE=true`), and the IDE packaging and release
workflows ask for it explicitly. In development mode, Native Image build has to
be enabled explicitly. It is triggered by the `ENSO_LAUNCHER` environment
variable, parsed in
[`project/GraalVM.scala`](https://github.com/jdunkerley/enso/blob/develop/project/GraalVM.scala).
Its value can be one of the following:

- `shell`: The default value for `0.0.0-dev` version - `buildEngineDistribution`
  command does not build the native image and uses shell or `.bat` launchers to
  speed the development up.
- `native`: `buildEngineDistribution` command builds native image in _release
  mode_ - e.g. turns on maximal optimizations increasing the build time. This is
  the default for _non-development versions_
- There are additional variants of `native` useful for _development_. They are
  specified as comma separated attributes following `native`:
  - using `native,fast` turns on _native image_ build, but disables
    optimizations and support for libraries other than `Standard.Base` - e.g.
    produces build similar to _release mode_, but more quickly
  - using `native,test` _enables assertions_ - e.g. it instructs
    `buildEngineDistribution` command to build native image with assertions
    enabled (`-ea`). Useful for running Enso tests in the _native mode_. Also
    includes additional testing libraries in the target native image.
  - using `native,debug` generates _debugging information_ for VSCode _native
    image debugger_ (see [Debugger-Native-Debugging](Debugger-Native-Debugging))
  - using `native,-ls` disables support for _language server_ in the generated
    binary
  - it is possible to combine all features - e.g. use `debug,fast,test,native`

To test the _native image_ runner, choose one of the `native` configurations and
invoke:

```bash
$ ENSO_LAUNCHER=native sbt buildEngineDistribution
```

then execute any program with that binary - for example `test/Base_Tests`

```bash
$ ./built-distribution/enso-engine-*/enso-*/bin/enso --run test/Base_Tests
```

The task that generates the Native Image, along with all the necessary
configuration, makes sure that `Standard.Base` library calls into Java via
[polyglot java import](Polyglot-Java) are compiled into the binary and ready to
be used.

### Engine with Espresso

Since [upstream #6966](https://github.com/enso-org/enso/pull/6966) there is an
experimental support for including the Espresso Java interpreter (Java on
Truffle) to allow use of some library functions (like `IO.println`) in the
_Native Image_ built runtime.

Build the Enso code with the `ENSO_JAVA=espresso` environment variable set:

```bash
enso$ ENSO_JAVA=espresso sbt buildEngineDistribution
```

In this mode the build puts the Espresso packages (`espresso-language`,
`espresso-libs-resources`, `espresso-runtime-resources-*`, at the GraalVM
packages version from `project/Dependencies.scala`) into the engine's
`component` directory, in place of the JavaScript and Python ones. Then you can
verify the support works:

```bash
$ cat >hello.enso
import Standard.Base.IO

main = IO.println <| "Hello World!"

$ ENSO_JAVA=espresso ./built-distribution/enso-engine-*/enso-*/bin/enso --run hello.enso
```

Unless you see a warning containing _"No language for id java found."_ your code
has just successfully been executed by Espresso! To debug just add the
`JAVA_TOOL_OPTIONS` environment variable set to your IDE's favorite value:

```bash
$ JAVA_TOOL_OPTIONS=-agentlib:jdwp=transport=dt_socket,address=5005 ENSO_JAVA=espresso enso --run hello.enso
```

Espresso can also be combined with the
[native image support](#engine-configuration). Make sure `ENSO_JAVA=espresso` is
specified when building the `runner` executable:

```bash
enso$ rm ./built-distribution/enso-engine-*/enso-*/bin/enso
enso$ ENSO_JAVA=espresso sbt
sbt> engine-runner/buildNativeImage
```

The Native Image task prints a warning when `--language:java` is among its
options; nothing in the build adds that option for you. Then you can use

```bash
$ ENSO_JAVA=espresso ./built-distribution/enso-engine-*/enso-*/bin/enso --run hello.enso
```

to execute native image build of Enso together with Espresso.

## Tips and tricks

### Size

Try to keep the size of the generated binary within reasonable limits.
`engine-runner/checkNativeImageSize`, which `buildEngineDistribution` runs after
a native build, fails the build when the image is outside the size range in
`GraalVM.NativeImageSize` (`project/GraalVM.scala`): one range per platform for
release images, and a wider one for the development variants. Native Image can
generate a
[Build report](https://www.graalvm.org/jdk24/reference-manual/native-image/overview/build-report/)
that allows to inspect classes, fields, methods, and other contents of the
generated binary.

### Helpful cmdline build options

This subsection talks about some command line options that may be useful when
building the native image via the `native-image` tool.

- Native Image recognizes the `NATIVE_IMAGE_OPTIONS` env var and prepends it to
  its command line options. Use it, e.g., like
  `env NATIVE_IMAGE_OPTIONS=--verbose sbt engine-runner/buildNativeImage`.
- `--diagnostics` - generates a report with information about the generated
  image - classes initialized at runtime and buildtime, cmdline options, etc.

### Runtime VM options

When NI is built, there will be a special cmdline option handling procedure
executed before the `main` method, which ensures that, e.g., `-XX:...` options
are correctly passed to the Substrate VM. To see available options, run:

```
$ ./built-distribution/enso-engine-*/enso-*/bin/enso -XX:PrintFlags=[User|Debug|Expert]
```

Note that this is a **different behavior** than when running on a regular
HotSpot VM, where `-XX:...` options need to be passed via `JAVA_TOOL_OPTIONS`
env var. In other words, in the aforementioned example, if `enso` is not a
binary produced by native image, that command will fail with
`Unrecognized option: -XX:PrintFlags=User`.

Also note that the output of the aforementioned command will be different based
on how the native image was built. For example, if it was built with
`--enable-monitoring=heapdump` (as every non-release build is, except on
Windows), the `Debug` section will contain help for the
`HeapDumpOnOutOfMemoryError` flag.

In context of [Dual JVM mode](Infrastructure-Dual-JVM):

- `JAVA_TOOL_OPTIONS` env var is only handled by HotSpot VM.
  - Substrate VM ignores this env var.
