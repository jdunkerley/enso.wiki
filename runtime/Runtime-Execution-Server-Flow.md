# Execution Server Flow

This document describes how the internal execution server (the "runtime server")
takes requests from the language server and turns them into compilation and
execution. The language-side code is in
[`runtime-instrument-common`](https://github.com/jdunkerley/enso/tree/develop/engine/runtime-instrument-common/src/main),
under `org.enso.interpreter.instrument`; the message types are the `Api` classes
in `polyglot-api` (`org.enso.polyglot.runtime.Runtime`).

## Opening a Connection

The language server creates the engine's polyglot context with the runtime
server enabled and a message transport (`MainModule`). On start,
[`RuntimeServerInstrument`](Runtime-Instruments) starts a server at
`RuntimeServerInfo.URI`, and the transport hands the other end to the language
server's `RuntimeConnector` actor. From then on both sides exchange binary
messages serialized by `ApiSerde`: requests and notifications from the language
server, responses and notifications from the runtime.

On the language server side, the JSON-RPC methods `executionContext/create`,
`push`, `pop`, `recompute`, `interrupt`, `destroy` and `setExecutionEnvironment`
go through `ContextRegistry`, which forwards each as an `Api` request. A
`ContextEventsListener` per context turns the runtime's notifications back into
`executionContext/expressionUpdates`, `executionContext/executionFailed` and
similar notifications, batching the expression updates. File edits reach the
runtime from `CollaborativeBuffer`. The methods themselves are specified in
[Language Server Protocol](Language-Server-Protocol-Language-Server).

## Requests to Commands

The instrument's `Handler` passes every request to `CommandFactory`, which wraps
it in a command, and to `CommandExecutionEngine`, which runs it. There are two
kinds of command:

- **Synchronous** commands (`OpenFileCmd`, `CloseFileCmd`, `EditFileCmd`,
  `PopContextCmd`) run one at a time, in the order they arrived, on a single
  thread. This keeps file edits in order.
- **Asynchronous** commands (all the others, such as `CreateContextCmd`,
  `PushContextCmd`, `RecomputeContextCmd`, `AttachVisualizationCmd`,
  `RenameSymbolCmd`) run on a small thread pool.

A command does its quick state changes itself, replies, and leaves the slow work
to jobs.

## Jobs

A job (`job/Job.scala`) is a unit of work submitted to `JobExecutionEngine`.
Each job says which execution contexts it affects, whether it can be cancelled,
and whether it may be interrupted while running.

| Job                                | Kind                  | What it does                                                                                                                                     |
| ---------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `EnsureCompiledJob`                | regular               | Applies pending edits, compiles the affected modules and the project's other modules, invalidates caches, sends diagnostics, schedules indexing. |
| `ExecuteJob`                       | regular, unique       | Runs a context's call stack and sends the updates.                                                                                               |
| `UpsertVisualizationJob`           | high priority, unique | Attaches or modifies a visualization and evaluates it if the value is cached.                                                                    |
| `DetachVisualizationJob`           | regular, unique       | Removes a visualization.                                                                                                                         |
| `RefactoringRenameJob`             | regular               | Renames a symbol and returns the files it changed.                                                                                               |
| `AnalyzeModuleJob`                 | background            | Builds a module's suggestions and sends them to the language server (see [Searcher](Runtime-Searcher)).                                          |
| `DeserializeLibrarySuggestionsJob` | background, unique    | Loads a library's cached suggestions; schedules `AnalyzeLibraryModuleJob` when there is no cache.                                                |
| `AnalyzeLibraryModuleJob`          | background, unique    | Builds the suggestions for a library's modules.                                                                                                  |
| `SerializeModuleJob`               | background            | Writes a module's IR cache (see [IR Caching](Runtime-IR-Caching)).                                                                               |

`StartBackgroundProcessingJob` also exists, but the command that starts
background processing calls its logic directly. `ProgramExecutionSupport`, in
the same directory, is not a job: it holds the execution logic `ExecuteJob`
uses.

### Scheduling Rules

1. Regular jobs run on the `job-pool` thread pool, whose size is the context's
   job parallelism setting. High-priority jobs run on a separate pool.
2. Background jobs run on their own pool, but only once the language server has
   sent `StartBackgroundProcessing`. Until then they wait in a queue, and they
   are submitted in priority order when processing starts (a lower number runs
   first).
3. A _unique_ job (`UniqueJob`) replaces an equal job already scheduled: the
   older one is cancelled. `ExecuteJob` and `AnalyzeLibraryModuleJob` are
   _skip-scheduling_ unique jobs (`SkipSchedulingUniqueJob`): instead, the new
   one is dropped if an equal one is already queued. Two `ExecuteJob`s are equal
   when they have the same context, stack and execution environment.
4. Cancelling a job first asks it to stop; one that has not finished after 50
   seconds is cancelled outright (interrupted if it allows that).
5. `ExecuteJob` cannot be cancelled or interrupted when it runs in the `live`
   execution environment.

Locks (`Locking`, implemented by `ReentrantLocking`) keep the jobs apart:

- `EnsureCompiledJob` holds the **write compilation lock**, and `ExecuteJob`
  holds the **read compilation lock**. Executions can run in parallel with each
  other, but not with compilation.
- `ExecuteJob` also holds a read lock on its **context**.
- `EditFileCmd` holds a lock on the **file** and on the **pending edits**.

### Requests to Jobs

The following describes how the main requests turn into jobs.

1. **Edit file** (`EditFileCmd`): queue the edits as pending edits and update
   the file's id map. If the edit asks to execute, abort all jobs, run an
   `EnsureCompiledJob` for the file, and then an `ExecuteJob` for every context
   with a non-empty stack. Otherwise, if the id map changed, only compile.
2. **Push and pop** (`PushContextCmd`, `PopContextCmd`): abort the context's
   jobs, change the stack and reply, then run `EnsureCompiledJob` for the stack
   and, if requested, `ExecuteJob`.
3. **Recompute** (`RecomputeContextCmd`): abort the context's jobs, register the
   cache invalidation for the requested expressions (applied at the start of the
   next execution), reply, then run `EnsureCompiledJob` and `ExecuteJob`.
4. **Set expression value** (`SetExpressionValueCmd`): queue the edit, abort all
   jobs, compile the file and execute every context.
5. **Rename symbol** (`RenameSymbolCmd`): compile, run `RefactoringRenameJob`,
   then re-execute if any files changed.
6. **Visualizations**: see [below](#visualizations).
7. **Create, destroy and interrupt context**: create or remove the context's
   state; destroy aborts its jobs first; interrupt interrupts the running
   threads through the thread manager. No jobs are scheduled.
8. **Open and close file**: set or reset the module's in-memory sources. No jobs
   are scheduled.

## Execution and Updates

`ExecuteJob` runs pending execution hooks (such as cache invalidations), takes
its locks and calls `ProgramExecutionSupport.runProgram`. That executes the
bottom of the stack (an explicit call of a method) and then enters each local
call on the stack in turn, using the `IdExecutionInstrument` to observe the
expressions of the method being shown.

Each frame of the stack has a `RuntimeCache` of computed values. As expressions
are computed, or found in the cache, the runtime sends `ExpressionUpdates`
notifications with each expression's type, the method it called, profiling
information and its payload (a value, a pending value, a dataflow error or a
panic). When the run ends it sends `ExecutionComplete`, or `ExecutionFailed`
with a diagnostic, or an `ExecutionUpdate` carrying diagnostics that are not
errors.

## Visualizations

The GUI attaches visualizations through the ydoc server's visualization
channels, and the language server's `VisualizationBridgeServer` forwards them as
`Api.AttachVisualization` and `Api.DetachVisualization` (see
[Ydoc Server](Infrastructure-Ydoc#visualization-channels)).

- `AttachVisualizationCmd` and `ModifyVisualizationCmd` run an
  `UpsertVisualizationJob`. It compiles the visualization expression and
  attaches it to the expression. If the expression's value is already in the
  cache, the job computes the visualization and sends a `VisualizationUpdate`
  straight away. Otherwise it returns the context's stack, and the command runs
  an `ExecuteJob` to compute it.
- If the job cannot take its locks without waiting, it stores the visualization
  as _unevaluated_. `ExecuteJob` evaluates pending visualizations as the values
  arrive. If some are still pending at the end, it schedules another
  `ExecuteJob` for them, unless it was itself such a retry for the same
  visualizations.
- An expression evaluated in a node's frame (`VisualizationExpression.InFrame`)
  is a one-shot: it is evaluated during the next execution and then detached
  automatically.
- Failures are reported with `VisualizationExpressionFailed` or
  `VisualizationEvaluationFailed`.
- `DetachVisualizationCmd` runs a `DetachVisualizationJob`.
