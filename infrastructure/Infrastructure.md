# Infrastructure

The Enso runtime runs on the GraalVM which is a version of the JVM. This folder
contains all documentation pertaining to Enso's infrastructure, which is broken
up as follows:

- [**sbt:**](Infrastructure-SBT) The build tools that are used for building the project.
- [**Native Image:**](Infrastructure-Native-Image) Description of the Native Image build
  used for building the `enso` native binary.
- [**Dual JVM mode:**](Infrastructure-Dual-JVM) Description of the Dual JVM mode that allows
  running both native-compiled code and JVM bytecode in the same process.
- [**Rust:**](Infrastructure-Rust) Description of integration of the Scala project with the
  Rust components.
- [**Upgrading GraalVM:**](Infrastructure-Upgrading-GraalVM) Description of steps that have
  to be performed by each developer when the project is upgraded to a new
  version of GraalVM.
- [**Benchmarks:**](Infrastructure-Benchmarks) Description of the benchmarking
  infrastructure used for measuring performance of the runtime.
- [**Logging**:](Infrastructure-Logging) Description of an unified and centralized logging
  infrastructure that should be used by all components.
