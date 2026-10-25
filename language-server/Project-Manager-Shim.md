# Project Manager Shim

`app/project-manager-shim` is the IDE's project manager: a TypeScript package
that creates, opens, closes, renames, duplicates and deletes local projects,
starts a language server for each open project, and serves the local drive's
extras (labels, Recent, datalinks, secrets, versioning, engine logs). It
replaced the Scala project manager. The name "shim" is historical: it began as a
dev-only stand-in and is now the real thing in both the dev server and the
shipped app. Its
[CLAUDE.md](https://github.com/jdunkerley/enso/blob/develop/app/project-manager-shim/CLAUDE.md)
is the detailed reference; this page is the map.

`lib/scala/project-manager` is a stub. It holds one empty class,
`EmptyProjectManager`, kept "to satisfy all the build tools", and a README that
links to a path that no longer exists. Don't extend it, and don't add
back-references to the Scala project manager when extending the shim.

## Where it runs

There is no separate server process and no WebSocket. The shim is a library of
HTTP handlers that two hosts mount on their own server:

| Host                    | Where                                                                                                                                         | Server                                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Packaged Electron app   | [`app/electron-client/src/server.ts`](https://github.com/jdunkerley/enso/blob/develop/app/electron-client/src/server.ts), in the main process | The content server: HTTPS on loopback only, port from `--server.port` (default in `app/common/src/options.ts`), or the first free one of the four above it |
| `pnpm dev:gui` (Vite)   | [`app/gui/project-manager-shim-middleware/`](https://github.com/jdunkerley/enso/tree/develop/app/gui/project-manager-shim-middleware)          | Vite dev or preview server middleware                                                                          |

Both run `acceptLocalRequest` (`handler/localRequest.ts`) before any route. It
refuses a `Host` that is not loopback (or the dev server's configured host) with
the server's port, and a cross-site `/api/` request (`Sec-Fetch-Site` or
`Origin`). No route checks its caller itself, so a new route must go through
the same hosts.

The GUI client is `ProjectManager` in
[`app/common/src/services/ProjectManager/ProjectManager.ts`](https://github.com/jdunkerley/enso/blob/develop/app/common/src/services/ProjectManager/ProjectManager.ts).

The dev host does not pass a `LocalSecrets` store, so the `secrets/` routes
fail there with `Local secrets are not available in this host.`

## Project lifecycle routes

`POST /api/project-service/project/<name>`, JSON body, served by
`ProjectService` (`src/projectService/index.ts`). `projectsDirectory` is the
folder that contains the project; the project is found by scanning it for the
UUID in each `.enso/project.json`.

| Route                | Body                                       | Result                                                                                                                       |
| -------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `project/create`     | `name`, `projectsDirectory`                | `projectId`, `projectName`, `projectNormalizedName`, `projectPath`                                                           |
| `project/open`       | `projectId`, `projectsDirectory`, `engineLogging?` | `projectId`, `languageServerJsonAddress`, `languageServerYdocAddress` (each `{host, port}`), `projectName`, `projectNormalizedName`, `projectNamespace` |
| `project/close`      | `projectId`, `projectsDirectory`           | `{}`, or `{ versioningWarning }` if the close-commit failed                                                                  |
| `project/delete`     | `projectId`, `projectsDirectory`           | `null`. Moves the project to the OS trash, or deletes it if that fails                                                        |
| `project/duplicate`  | `projectId`, `projectsDirectory`           | `projectId`, `projectName`, `projectNormalizedName`, `projectPath`                                                           |
| `project/rename`     | `projectId`, `name`, `projectsDirectory`   | `null`                                                                                                                       |

A name that is taken gets a suffix, not an error. Renaming an open project
calls the language server's `POST /refactoring/renameProject`; the directory
itself is renamed when the project closes (a shutdown hook).

`project/open` updates `lastOpened`, opens the project's engine log channel,
and starts the engine. A project already open or opening returns its existing
sockets.

## How it starts the language server

`EnsoRunner` (`src/projectService/ensoRunner.ts`) runs the engine runner (`enso`):

```
enso --server --root-id <random UUID> --project-id <UUID> --path <project dir> \
  --interface 127.0.0.1 --rpc-port <json port> [extra args]
```

- The working directory is the project's parent. On Windows a `.bat` script
  runs through `cmd.exe /c`.
- `portfinder` picks two free ports from 30616 up. The JSON-RPC port goes on
  the command line; the ydoc port goes in `LANGUAGE_SERVER_YDOC_PORT`.
- The environment also gets `ENSO_LOCAL_PROJECT_ID`,
  `ENSO_LOCAL_PROJECT_SESSION_ID`, and the host's extras (Electron adds the
  secrets key).
- Extra args come from `ENSO_ENGINE_ARGS` (split on whitespace), then the
  host's own (Electron: `--log-level trace`, profiling, `--jvm`), then
  `--vm.D <logger>.Logger.level=<level>` per `engineLogging` option.
- Readiness is polled on `http://127.0.0.1:<json port>/_health`; start-up times
  out after 30 s. A crashed server respawns, until it crashes 5 times in a
  minute.
- `project/create` runs `enso --new <path> --new-project-name <name>`.

`findEnsoExecutable` finds the runner (`enso`, or `enso.exe`/`enso.bat` on
Windows) in this order: `ENSO_ENGINE_PATH`; next to the running executable at
`resources/enso/dist/*/bin` (or `../Resources/...` on macOS); then, under the
working directory, `enso/dist/*/bin`, `built-distribution/*/enso/dist/*/bin`,
`built-distribution/*/*/bin` and `dist/backend/dist/*/bin`. The Vite config
downloads a prebuilt engine into `built-distribution/` when none is found
(`DOWNLOAD_ENSO_RUNNER=release` for the latest release, prerelease otherwise);
`corepack pnpm --filter project-manager-shim download-engine` forces a fresh
download.

## Local drive routes

All `POST /api/project-service/<route>` with a JSON object body (empty reads as
`{}`). Each group is served from a store the host passes in; without it, the
route answers with an error.

| Group      | Routes                                                                                                         | Spec                                                                                                                                                  |
| ---------- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Labels     | `labels/list`, `labels/create {value, color}`, `labels/delete {id}`, `project/set-labels {path, labels}`        | [local labels and Recent](https://github.com/jdunkerley/enso/blob/develop/docs/superpowers/specs/2026-10-11-local-labels-and-recent-design.md)         |
| Recent     | `recent/list`, `recent/record {path}`, `recent/forget {path}`                                                   | same                                                                                                                                                  |
| Versioning | `versioning/status {path}`, `init {rootPath}`, `enable {repoRoot}`, `disable {repoRoot}`, `enable-if-inside {repoRoot, rootPath}`, `commit {path, message}`, `log {path}`, `file-at {path, id, relativePath}`, `restore {path, id}`, `duplicate-at {path, id, title, parentPath}`, `set-comment {path, id, comment}` | [local git versioning](https://github.com/jdunkerley/enso/blob/develop/docs/superpowers/specs/2026-10-16-local-git-versioning-design.md)               |
| Secrets    | `secrets/list`, `create {name, value}`, `update {name, value}`, `delete {name}`, `status`                       | [local secrets](https://github.com/jdunkerley/enso/blob/develop/docs/superpowers/specs/2026-10-18-local-secrets-design.md)                              |
| Datalinks  | `datalink/read {path}`, `create {path, value}`, `update {path, value}`, `delete {path}`                         | [local-only IDE](https://github.com/jdunkerley/enso/blob/develop/docs/superpowers/specs/2026-10-17-local-only-ide-design.md)                           |

Versioning commits through the user's own `git` and only in a repository the
user has enabled; `restore` refuses a running project. No secrets route ever
returns a secret value. Datalink paths must be absolute, normalised, and end in
`.datalink`. The CLAUDE.md has the rules behind each.

## Filesystem and log commands

`POST /api/run-project-manager-command?cli-arguments=<URL-encoded JSON array>`
keeps the Scala project manager's command-line shape. The body is the file
content for `--filesystem-write-path`.

| Command                                                    | Result                                   |
| ---------------------------------------------------------- | ---------------------------------------- |
| `--filesystem-exists <path>`                               | `{ exists }`                             |
| `--filesystem-list <path>`, `--filesystem-list-recursive <path>` | `{ entries }` (directories, files, datalinks, projects with metadata and labels) |
| `--filesystem-create-directory <path>`                     | `null`                                   |
| `--filesystem-read-path <path>`                            | the file as `application/octet-stream`   |
| `--filesystem-write-path <path>`                           | `null`                                   |
| `--filesystem-move-from <path> --filesystem-move-to <path>` | `null`; commits a project move, updates Recent |
| `--filesystem-delete <path>`                               | `null`; updates Recent                   |
| `--list-project-sessions <key>`, `--list-project-session-pages <session>`, `--get-project-session-logs <session> [page]`, `--download-project-session-logs <session>` | engine log history for the Logs panel |

Live engine logs are `GET /api/engine-logs/stream?project=<GUI project id>[&channel=<id>&after=<seq>]`,
server-sent events (`hello`, buffered and live `line`/`session`/`waiting`,
`end`). See the
[engine logs panel spec](https://github.com/jdunkerley/enso/blob/develop/docs/superpowers/specs/2026-10-20-engine-logs-panel-design.md).

The Electron server also has routes of its own (root and download directory
paths, upload, archive export, project download); they are not part of the
shim.

## Files on disk

| What                    | Where                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| Projects root           | `ENSO_TEST_PROJECTS_DIR`, else `<Documents>/enso-projects`, else `~/enso/projects`                      |
| Project identity        | `<project>/.enso/project.json`: `id`, `kind`, `created`, `lastOpened`. Write it only through `localMetadata/jsonFile.ts` |
| Project name, labels    | `<project>/package.yaml`: `name`, `namespace`, `edition`, optional `labels`                             |
| Labels, Recent, consent | `<userData>/labels.json`, `recent.json`, `versioning.json`                                              |
| Secrets                 | `~/.enso/secrets.json` (`ENSO_SECRETS_FILE` overrides)                                                  |
| Engine logs             | `ENSO_LOG_DIRECTORY`, else the platform log directory (`distributionManager.ts`), one folder per project |

`<userData>` is Electron's `app.getPath('userData')`; under Vite it is
`ENSO_DEV_USER_DATA_DIR` or `app/gui/.dev-profile/userData`. Listing a folder
gives a new UUID to any project whose `id` clashes with another's.

## Errors

Every route answers HTTP 200 with a JSON-RPC-shaped body (`handler/jsonrpc.ts`):
`{ jsonrpc: "2.0", id: 0, result }` or
`{ jsonrpc: "2.0", id: 0, error: { code: 0, message, data? } }`. There are no
error codes; the GUI throws `error.message`.

- Local drive routes: `<route> failed: <message>`, for example
  `versioning/commit failed: Versioning is not enabled for the repository at …`.
- Lifecycle routes: a fixed `project/<name> failed`. The cause is only in the
  host's log.
- Filesystem commands: any failure is `Error running Project Manager command.`
  with the arguments as `data`.
- An unknown route or command names itself in the message.

## Testing

Unit tests are Vitest, in `__tests__/` folders beside the code (`src/`,
`handler/`, `projectService/`, `localMetadata/`, `localSecrets/`,
`localVersioning/`, `engineLogs/`, `childProcess/`). The versioning tests need
`git` on the `PATH`.

```bash
corepack pnpm --filter project-manager-shim test:unit
corepack pnpm --filter project-manager-shim lint
```

CI runs them with every package's `test:unit` (`corepack pnpm run ci:unit-test`
at the root).
