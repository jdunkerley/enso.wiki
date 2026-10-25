# Dual JVM Mode

_Dual JVM mode_ allows Enso to run both native-compiled code and JVM bytecode in
the same process. This enables fast startup and efficient execution of libraries
that require the JVM.

## Terminology

- **Native Image (NI):** A compiled native executable: here, the native engine
  runner (`enso`). See
  [Infrastructure-Native-Image](Infrastructure-Native-Image).
- **Substrate VM (SVM):** Java runtime for NI
  - "host JVM" in the production mode
- **HotSpot VM:** The standard Java Virtual Machine.
  - "guest JVM" in the production mode
  - the only JVM when `--jvm` switch is used
- **Channel** ([upstream #13206](https://github.com/enso-org/enso/pull/13206))
  connects the two JVMs together
  - can be [mocked in a single JVM](#debugging-a-mock-mode)

## How It Works

- The core of Enso is compiled to a native executable (NI).
- Some standard, essential libraries are compiled into NI as well
- Other less essential libraries are only compiled to JVM bytecode.
  - NI cannot run JVM bytecode directly.
  - SVM is not JVM bytecode interpreter.
- When JVM bytecode is needed, SVM loads the HotSpot VM as a shared library.
- Both VMs run in the same process and communicate efficiently.

## Motivation

- Native compilation can make executables very large and slow to build.
- Maintaining NI configuration is complex, especially for third-party libraries.
- Fast startup is important, so NI is the entry point.
- Some components will only be compiled to the JVM bytecode.
- Executing JVM bytecode in a separate process is not efficient.

## Forcing JVM Mode

- When the `--jvm` option is passed to the engine runner, NI immediately
  delegates execution to the HotSpot VM.
  - This is called **JVM mode**.
- A project can require JVM mode by setting `jvm: true` in its `package.yaml`.
- A library that is not NI-ready (its Java code is not compiled into the image)
  does not force JVM mode: its classes are loaded in the guest JVM, and the
  engine logs
  `Package ... forced to guest classloading. Use --jvm when encountering problems.`

## Debugging a Mock Mode

- to mock "dual JVM" mode in HotSpot JVM specify which libraries should use the
  _"host JVM"_ (e.g. behave like being compiled into NI in production) and which
  the _"guest JVM"_ (e.g. be loaded via HotSpot in production).
- For example:

```bash
sbt:enso> runEngineDistribution --jvm
  --vm.D=polyglot.enso.classLoading=Standard.Base:hosted,guest
  --run test/Base_Tests/ --debug
```

- says that `Standard.Base` should use _host JVM_ and all other libraries should
  use the _guest JVM_
- this mode is then **easy to debug** as everything is mocked inside of a single
  HotSpot JVM

## Observing the Channel Communication

- Since [upstream #13780](https://github.com/enso-org/enso/pull/13780) enable
  histogram of messages with `org.enso.jvm.interop.limit` property
- For example by:

```bash
sbt:enso> runEngineDistribution --jvm
  --vm.D=org.enso.jvm.interop.limit=100000
  --vm.D=polyglot.enso.classLoading=Standard.Base:hosted,guest
  --run test/Generic_JDBC_Tests
```

- one instructs the system to process messages and after each 100000 messages
- print a histogram with most frequently used message types

## Source

- [`lib/java/jvm-channel`](https://github.com/jdunkerley/enso/tree/develop/lib/java/jvm-channel):
  the channel, and loading the HotSpot VM through JNI.
- [`lib/java/jvm-interop`](https://github.com/jdunkerley/enso/tree/develop/lib/java/jvm-interop):
  interop between the two JVMs (`OtherJvmPool` reads
  `org.enso.jvm.interop.limit`).
- `EnsoPolyglotJava` in `engine/runtime`: picks the host or guest JVM for each
  library (the `enso.classLoading` option, defined in `RuntimeOptions`).

## References

- [GraalVM Isolates](https://medium.com/graalvm/isolates-and-compressed-references-more-flexible-and-efficient-memory-management-for-graalvm-a044cc50b67e)
- [Launching Enso programs instantly](https://github.com/orgs/enso-org/discussions/10121)
  (upstream)
- [Make native enso launcher smaller](https://github.com/orgs/enso-org/discussions/12446)
  (upstream)

## Related Work

- [Emit a warning on non-AOT ready libraries](https://github.com/enso-org/enso/pull/12468)
  (upstream)
- [Handle --jvm flag in process with JNI instantiated JVM](https://github.com/enso-org/enso/pull/12843)
  (upstream)
- [Callback to native executable from HotSpot JVM](https://github.com/enso-org/enso/pull/13076)
  (upstream)
- [Channel connecting two JVM instances](https://github.com/enso-org/enso/pull/13206)
  (upstream)
- [Using Channel to load Java classes](https://github.com/enso-org/enso/pull/13238)
  (upstream)
- [Moving polyglot java import handling into EpbLanguage](https://github.com/enso-org/enso/pull/13483)
  (upstream)
- [Use Dual JVM mode to run StdLib Native tests](https://github.com/enso-org/enso/pull/13570)
  (upstream)
- [Benchmark and speed dual JVM mode up](https://github.com/enso-org/enso/pull/13780)
  (upstream)
- [Distributed GC between the dual JVMs](https://github.com/enso-org/enso/pull/13855)
  (upstream)
- [No need for jvm:true when running Generic_JDBC_Tests](https://github.com/enso-org/enso/pull/13900)
  (upstream)
- [Exchanging direct ByteBuffers between the dual JVMs](https://github.com/enso-org/enso/pull/13904)
  (upstream)
