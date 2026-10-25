# Infrastructure

The Enso runtime runs on GraalVM, which is a version of the JVM. This section
contains the documentation about Enso's build and runtime infrastructure. For
building, running and testing, start at
[Building-and-Running](Building-and-Running).

- [**sbt:**](Infrastructure-SBT) How the sbt build of the engine is organised.
- [**Native Image:**](Infrastructure-Native-Image) The Native Image build of the
  engine runner (`enso`) that the IDE ships.
- [**Dual JVM mode:**](Infrastructure-Dual-JVM) Description of the Dual JVM mode
  that allows running both native-compiled code and JVM bytecode in the same
  process.
- [**Rust Parser Build:**](Rust-Parser-Build) How the Rust parser is built into
  a JNI library for the engine and WASM for the GUI.
- [**Bumping GraalVM or sbt:**](Building-and-Running#bumping-graalvm-or-sbt) The
  checklist of every place the versions are copied.
- [**Ydoc:**](Infrastructure-Ydoc) The Yjs server that runs inside the engine
  and carries all traffic between the GUI and the language server.
- [**Benchmarks:**](Infrastructure-Benchmarks) Description of the benchmarking
  infrastructure used for measuring performance of the runtime.
- [**Logging:**](Infrastructure-Logging) How the runner and the language server
  configure logging, the language server's logging server, and telemetry.
