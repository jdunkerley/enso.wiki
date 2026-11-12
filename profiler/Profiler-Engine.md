# Engine Profiling

The main objective for the Enso engine (e.g. the backend of the Enso GUI) is to
deliver satisfactory user experience when using Enso via the GUI. When
operations get sluggish, we need tools to analyze what's going on.

## Use The JVM

The engine runs only on the JVM, so every technique below applies to the whole
process. (Until 2026-11 a Native Image runner and its guest JVM, the "dual JVM
mode", made the process heterogeneous and the analysis harder; both are gone,
see [Infrastructure-Native-Image](Infrastructure-Native-Image).)

## Analyze with VisualVM

GraalVM, Truffle and the JVM performance overall can be greatly analyzed by
**VisualVM** - [download from its website](https://visualvm.github.io/). Enso
(because of building on top of Truffle) is well integrated with VisualVM's _heap
analysis_ as well as _polyglot sampler_ (more below). Enso offers various tools
that make integration with VisualVM even better.

## Sampling

**VisualVM** offers _polyglot sampler_. To use it one has to execute `enso` in
_JVM Only mode_ and also open up access to `org.graalvm.polyglot` module - as
the sampler needs to connect to the _HotSpot JVM_ and find out all existing
`Engine` instances. To do so one has to modify the
[launching instructions](Building-and-Running#running-the-ide-in-dev-mode) a
bit:

```bash
enso$ ENSO_ENGINE_ARGS=--jvm \
    JAVA_TOOL_OPTIONS=--add-opens=org.graalvm.polyglot/org.graalvm.polyglot=ALL-UNNAMED \
    corepack pnpm run dev:gui
```

Specifying `ENSO_ENGINE_ARGS` forces the _JVM Only mode_ and `JAVA_TOOL_OPTIONS`
provides access to the `org.graalvm.polyglot` module internals. Now open a
project, start VisualVM and attach to the Java process:

<img width="480" height="192" alt="attach to process"
  src="https://github.com/user-attachments/assets/e997dd7a-2856-489a-a344-31d330829839"
/>

Once connected, start the polyglot CPU sampler and then modify something in the
GUI. Each code modification results in an execution of the Enso code. The
sampler slowly collects the profiling info and presents the results for manual
inspection:

<img width="480" height="192" alt="start polyglot sampler"
  src="https://github.com/user-attachments/assets/da9167e3-f44e-4682-b90e-b45888f8f9fc"
/>

## Startup

Getting quickly ready to work is essential for good user experience. Startup
improved a lot when the Enso core was compiled into a _native executable_ - more
details in the
[Launching Enso Instantly](https://github.com/orgs/enso-org/discussions/10121)
discussion (upstream). Running Enso as a _native image_ removed all the HotSpot
JVM initialization overhead.

However that doesn't mean there are not inefficiencies in the Enso code itself.
To analyze them it is still useful to run in _JVM only mode_. Thus let this
document describe how to measure, record and analyze the startup of the Enso
engine in _JVM only mode_.

## Collecting the data via the runner

The `enso` runner also supports so called _self profiling_ with the
`--profiling-path` option (and `--profiling-time` to stop after a number of
seconds). For example the
[launching instructions](Building-and-Running#running-the-ide-in-dev-mode) can
be modified to run with the profiling enabled:

```
enso$ ENSO_ENGINE_ARGS="--jvm --profiling-path /tmp/run.npss" corepack pnpm run dev:gui
```

Open a project, work with it, then close it. The `/tmp/run.npss` file is
generated together with a sibling `/tmp/run.log` file. On Windows, use a Windows
path such as `C:\Temp\run.npss`. They can be both opened in **VisualVM** with
following command:

```
$ visualvm --openfile /tmp/run.npss
```

Unlike the _polyglot sampler_ this profiling works on the level of Java methods
and classes. It is not suitable for analyzing the behavior of Enso code, only
the supporting Java code.

### Interactively Analyze

VisualVM offers two timelines. A "stackdepth" one and also _"UI Actions"_ line.
Hovering over boxes in _"UI Actions"_ shows the messages describing what happens
in the engine - what has been logged into `run.log`. One can then select an
interval and get profiling information for that interval:

![VisualVM](https://user-images.githubusercontent.com/26887752/216099011-33866c1d-06ab-48dc-936d-b9190e80b9fb.png)

This picture shows that 2.7s is spent in the `EnsureCompiledJob` task. Overall
the goal is to log enough information to help us navigate thru the long startup
sequence. Select appropriate interval based on the displayed _UI Actions_ - e.g.
logged events - and analyze what has happened there based on the sampling of JVM
stack traces.

For timings of Enso operations rather than Java methods, turn on the
`Standard.Base.Logging.Progress` loggers; see
[Infrastructure-Logging](Infrastructure-Logging#progress-and-profiling).
