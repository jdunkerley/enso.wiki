# Enso Runtime

The Enso runtime refers to both the compiler and the optimising JIT runtime for
Enso. While this might seem like a strange choice, it makes sense internally as
the components are integrated to a level not seen in most languages. It
encompasses the following functionality:

- **Parsing:** Taking Enso code as input and generating an AST that maintains a
  sophisticated set of information about the input. The parser is written in
  Rust (see [Parser](Parser)); its output is converted to the compiler IR.
- **Desugaring:** Compiler passes that rewrite the user-facing Enso code into a
  smaller set of IR constructs.
- **Type Inference and Checking:** An opt-in static analysis that infers types
  and reports mismatches as warnings. It is off by default; see
  [Type Inference and Checking](Types-Inference-And-Checking).
- **Optimisation:** A few IR-level optimisation passes, such as
  `LambdaConsolidate`. Most optimisation is left to the Truffle JIT.
- **Code Execution:** Actually running the Enso code.
- **Introspection Hooks:** Providing hooks into the running code to allow the
  language server to inspect information about the code as it runs.

Start with the [Runtime Guide](Runtime-Guide), a tour of the code and of GraalVM
and Truffle. This section contains the rest of the documentation related to the
runtime, which is broken up as follows:

- [**Demand Analysis:**](Runtime-Demand-Analysis) A specification for the demand
  analysis process in the Enso compiler that assists users with working with
  suspended computations.
- [**Function Calling Flow:**](Runtime-Function-Call-Flow) A description of the
  involved logic that goes into a calling a function performantly in the Enso
  runtime, while also supporting the flexible function syntax.
- [**Instruments:**](Runtime-Instruments) A description of instrumentation in
  the language runtime.
- [**Execution Server Flow:**](Runtime-Execution-Server-Flow) An explanation of
  how the execution server orchestrates Enso's execution.
- [**Builtin Base Methods:**](Runtime-Builtin-Base-Methods) An explanation of
  the DSL we use for defining builtin types and methods.
- [**Searcher:**](Runtime-Searcher) An explanation of how the suggestions
  database behind code completion is built.
- [**Compiler IR:**](Runtime-Compiler-IR) An explanation of the Enso compiler
  IR.
- [**IR Caching:**](Runtime-IR-Caching) An explanation of how we cache the
  compiler IR to reduce startup times.

## Archive

These pages are upstream designs or notes that don't describe current code:

- [**Roadmap:**](Runtime-Roadmap) Upstream's high-level plan for the runtime and
  compiler.
- [**Caching:**](Runtime-Caching) A description of the runtime's value caching
  mechanism.
- [**Runtime Features:**](Runtime-Features) A description of (and plan for) the
  features of the Enso runtime.
- [**Unbounded Recursion:**](Runtime-Unbounded-Recursion) An exploration of
  techniques for achieving unbounded recursion on the JVM.
