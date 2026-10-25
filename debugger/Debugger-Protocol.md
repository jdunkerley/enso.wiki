# Enso Debugger Protocol

The debugger protocol is a small binary protocol between the runtime and a REPL.
It lets the REPL evaluate expressions and list bindings in the scope where the
program stopped. It is built on [FlatBuffers](https://flatbuffers.dev) and
carried over a GraalVM polyglot `MessageEndpoint`, not over a socket.

It is not used by the IDE or the language server. For stepping through code,
see [Debugger-Chrome-Devtools](Debugger-Chrome-Devtools),
[Debugger-DAP](Debugger-DAP) and
[Debugger-Runtime-Debugging](Debugger-Runtime-Debugging).

## Where it is used

| Side   | Code                                                                                                                                                                                                                                                                 |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Schema | [`engine/polyglot-api/src/main/schema/debugger/`](https://github.com/jdunkerley/enso/tree/develop/engine/polyglot-api/src/main/schema/debugger): `message.fbs` and the files it includes                                                                           |
| Server | The `enso-debug-server` Truffle instrument, `ReplDebuggerInstrument` in `engine/runtime-instrument-repl-debugger`, with `DebuggerMessageHandler` in `engine/runtime-instrument-common`                                                                           |
| Client | `DebuggerSessionManagerEndpoint` and the `Debugger` helpers in `engine/polyglot-api` (`org.enso.polyglot.debugger`), driven by the runner's terminal REPL (`engine/runner`, `Repl.java`)                                                                         |

The instrument registers its server at the URI `enso://debug-server`
(`DebugServerInfo` in `engine/common`). It is enabled only when the context is
built with `enableDebugServer`, which the runner does for `--repl`:

- `enso --repl` starts a REPL straight away. The runner evaluates a module whose
  entry point is `Debug.breakpoint`.
- `enso --run <file> --repl` runs the program, and opens a REPL each time
  execution reaches `Debug.breakpoint`. Without `--repl`, `Debug.breakpoint`
  does nothing.

The runner supplies the client end through a polyglot `MessageTransport`: when
the instrument opens `enso://debug-server`, the transport returns a
`DebuggerSessionManagerEndpoint` wrapping the terminal REPL.

sbt generates the Java classes from the schema when it compiles `polyglot-api`
(`GenerateFlatbuffers`, which needs `flatc` at the version `flatbuffersVersion`
in `project/Dependencies.scala`).

## Session flow

1.  Execution reaches a `Debug.breakpoint` node, and the instrument sends a
    `SessionStartNotification` to the client.
2.  The client sends any number of `EvaluationRequest` and `ListBindingsRequest`
    messages and handles each reply.
3.  The client sends `SessionExitRequest`. The program resumes, and
    `Debug.breakpoint` returns the result of the last successful evaluation, or
    `Nothing` if there was none.

The whole session runs inside the client's handler for the start notification:
that handler must not return before it has sent the exit request. A thread that
calls `sendBinary` with the exit request never returns, as control passes back
to the interpreter. Sessions can nest: a breakpoint hit during an evaluation
starts a new session inside the current one.

## Messages

All messages to the debugger are a `Request`, and all messages from it are a
`Response`. Each wraps a union of the actual payloads.

```idl
namespace org.enso.polyglot.debugger.protocol;

// A mapping between payload enum and payload types sent to the debugger.
union RequestPayload {
    EVALUATE: EvaluationRequest,
    LIST_BINDINGS: ListBindingsRequest,
    SESSION_EXIT: SessionExitRequest
}

// An envelope for messages sent to the debugger.
table Request {
    payload: RequestPayload (required);
}

// A mapping between payload enum and payload types sent from the debugger.
union ResponsePayload {
    EVALUATION_SUCCESS: EvaluationSuccess,
    EVALUATION_FAILURE: EvaluationFailure,
    LIST_BINDINGS: ListBindingsResult,
    SESSION_START: SessionStartNotification
}

// An envelope for messages sent from the debugger.
table Response {
    payload: ResponsePayload (required);
}
```

### Session Start

Sent by the debugger when execution reaches a breakpoint. The client should
start a REPL session (`session.fbs`).

```idl
table SessionStartNotification {}
```

### Evaluation

Evaluates an arbitrary Enso expression in the scope of the breakpoint. The reply
is either the value's representation or the exception the evaluation raised
(`evaluation.fbs`).

```idl
table EvaluationRequest {
  expression: string (required);
}

table EvaluationSuccess {
  result: ObjectRepresentation (required);
}

table EvaluationFailure {
  exception: ExceptionRepresentation (required);
}
```

### List Bindings

Lists all the bindings in the scope of the breakpoint (`listbindings.fbs`).

```idl
table ListBindingsRequest {}

table ListBindingsResult {
  bindings: [Binding];
}

table Binding {
  name: string (key);
  value: ObjectRepresentation;
}
```

### Session Exit

Ends the session and resumes the program (`session.fbs`). It has no reply.

```idl
table SessionExitRequest {}
```

## Value representations

Values cross the protocol only as text, for display (`common.fbs`,
`exception.fbs`). `StackTraceElement` mirrors `java.lang.StackTraceElement`.

```idl
table ObjectRepresentation {
  representation: string;
}

table ExceptionRepresentation {
  message: string;
  stack_trace: [StackTraceElement];
  cause: ExceptionRepresentation;
}

table StackTraceElement {
  declaring_class: string;
  method_name: string;
  file_name: string;
  line_number: int;
}
```

All the tables are in the `org.enso.polyglot.debugger.protocol` namespace.
