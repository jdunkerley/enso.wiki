# IDE Architecture

The desktop IDE is an Electron app. Its window runs a Vue single-page app (the
GUI). Electron's main process also hosts the project manager, which starts one
engine process per open project. The GUI talks to that engine through a Yjs
server that runs inside the engine. There is no Enso Cloud: no login, no cloud
drive, and every backend is local.

All of the IDE's code is under
[`app/`](https://github.com/jdunkerley/enso/tree/develop/app). It is a pnpm
workspace, and its packages are licensed AGPL-3.0 (the engine is Apache-2.0).

## Processes and protocols

```mermaid
flowchart LR
  subgraph electron["Electron app"]
    R["Renderer: Vue GUI<br/>(app/gui)"]
    M["Main process<br/>(app/electron-client)<br/>HTTPS content server<br/>+ project-manager-shim"]
  end
  subgraph engine["Engine process (one per open project)"]
    Y["ydoc server<br/>(ydoc-server-polyglot on GraalJS)"]
    LS["Language server"]
    RT["Runtime"]
  end
  R -- "HTTPS /api/* routes<br/>SSE engine log stream" --> M
  R -- "IPC (preload window.api)" --> M
  M -- "spawns enso --server,<br/>GET /_health" --> LS
  R -- "WebSocket: Yjs sync<br/>(JSON-RPC and binary protocol<br/>tunnelled as Yjs channels)" --> Y
  Y -- "in-process channel callbacks" --> LS
  LS --> RT
```

### Electron main process

[`app/electron-client`](https://github.com/jdunkerley/enso/tree/develop/app/electron-client)
(package `enso`) is the main process. It:

- serves the built GUI from an HTTPS content server (`src/server.ts`) bound to
  loopback only. Every request first passes `acceptLocalRequest` from the shim,
  which refuses foreign `Host` and cross-site `/api/` requests;
- runs the project manager in-process (see below) and serves its routes from the
  same server;
- exposes a small IPC API to the renderer through `src/preload.ts`, for things
  that must stay in main: the updater, the secrets master key, the native file
  browser and menus, and the local Claude agent behind the AI component;
- serves project assets on the in-app `enso://` protocol.

### Renderer: the Vue GUI

[`app/gui`](https://github.com/jdunkerley/enso/tree/develop/app/gui) (package
`enso-gui`) is one Vite-built Vue app with two features:

- the **dashboard**: the local drive, project browser and settings;
- the **project view**: the graph editor, code editor, component browser,
  visualizations and documentation editor.

Both live in one window and one router (`src/router/router.ts`). The `dashboard`
route is `/`; opening a project adds the `project/:id` route, which loads
`ProjectView.vue`.

### Project manager shim

[`app/project-manager-shim`](https://github.com/jdunkerley/enso/tree/develop/app/project-manager-shim)
is a TypeScript project manager. It replaced the Scala project manager
(`lib/scala/project-manager`), which no build uses any more; "shim" is a
historical name. It creates, lists, opens and closes projects, and to open one
it spawns the engine with `--server` and the ports it picked, then polls the
language server's `/_health` endpoint until it is up. See
[Project-Manager-Shim](Project-Manager-Shim).

The shim has two hosts: Electron's `server.ts` in the app, and the Vite
middleware in `app/gui/project-manager-shim-middleware/` under `dev:vite`. The
GUI reaches it over plain HTTP routes:

| Route                                   | What it serves                                                          |
| --------------------------------------- | ----------------------------------------------------------------------- |
| `POST /api/project-service/<method>`    | Project lifecycle, labels, Recent, versioning, secrets, datalinks       |
| `POST /api/run-project-manager-command` | Filesystem commands (list, move, delete, …), earlier log sessions       |
| `GET /api/engine-logs/stream`           | The open project's engine log, as server-sent events                    |
| other `/api/*`                          | Uploads, archive export and download, root and download directory paths |

On the GUI side, `LocalBackend` and the `ProjectManager` client in
[`app/common/src/services`](https://github.com/jdunkerley/enso/tree/develop/app/common/src/services)
wrap these routes.

### Engine: language server and ydoc

Each open project gets its own engine process. Inside it, the language server
(`engine/language-server`) drives the runtime and also launches the ydoc server
on a dedicated thread (`MainModule.scala`, via `YdocServerApi`). The ydoc server
is
[`app/ydoc-server`](https://github.com/jdunkerley/enso/tree/develop/app/ydoc-server),
bundled by
[`app/ydoc-server-polyglot`](https://github.com/jdunkerley/enso/tree/develop/app/ydoc-server-polyglot)
into one CommonJS file that GraalJS runs inside the engine's JVM. So a change to
`ydoc-server` reaches the IDE only through a rebuilt engine.

The GUI never speaks to the language server directly. It opens WebSockets to the
ydoc server only, and the ydoc server talks to the language server through
in-process channel callbacks rather than sockets.

### What Yjs syncs

The GUI and the ydoc server share these Yjs documents (shapes in
`ydoc-shared/src/yjsModel.ts`):

- **The index doc** (`DistributedProject`): the project name, the map of
  modules, project settings such as the execution mode, and the visualizations
  container.
- **One doc per module** (`ModuleDoc`): the module's AST as a map of nodes, plus
  its metadata. The GUI edits the AST; the ydoc server prints it to source text,
  diffs it, and sends `text/applyEdit` to the language server. Changes the
  language server reports (file edits on disk, reloads) flow back as Yjs
  updates. The language server owns the file at rest; Yjs is authoritative only
  while a session is live.
- **A visualizations subdoc**, fed by the language server's visualization
  bridge.

Messages that are not document state ride on Yjs channels (`ydoc-channel`) in
the index doc: the language server's JSON-RPC protocol, its binary protocol
(file reads and writes), the visualization control and data channels, and
`ydoc:control`, which the GUI uses to flush modules to disk before saving a
version. Awareness (cursors, selections) uses `y-protocols`.

For the server side, see [Infrastructure-Ydoc](Infrastructure-Ydoc).

## Packages in `app/`

| Package                | Purpose                                                                                       |
| ---------------------- | --------------------------------------------------------------------------------------------- |
| `gui`                  | The Vue GUI: dashboard and project view.                                                      |
| `electron-client`      | Electron main process, packaging (electron-builder), auto-update.                             |
| `common`               | `enso-common`: the `Backend` interface and `LocalBackend`, i18n text, shared utilities.       |
| `project-manager-shim` | The TypeScript project manager, and the local labels, Recent, versioning, secrets and logs.   |
| `ydoc-shared`          | Shared AST (`ydoc-shared/ast`), language-server types and client, Yjs model, binary protocol. |
| `ydoc-server`          | The Yjs server bridging GUI documents and the language server.                                |
| `ydoc-server-polyglot` | `ydoc-server` bundled for GraalJS inside the engine. Packaging only.                          |
| `ydoc-channel`         | Typed message channels over a Yjs doc, used by both sides.                                    |
| `ydoc-inspect`         | Dev-only proxy that logs ydoc and language-server traffic (`corepack pnpm run dev:inspect`).  |
| `rust-ffi`             | `wasm-bindgen` wrapper around the Rust parser, built to WASM.                                 |
| `lezer-markdown`       | Vendored fork of `@lezer/markdown` with Enso extensions.                                      |
| `lang-markdown`        | Vendored fork of `@codemirror/lang-markdown`, for the documentation editor.                   |
| `table-expression`     | Lezer grammar for table expressions in node widgets.                                          |

The packages depend on each other through `workspace:*` and must compile in
order. Use the root script rather than per-package `tsc`:

```bash
corepack pnpm run compile
```

## Inside the GUI

### Source folders

Three path aliases, defined in `app/gui/vite.config.ts`, map to three areas:

| Alias | Folder              | Holds                                                             |
| ----- | ------------------- | ----------------------------------------------------------------- |
| `@/`  | `src/project-view/` | Graph editor, code editor, component browser, visualizations      |
| `#/`  | `src/dashboard/`    | The drive (`layouts/`), its pages, settings                       |
| `$/`  | `src/`              | Shared code: app shell, providers, common components, utils, i18n |

Other folders at `src/`: `components/` (shared UI primitives), `providers/`
(state, see below), `utils/` (framework-free helpers, including the backend's
query and mutation options in `backendQuery.ts`), `configurations/` (keyboard
shortcuts and settings model), `router/`, `versions/` (the Versions tab),
`secrets/` and `datalinks/` (their dialogs), and `versionChecker/`. Shared code
goes at `src/`; ESLint stops anything outside `src/dashboard/` importing `#/…`
beyond an allowlist.

### State

There is no Pinia. State lives in **context stores**: a factory wrapped by
`createContextStore` (`src/project-view/providers/index.ts`), which returns a
`provideX`/`useX` pair over Vue's provide/inject.

- `src/providers/` holds the app-wide ones: the backend, drive and categories,
  settings, input bindings, toasts and modals, local versioning and local
  secrets.
- `src/providers/openedProjects/` holds per-project state: the project store
  (`project/project.ts`, which owns the Yjs docs and language-server
  connections), the graph, the module, the suggestion database and the widget
  registry.
- Backend data goes through vue-query, with options defined once in
  `src/utils/backendQuery.ts`.

### How the graph editor gets the AST

The Rust parser (`lib/rust/parser`) is compiled to WASM by
[`app/rust-ffi`](https://github.com/jdunkerley/enso/tree/develop/app/rust-ffi)
(`build-wasm.mjs`, run by `pnpm install` and by `compile`). It exports functions
such as `parse_module` and `parse_block`, which return the parse tree serialized
as bytes. `ydoc-shared/src/ast/` deserializes them with code generated from the
parser's metamodel and builds the TypeScript AST that the graph editor binds to.
Inside the engine, the same functions are provided by the JVM's parser instead
(`ydoc-server-polyglot/src/ffiPolyglot.ts`).

## Local-only features

Everything the dashboard does goes through the shim's routes, backed by files on
disk:

- **Projects and folders**: the filesystem, under the user's root and any saved
  local directories.
- **Labels and Recent**: `labels.json` and `recent.json` in Electron's
  `userData`; a project's labels are kept in its `package.yaml`.
- **Versioning**: git commits made with the user's own git, through the
  `versioning/*` routes, once the user enables the repository. The GUI flushes
  modules over `ydoc:control` before each save.
- **Secrets**: an encrypted `~/.enso/secrets.json`, managed through the
  `secrets/*` routes. Electron main holds the master key and passes it to every
  engine. See [Local-Secrets](Local-Secrets).
- **Engine logs**: the bottom dock's Logs tab reads
  `GET /api/engine-logs/stream`, which the shim feeds from the engine's stderr
  and its active log file.

There is one local user and session (`makeLocalSession` in
`src/providers/session.ts`), with no authentication.

## Where to read further

- The `CLAUDE.md` files: `app/CLAUDE.md`, then each package's, and those under
  `app/gui/src/`. They are kept current and go into far more detail, for example
  [`app/project-manager-shim/CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/app/project-manager-shim/CLAUDE.md)
  for every route.
- [Infrastructure-Ydoc](Infrastructure-Ydoc): the ydoc server inside the engine.
- [Language-Server](Language-Server): the language server and its protocol
  pages. Note that
  [Language-Server-Protocol-Architecture](Language-Server-Protocol-Architecture)
  is marked out of date and still describes the old design.
- [Project-Manager-Shim](Project-Manager-Shim) and
  [Local-Secrets](Local-Secrets).
