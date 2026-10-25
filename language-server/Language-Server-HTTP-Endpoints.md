# Language Server HTTP Endpoints

Language server exposes a number of HTTP endpoints on the port given by
`--rpc-port`, and on `--secure-rpc-port` over HTTPS when that is set. The same
port also accepts JSON-RPC over a WebSocket, but the IDE's JSON-RPC travels
through the ydoc server instead (see
[Language-Server-Protocol-Architecture](Language-Server-Protocol-Architecture)).
The [project manager](Project-Manager-Shim) polls `/_health` to know when a
project's engine is up, and calls `/refactoring/renameProject` when a running
project is renamed.

## `/_health`

HTTP endpoint that provides basic health checking capabilities.

### `GET | HEAD`

Returns `200 OK` as soon as the HTTP server is listening.

#### Request

```text
> GET /_health HTTP/1.1
> Host: localhost:63597
> User-Agent: curl/7.77.0
> Accept: */*
```

#### Response

```text
< HTTP/1.1 200 OK
< Date: Fri, 09 Jul 2021 15:16:16 GMT
< Content-Type: text/plain; charset=UTF-8
< Content-Length: 2
<
OK
```

## `/_health/readiness`

The server readiness probe.

### `GET | HEAD`

Returns `200 OK` when the server is initialized and `500 Internal Server Error`
otherwise.

#### Request

```text
> GET /_health/readiness HTTP/1.1
> Host: localhost:63597
> User-Agent: curl/7.77.0
> Accept: */*
```

#### Response

```text
< HTTP/1.1 200 OK
< Date: Fri, 09 Jul 2021 15:30:53 GMT
< Content-Type: text/plain; charset=UTF-8
< Content-Length: 2
<
OK
```

## `/_health/liveness`

The server liveness probe.

### `GET | HEAD`

Checks if all the server subsystems are functioning and returns `200 OK` or
`500 Internal Server Error` otherwise.

#### Request

```text
> GET /_health/liveness HTTP/1.1
> Host: localhost:60339
> User-Agent: curl/7.77.0
> Accept: */*
```

#### Response

```text
< HTTP/1.1 200 OK
< Date: Fri, 09 Jul 2021 15:35:43 GMT
< Content-Type: text/plain; charset=UTF-8
< Content-Length: 2
<
OK
```

## `/_idle`

The server idleness probe.

### `GET`

Return the amount of time the language server is idle.

#### Request

```text
> GET /_idle HTTP/1.1
> Host: localhost:60339
> User-Agent: curl/7.77.0
> Accept: */*
```

#### Response

```text
< HTTP/1.1 200 OK
< Date: Fri, 09 Jul 2021 15:44:51 GMT
< Content-Type: application/json
< Content-Length: 21
<
{"idle_time_sec":58}
```

## `/_idle/reset`

The reset request of the server idleness probe.

### `POST`

Reset the idle time of the language server.

#### Request

```text
> POST /_idle/reset HTTP/1.1
> Host: localhost:64996
> User-Agent: curl/7.77.0
> Accept: */*
```

#### Response

```text
< HTTP/1.1 200 OK
< Date: Mon, 09 Aug 2021 15:37:27 GMT
< Content-Type: text/plain; charset=UTF-8
< Content-Length: 2
<
OK
```

## `/refactoring/renameProject`

Renames the project in the running engine. It runs the
[`refactoring/renameProject`](Language-Server-Protocol-Language-Server#refactoringrenameproject)
request with the project's namespace and its old and new normalized names. The
project manager updates the project's metadata itself, and renames its directory
once the engine has stopped.

### `POST`

The body is the request's parameters as JSON. Returns `200 OK` with
`{"status":"success"}`, `400 Bad Request` with `{"error":"<message>"}` when the
body cannot be parsed or the rename fails, and `500 Internal Server Error` with
`{"error":"Not initialized"}` before the server is ready.

#### Request

```text
> POST /refactoring/renameProject HTTP/1.1
> Host: localhost:60339
> Content-Type: application/json
>
{"namespace":"local","oldName":"Old_Name","newName":"New_Name"}
```

#### Response

```text
< HTTP/1.1 200 OK
< Content-Type: text/plain; charset=UTF-8
<
{"status":"success"}
```
