# The Enso Protocol

The Enso protocol is how clients talk to the language server that runs inside
each engine process. It has two halves:

- a **JSON-RPC 2.0** protocol for requests, responses and notifications: files,
  text editing, execution contexts, search, libraries and so on;
- a **binary protocol**, built on [FlatBuffers](https://flatbuffers.dev), for
  file contents and byte ranges.

It is not the Microsoft Language Server Protocol. Method names, message shapes
and the session flow are Enso's own. Every message is specified in
[Language-Server-Protocol-Language-Server](Language-Server-Protocol-Language-Server),
and the shared types and errors in
[Language-Server-Protocol-Common](Language-Server-Protocol-Common).

## How the IDE reaches the language server

The GUI never opens a socket to the language server. Both protocols travel as
Yjs channels through the ydoc server, which runs in GraalJS inside the same
engine process:

```
GUI (Electron renderer)
  |  WebSocket: Yjs sync of the project's index doc
  v
ydoc server (GraalJS, in the engine)
  |  YjsChannel.Server callbacks, in-process
  v
language server (Akka) --> runtime
```

When a client connects, the ydoc server hands each channel to the language
server's callbacks: `YdocJsonRpcServer.ServerCallbacks` for JSON-RPC and
`BinaryYdocServer.BinaryServerCallbacks` for the binary protocol. Visualization
requests and data use two further channels, `vis:control` and `vis:data`. See
[IDE-Architecture](IDE-Architecture) for the whole picture and
[Infrastructure-Ydoc](Infrastructure-Ydoc) for the channels.

There are two protocol clients per open project:

- **The ydoc server.** It opens each module with `text/openFile`, holds the
  module's `text/canEdit` capability, and turns the GUI's AST edits into
  `text/applyEdit`. It listens for `text/didChange`, `text/fileModifiedOnDisk`
  and `file/event` to keep the Yjs documents in step with the disk.
- **The GUI.** It creates and drives execution contexts, loads the suggestions
  database, renames symbols, and works with the project's files: `file/*`
  requests for listing and creating them, and the binary channel for their
  contents, such as uploads.

The engine is started by the [project manager](Project-Manager-Shim) with
`--server` and `--rpc-port`. That port serves the
[HTTP endpoints](Language-Server-HTTP-Endpoints) (`/_health`, `/_idle`,
`/refactoring/renameProject`), and also accepts JSON-RPC over a WebSocket
(`JsonRpcServer`), but the IDE does not use that: its JSON-RPC goes through the
ydoc server. The ydoc server listens
on the port given in `LANGUAGE_SERVER_YDOC_PORT`, and the project manager
returns both addresses when it opens a project.

## Session initialisation

1.  **Client ID:** The client generates a UUID that identifies it for the rest
    of the session.
2.  **Protocol connection:** The client sends
    [`session/initProtocolConnection`](Language-Server-Protocol-Language-Server#sessioninitprotocolconnection)
    with its `clientId`. The server initialises its resources (the project's
    directories, the JSON-RPC protocol and the suggestions database) and
    replies with the engine version, the current edition and the content
    roots. Until then, every other request except `heartbeat/ping` and
    `refactoring/renameProject` fails with `SessionNotInitialisedError`.
    Repeating the call with the same `clientId` succeeds; a different one fails
    with `SessionAlreadyInitialisedError`.
3.  **Binary connection:** The client sends an `InitSessionCommand` with the
    same identifier on the binary channel. See
    [`session/initBinaryConnection`](Language-Server-Protocol-Language-Server#sessioninitbinaryconnection).
    Other binary commands are only handled after it.

There is no session-end message. The `YjsChannel` interface has no close
notification, so a session served over Yjs lasts until the engine stops; the
project manager stops the engine when the project is closed.

## Capabilities

Several clients can share one language server, so methods that change shared
state are gated by capabilities. A client takes one with `capability/acquire`
and gives it up with `capability/release`. The server tells it with
`capability/granted` and `capability/forceReleased` when a capability moves
between clients. Some requests grant capabilities as part of their result:
`executionContext/create` returns `executionContext/canModify` and
`executionContext/receivesUpdates`, and `text/openFile` returns
`text/canEdit` when no other client holds it.

| Capability                                  | Gates                                           |
| ------------------------------------------- | ----------------------------------------------- |
| `text/canEdit`                              | Editing and saving one file                     |
| `file/receivesTreeUpdates`                  | `file/event` notifications for a directory tree |
| `executionContext/canModify`                | Changing one execution context's stack          |
| `executionContext/receivesUpdates`          | Expression updates from one execution context   |
| `search/receivesSuggestionsDatabaseUpdates` | `search/suggestionsDatabaseUpdates`             |

Details are under
[Capabilities](Language-Server-Protocol-Language-Server#capabilities).

## Method groups

| Group                     | Prefix                                                    | What it covers                                                                            |
| ------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Session and monitoring    | `session/`, `heartbeat/`                                  | Initialising the session; liveness pings                                                  |
| Capabilities              | `capability/`                                             | Acquiring and releasing capabilities                                                      |
| Files                     | `file/`, binary commands                                  | Reading, writing, listing and watching files under the content roots                      |
| Text                      | `text/`                                                   | Opening, editing and saving modules, and edits the server makes                           |
| Execution contexts        | `executionContext/`                                       | Call stacks, recomputation, execution environment, expression updates                     |
| Visualizations            | Yjs `vis:control` and `vis:data` channels                 | Attaching visualizations and receiving their data; not JSON-RPC                           |
| Search                    | `search/`                                                 | The suggestions database, its updates, and completion                                     |
| Libraries and editions    | `library/`, `editions/`                                   | Local libraries, publishing, preinstalling, edition settings                              |
| Refactoring and workspace | `refactoring/`, `workspace/`                              | Renaming symbols and the project; project information                                     |
| Input and output          | `io/`                                                     | Redirecting standard output and error, feeding standard input                             |
| Runtime and profiling     | `runtime/`, `profiling/`                                  | Component groups, the profiler and heap snapshots                                         |

Visualizations used to be JSON-RPC methods
(`executionContext/attachVisualization` and others), with their data sent over
the binary protocol. They were replaced by a Yjs subdoc: the GUI writes requests
into it, the ydoc server's visualization bridge sends `attach` and `detach` on
`vis:control`, and the language server's `VisualizationBridgeActor` attaches the
visualization in the runtime and returns the result bytes on `vis:data`.

## The binary protocol

Every binary message is wrapped in an envelope: `InboundMessage` from the
client, `OutboundMessage` from the server. Each has a `message_id`, an optional
`correlation_id` that ties a reply to its request, and a `payload` union:

| Inbound command        | Reply                  |
| ---------------------- | ---------------------- |
| `InitSessionCommand`   | `Success`              |
| `WriteFileCommand`     | `Success`              |
| `ReadFileCommand`      | `FileContentsReply`    |
| `WriteBytesCommand`    | `WriteBytesReply`      |
| `ReadBytesCommand`     | `ReadBytesReply`       |
| `ChecksumBytesCommand` | `ChecksumBytesReply`   |

Any command can instead get an `Error` with a code, a message and an optional
payload. The schema is
[`engine/language-server/src/main/schema/binary_protocol.fbs`](https://github.com/jdunkerley/enso/blob/develop/engine/language-server/src/main/schema/binary_protocol.fbs).
sbt generates the Java bindings from it at build time (`GenerateFlatbuffers`,
which needs `flatc` at the version `flatbuffersVersion` in
`project/Dependencies.scala`). The TypeScript side is a modified copy of
`flatc` output, checked in as `app/ydoc-shared/src/binaryProtocol.ts`, so a
schema change means updating it by hand. For chunked transfers, see
[Language-Server-Streaming-File-Transfer](Language-Server-Streaming-File-Transfer).

## Where the protocol is defined

| Piece                       | Where                                                                                                                                                                                         |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Method names and shapes     | One Scala object per area, each method a `Method("…")` with its `Params` and `Result`: `ExecutionApi`, `TextApi`, `FileManagerApi`, `SearchApi`, `LibraryApi`, `SessionApi` and others |
| Registration                | `protocol/json/JsonRpc.scala` registers every method with the JSON-RPC protocol                                                                                                             |
| Request handlers            | `protocol/json/JsonConnectionController.scala` maps each method to a handler actor under `requesthandler/`                                                                                  |
| Binary handlers             | `protocol/binary/BinaryConnectionController.scala`                                                                                                                                          |
| JSON-RPC framing and errors | [`lib/scala/json-rpc-server`](https://github.com/jdunkerley/enso/tree/develop/lib/scala/json-rpc-server) (`Protocol.scala`, `YdocJsonRpcServer.scala`)                                     |
| TypeScript client           | `app/ydoc-shared/src/languageServer.ts` and `languageServerTypes.ts`                                                                                                                         |

The Scala paths are under
[`engine/language-server/src/main/scala/org/enso/languageserver/`](https://github.com/jdunkerley/enso/tree/develop/engine/language-server/src/main/scala/org/enso/languageserver).
For example, the execution context methods are in
[`runtime/ExecutionApi.scala`](https://github.com/jdunkerley/enso/blob/develop/engine/language-server/src/main/scala/org/enso/languageserver/runtime/ExecutionApi.scala).

To add a method, define it in the area's `*Api.scala` object, register it in
`JsonRpc.scala`, add a handler and map it in `JsonConnectionController.scala`,
add it to the TypeScript client, and document it on
[Language-Server-Protocol-Language-Server](Language-Server-Protocol-Language-Server).
Nothing checks that the page and the code agree, so compare the method headings
with the `Method("…")` strings when you change either.

The language server talks to the runtime through the `polyglot-api` messages
(`engine/polyglot-api`, `Runtime.scala`), delivered by the
`RuntimeServerInstrument`. It has no compile-time dependency on the runtime
itself.
