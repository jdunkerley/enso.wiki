# Instruments

Instruments are used to track runtime events to allow for profiling, debugging
and other kinds of behavior analysis at runtime.

The engine has three, each in its own sbt project and JPMS module:

| Instrument                | Module                              | What it does                                                                                                           |
| ------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `IdExecutionInstrument`   | `runtime-instrument-id-execution`   | Reports the values of expressions identified by their AST ids; drives the IDE's expression updates.                    |
| `RuntimeServerInstrument` | `runtime-instrument-runtime-server` | Serves the runtime API that the language server talks to (see [Execution Server Flow](Runtime-Execution-Server-Flow)). |
| `ReplDebuggerInstrument`  | `runtime-instrument-repl-debugger`  | The interactive debugger REPL.                                                                                         |

Code they share, including the execution server's commands and jobs, is in
`runtime-instrument-common`. Test-only instruments live in
`runtime-test-instruments`.

## Naming Conventions

Every Instrument must be implemented in Java and have name that ends with
`Instrument`.

## Fixing Compilation

Annotations are used to register the implemented instruments with Graal. The
annotation processor is triggered when recompiling the Java files.
Unfortunately, when doing an incremental compilation, only the changed files are
recompiled and the annotation processor 'forgets' about other instruments that
haven't been recompiled, leading to runtime errors about missing instruments.

To avoid that, each instrument is placed in a separate subproject depending on
`runtime`. Its `@TruffleInstrument.Registration` annotation makes Truffle's
processor generate a `<Name>Provider` class, and the project's
`module-info.java` declares it with
`provides com.oracle.truffle.api.instrumentation.provider.TruffleInstrumentProvider`.
The modules are packaged as separate jars with the rest of the engine's modules
in the distribution's `component` directory.
