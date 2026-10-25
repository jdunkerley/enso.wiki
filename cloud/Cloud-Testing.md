# Cloud Testing

The IDE has no Enso Cloud: no login and no cloud drive. The engine and the
standard library still support it (`Standard.Base`'s `Enso_Cloud` modules,
`Enso_File`, cloud secrets and datalinks, the audit log), and
[`test/Cloud_Tests`](https://github.com/jdunkerley/enso/tree/develop/test/Cloud_Tests)
tests that support together with the HTTP library.

The suite runs in one of three modes, chosen from the environment:

| Mode       | When                                | What runs                                                 |
| ---------- | ----------------------------------- | --------------------------------------------------------- |
| None       | Neither variable below is set       | The cloud tests are reported as pending                   |
| Mock       | `ENSO_HTTP_TEST_HTTPBIN_URL` is set | The cloud tests that a mock can serve, plus the HTTP ones |
| Real cloud | `ENSO_RUN_REAL_CLOUD_TEST` is set   | Every cloud test, against a real deployment               |

The choice is made by `Cloud_Tests_Setup.prepare` in
[`Cloud_Tests_Setup.enso`](https://github.com/jdunkerley/enso/blob/develop/test/Cloud_Tests/src/Network/Enso_Cloud/Cloud_Tests_Setup.enso).
CI runs the mock mode only.

## Environment variables

| Variable                      | Read by         | Meaning                                                                                     |
| ----------------------------- | --------------- | ------------------------------------------------------------------------------------------- |
| `ENSO_HTTP_TEST_HTTPBIN_URL`  | The tests       | URL of the HTTP test helper, such as `http://localhost:8080`; a trailing slash is optional  |
| `ENSO_RUN_REAL_CLOUD_TEST`    | The tests       | Run against a real cloud. Any value counts, even an empty one                               |
| `ENSO_CLOUD_API_URL`          | `Standard.Base` | Root of the cloud API. Defaults to upstream's production API, `https://api.cloud.enso.org/` |
| `ENSO_CLOUD_CREDENTIALS_FILE` | `Standard.Base` | The credentials file. Defaults to `~/.enso/credentials`                                     |

In mock mode the tests set `ENSO_CLOUD_API_URL` and
`ENSO_CLOUD_CREDENTIALS_FILE` themselves, around each test that needs them.

## Running against the mock

The mock is part of the HTTP test helper,
[`tools/http-test-helper`](https://github.com/jdunkerley/enso/tree/develop/tools/http-test-helper),
a Java clone of httpbin with extra endpoints that imitate Enso Cloud. Start it
in one terminal:

```bash
sbt 'http-test-helper/run localhost 8080'
```

and run the suite in another:

```bash
sbt 'runEngineDistribution --env ENSO_HTTP_TEST_HTTPBIN_URL=http://localhost:8080 --run test/Cloud_Tests'
```

Stop the helper with Ctrl-C. It also serves HTTPS on the next port (8081 here),
with a self-signed certificate in `tools/http-test-helper/target/keystore.jks`
that it creates with `keytool` on first use; the tests trust it explicitly.

With a built engine in `built-distribution/`, the `stdlib-test` command does
both steps, starting the helper on a free port:

```bash
corepack pnpm --filter build-scripts run stdlib-test -- standard-library --only Cloud_Tests
```

`Cloud_Tests` belongs to the `standard-library` suite. See
[Building and Running](Building-and-Running#running-tests) for the traps in
running a test project by hand.

In mock mode the cloud API is `<helper URL>/enso-cloud-mock/`, and the tests
write a temporary credentials file with test tokens. Some tests, such as the
authentication and token-refresh ones, always use the mock, even in real-cloud
mode, because only the mock can be made to expire a token.

Testing that audit log messages are batched is a manual scenario: start the
helper with `--enable-manual-log-batching-test` and see
`batchingTestModeEnabled` in
[`PostLogHandler.java`](https://github.com/jdunkerley/enso/blob/develop/tools/http-test-helper/src/main/java/org/enso/shttp/cloud_mock/PostLogHandler.java).

## Running against a real cloud

You need an account on an Enso Cloud deployment, and a credentials file for it.
The IDE no longer writes one, so you have to provide it. It is a JSON object
with these string fields, all required:

| Field           | Meaning                                                  |
| --------------- | -------------------------------------------------------- |
| `access_token`  | The current access token                                 |
| `expire_at`     | When it expires, as an ISO-8601 date-time with an offset |
| `refresh_token` | The refresh token                                        |
| `refresh_url`   | The AWS Cognito endpoint that refreshes the access token |
| `client_id`     | The Cognito client id the refresh request is sent with   |

The library refreshes the access token through `refresh_url` when it is within
two minutes of `expire_at`. The format and the refresh are in
[`Authentication.enso`](https://github.com/jdunkerley/enso/blob/develop/distribution/lib/Standard/Base/0.0.0-dev/src/Enso_Cloud/Internal/Authentication.enso).

Then set:

```bash
export ENSO_RUN_REAL_CLOUD_TEST=1
export ENSO_CLOUD_API_URL=<root of the cloud API>     # omit for production
export ENSO_CLOUD_CREDENTIALS_FILE=<path to the file>  # omit for ~/.enso/credentials
export ENSO_HTTP_TEST_HTTPBIN_URL=http://localhost:8080
```

and run the suite as above. Keep `ENSO_HTTP_TEST_HTTPBIN_URL` and the helper:
some cloud tests, such as secrets in HTTP requests, need it even against a real
cloud. The tests create `test-run-…` directories in the account's home directory
and delete them when they finish.

`stdlib-test` refuses to start when all of the old build CLI's cloud login
variables (`ENSO_CLOUD_TEST_ACCOUNT_USERNAME`,
`ENSO_CLOUD_TEST_ACCOUNT_PASSWORD` and the three `ENSO_CLOUD_COGNITO_*` ones)
are set, because it cannot sign in. Run the real-cloud mode through
`runEngineDistribution` or the built runner instead.
