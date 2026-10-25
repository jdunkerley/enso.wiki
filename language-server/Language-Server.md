# Language Server

The Enso Language Server runs inside each engine process and provides language
services to the Enso IDE. It speaks the Enso protocol and drives the runtime in
response. It is responsible for:

- **File Management:** Reading, writing, listing and watching the project's
  files, including chunked binary transfers.
- **Text Editing:** Opening modules, applying edits and saving them. The IDE's
  edits arrive from the ydoc server, which keeps the module in a Yjs document.
- **Code Execution:** Execution contexts and their call stacks, expression
  updates, and recomputation in the `Live` or `Design` execution environment.
- **Code Completion:** The suggestions database and the `search/completion`
  request, which ranks suggestions for a position in a module.
- **Libraries and Editions:** Listing, creating, publishing and preinstalling
  libraries, and the project's edition settings.
- **Refactoring:** Renaming a symbol, and renaming the project.
- **Input and Output:** Redirecting the program's standard output, error and
  input.
- **Profiling and AI:** Starting and stopping the profiler, and AI code
  completion.

This section contains all documentation pertaining to the Language Server,
which is broken up as follows:

- [**The Enso Protocol Architecture:**](Language-Server-Protocol-Architecture)
  How the protocol works: its JSON-RPC and binary halves, how a client connects,
  and where the methods are defined.
- [**Streaming File Transfer:**](Language-Server-Streaming-File-Transfer)
  Documentation on how the streaming file transfer mechanism works.

The protocol messages are broken up into documents as follows:

- [**Common Message Specification:**](Language-Server-Protocol-Common) The
  common messages and types
- [**Project Manager Shim:**](Project-Manager-Shim) The IDE's project manager:
  its HTTP routes, and how it starts the language server.
- [**Language Server Message Specification:**](Language-Server-Protocol-Language-Server)
  The messages and types pertaining to the language server component.
- [**Language Server Http Endpoints Specification**](Language-Server-HTTP-Endpoints)
  Specification of the Language Server Http endpoints.
