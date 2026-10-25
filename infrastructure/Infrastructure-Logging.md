# Logging

The `enso` runner configures a centralized logging service on its startup and
redirects all major logging methods (the slf4j library, the JDK's
`System.getLogger` and Enso's `Standard.Base.Logging`) to the same set of
[appenders](#appenders). This behavior is the same when running in `--jvm` mode
as well as in [dual JVM mode](Infrastructure-Dual-JVM).

The idea is to aggregate all logs in one place and dispatch the log messages
appropriately to the configured appenders:

- errors and warnings are printed to the console;
- errors, warnings and info messages are recorded by the
  [file appender](#file-appender);
- a language server sends its logs over a [socket](#socket-appender) to its own
  [logging server](#logging-server), which writes the project's log file.

The system provides reasonable _default behavior_ to raise attention to problems
without logging too much. You can **opt in** to more detailed logging either
globally or per logger. See [User Config](#user-config).

## User Config

The overall logging level is set by the `--log-level` command line option of the
`enso` runner. It sets the [log level](#custom-log-levels) globally for all
loggers. `--log-level debug` makes debug messages visible, and
`--log-level trace` shows every message the code logs.

Individual loggers can be configured by setting their level. Each logger has a
_fully qualified name_, and its level is set with
`--vm.D=x.y.Z.Logger.level=debug`, where `x`, `y` and `Z` are the elements of
the logger's name, usually the package elements and class name. The value must
be a valid level name. System properties always take priority over the defaults
in the embedded config file (see [Custom Log Levels](#custom-log-levels)).

### IDE Config

When running the IDE, pass the same arguments through the `ENSO_ENGINE_ARGS`
environment variable:

```bash
enso$ ENSO_ENGINE_ARGS="--log-level debug" corepack pnpm run dev:gui
```

This turns the `DEBUG` verbosity on.

Two loggers can also be turned up from the IDE itself, in Settings → Local →
Engine logs. Each switch adds a `--vm.D <logger>.Logger.level=<level>` to the
engines of projects opened while it is on (`engineLoggingArgs` in
`app/common/src/services/engineLogs.ts`), and the Logs panel shows a source for
it:

- **Log SQL queries**: `Standard.Database.Connection` at `info`. The engine's
  configs set it to `warn`, so the queries are not logged otherwise. Every
  connection the Database library opens, data link or not, is wrapped in a
  `LocalAuditedConnection` (`JDBCProxy`), which logs each statement as
  `<jdbc url> - <operation>: <sql>`: the SQL text only, with prepared
  statements' `?` placeholders rather than their bound values. The URL goes
  through `LocalAuditedConnection.redactUrl`, which replaces the common forms of
  a password in a URL (`user:password@`, Oracle's `user/password@`, and
  password-, key-, secret- or token-like properties) with `***`. That is pattern
  matching and can't be complete, so the log should be checked before it is
  shared. The URL is only read when the first line is logged, and a failure
  there (or in the logger) never fails the connection or the statement. A
  cloud-audited connection (a data link opened while signed in to Enso Cloud,
  which only the engine and standard library still support) is wrapped in a
  `CloudAuditedConnection` instead and logs nothing locally. Code that needs a
  driver's own connection class must `unwrap` it, as `DuckDBUtils` does.
- **Log performance timings**: `Standard.Base.Logging.Progress` at `debug` (see
  [Progress and Profiling](#progress-and-profiling)).

### Progress and Profiling

Enso's `Logging` API comes with a `Progress` API. The interactive GUI uses it to
track and report the progress of longer-running tasks, and can show the progress
of a component's computation:

[FastVisualizationsIntegrated.webm](https://github.com/user-attachments/assets/5bfe60af-d3ba-4ca0-b20b-79a602c61cc9)

Such reporting is useful outside the GUI too. In particular, it can be used for
profiling. Use the [logger configuration properties](#user-config) to pick the
progress handle of interest and turn its profiling info on:

```bash
enso$ enso --vm.D=Standard.Base.Logging.Progress.Table.Logger.level=debug --run test/Table_Tests
[Standard.Base.Logging.Progress.Table.rename_columns] ADVANCE Table.rename_columns+1~21ms
[Standard.Base.Logging.Progress.Table.select_columns] ADVANCE Table.select_columns+1~8ms
[Standard.Base.Logging.Progress.Table.set] ADVANCE Table.set+1~19ms
[Standard.Base.Logging.Progress.Table.rename_columns] ADVANCE Table.rename_columns+1~16ms
```

Use `ENSO_ENGINE_ARGS` to enable the [profiling for the IDE](#ide-config):

```bash
enso$ ENSO_ENGINE_ARGS=--vm.D=Standard.Base.Logging.Progress.Table.Logger.level=debug corepack pnpm dev:gui
```

Find the timings of individual
[`Progress.run` operations](https://github.com/enso-org/enso/pull/12163)
(upstream) in the log file and/or on the console.

## Configuration in Code

All logging settings live in the `logging-service` section of a component's
config file, in HOCON as defined by
[lightbend/config](https://github.com/lightbend/config). The keys and values are
modelled on SLF4J's properties, formatting and implementations. Two components
define a logging configuration:

| Component            | Config file                                                                                                                                                       |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The runner (CLI use) | [`engine/runner/.../application.conf`](https://github.com/jdunkerley/enso/blob/develop/engine/runner/src/main/resources/application.conf)                         |
| The language server  | [`engine/language-server/.../application-ls.conf`](https://github.com/jdunkerley/enso/blob/develop/engine/language-server/src/main/resources/application-ls.conf) |

The JVM tests of several sbt projects use their own `application-test.conf`,
which logs to a `memory` appender. The language server's file also has a
`server` subsection: the configuration of its [logging server](#logging-server).

The configuration has two main sections:

- [custom log levels](#custom-log-levels);
- the [appenders](#appenders), the output targets of log events.

During a component's setup, its config file is parsed and validated. If it is
correct, the parsed representation is available as an instance of
`org.enso.logging.config.LoggingServiceConfig`, which is used to initialize the
loggers programmatically.

Any key can have a default value that an environment variable overrides. For
example

```hocon
{
  host = localhost
  host = ${?ENSO_HOST}
}
```

defines a `host` key once, but `ENSO_HOST` takes precedence if it is set when
the config file is loaded.

### Custom Log Levels

The log levels, in order of precedence, are:

- `error`
- `warn`
- `info`
- `debug`
- `trace`

The `logging-service.logger` section overrides the application's default level
for particular loggers. Each key is a logger name (or its prefix) and each value
is the level for that logger.

```hocon
logging-service.logger {
  akka.actor = info
  akka.event = error
  akka.io = error
  slick {
    jdbc.JdbcBackend.statement = debug
    "*" = error
  }
}
```

The config above limits all `akka.actor.*` loggers to info level, and the
`akka.event.*` loggers to error level only.

The config supports globs (`*`). The example sets the
`jdbc.JdbcBackend.statement` SQL statement logging to debug level, and the rest
of the slick loggers to error level.

Levels can also be set at run time through system properties, without
re-packaging the config file. For example

```hocon
akka.actor = info
```

is equivalent to

```bash
-Dakka.actor.Logger.level=info
```

A level is therefore set with `-Dx.y.Z.Logger.level`, where `x`, `y` and `Z` are
the package elements and class name. System properties always take priority over
the config file (`LoggersLevels` in `lib/scala/logging-config`).

### Truffle loggers

[TruffleLogger](https://www.graalvm.org/truffle/javadoc/com/oracle/truffle/api/TruffleLogger.html)
is independent of any other logging facility. A Truffle logger's level is set
programmatically with the
[ContextBuilder.option](<https://www.graalvm.org/truffle/javadoc/org/graalvm/polyglot/Context.Builder.html#option(java.lang.String,java.lang.String)>)
polyglot context builder option, or with the
`polyglot.log.<language-id>.<class-name>.level` system property. Setting only
`-Dpolyglot.log.<language-id>.<class-name>.level` is not enough: the level of
the forwarded log messages must also be set with
`-D<language-id>.<class-name>.Logger.level`.

For example, to set trace level for class
`com.oracle.graal.python.runtime.PythonContext` in the `python` Truffle
language, use:

```sh
-Dpolyglot.log.python.com.oracle.graal.python.runtime.PythonContext.level=FINE -Dpython.com.oracle.graal.python.runtime.PythonContext.Logger.level=trace
```

### Appenders

The output targets are configured in the `appenders` section of the config
files. An appender is equivalent to a `java.util.logging.Handler`. Each appender
section can take further required and optional keys to customize its output.

| Appender                     | Writes to                                                              |
| ---------------------------- | ---------------------------------------------------------------------- |
| `console`                    | The console                                                            |
| [`file`](#file-appender)     | A log file, with an optional rolling policy                            |
| [`socket`](#socket-appender) | A logging server                                                       |
| `memory`                     | Memory; used by the tests                                              |
| [`telemetry`](#telemetry)    | Enso Cloud's telemetry endpoint; configured only in the logging server |
| `opensearch`                 | Enso Cloud's log endpoint; configured only in the logging server       |

`default-appender` picks one appender, and [logging to a file](#logging-to-file)
can run alongside it. An environment variable can override the choice:

| Component                          | Default   | Override                  |
| ---------------------------------- | --------- | ------------------------- |
| The runner (CLI use)               | `console` | `ENSO_APPENDER_DEFAULT`   |
| A language server                  | `socket`  | `ENSO_APPENDER_DEFAULT`   |
| A language server's logging server | `console` | `ENSO_LOGSERVER_APPENDER` |

#### Format

The pattern follows Logback's classic
[PatternLayout](https://logback.qos.ch/manual/layouts.html#ClassicPatternLayout)
format.

Appenders that store or display log events can set the format of the message
with the `pattern` field, e.g.

```hocon
appenders = [
  {
    name = "console"
    pattern = "[%level{lowercase=true}] [%d{yyyy-MM-dd'T'HH:mm:ssXXX}] [%logger] %msg%n%nopex"
  }
  ...
]
```

In this example `%logger` is substituted with the name of the class the logger
was created for.

The `%nopex` key drops any stack trace attached to the log message. Without it,
a logged exception's full stack trace is included. For the full list of
formatting keys, see Logback's
[manual](https://logback.qos.ch/manual/layouts.html#ClassicPatternLayout).

#### File Appender

Enabled with the `ENSO_APPENDER_DEFAULT=file` environment variable.

The file appender writes all log events to a log file:

```hocon
{
  name = "file"
  append = <boolean, optional>
  immediate-flush = <boolean, optional>
  pattern = <string, optional>
  rolling-policy {
    max-file-size = <string, optional>
    max-history = <int, optional>
    max-total-size = <string, optional>
  }
}
```

The rolling policy is optional and turns on automatic log rotation. All its
properties are optional, with defaults in the
`org.enso.logging.config.FileAppender` config class.

#### Socket Appender

Enabled with the `ENSO_APPENDER_DEFAULT=socket` environment variable. It is the
language server's default.

```hocon
{
  name = "socket"
  hostname = <string, required>
  port = <string, required>
}
```

The two fields can be overridden with environment variables:

- `hostname` with `$ENSO_LOGSERVER_HOSTNAME`;
- `port` with `$ENSO_LOGSERVER_PORT`.

No logging server listens on a well-known port: each language server hosts its
own on a port the operating system picks (see
[Logging server](#logging-server)). So `port` defaults to `0`, which names no
server. A language server connects its socket appender to the port its own
server actually bound, whatever `port` says. Anything else - a language server
with `ENSO_LOGSERVER_START=false` - has to be given the port of a running server
through `$ENSO_LOGSERVER_PORT`; without one it logs locally and warns that it
does.

### Logging to file

By default Enso also writes logs to a log file, so even when the console shows
only warnings, the file can hold more detail, including full stack traces. Two
environment variables control it for the runner:

```bash
ENSO_LOG_TO_FILE=false enso ...            # no log file
ENSO_LOG_TO_FILE_LOG_LEVEL=trace enso ...  # the file's maximum level
```

A language server's logging server reads `ENSO_LOGSERVER_LOG_TO_FILE` and
`ENSO_LOGSERVER_LOG_TO_FILE_LOG_LEVEL` instead. Logs go under the directory in
`ENSO_LOG_DIRECTORY`, or the platform's log directory.

Logging to a file needs a `file` appender in the component's `appenders`
section.

## Logging server

In CLI mode (`enso --run script.enso`) there is no logging server: the runner
logs to its own appenders. When the IDE opens a project, the project's language
server hosts one.

The logging server is
[`org.enso.logging.service.logback.LoggingServer`](https://github.com/jdunkerley/enso/blob/develop/lib/scala/logging-service-logback/src/main/java/org/enso/logging/service/logback/LoggingServer.java),
in `lib/scala/logging-service-logback`. It
[listens](https://github.com/jdunkerley/enso/blob/develop/lib/scala/logging-service-logback/src/main/java/org/enso/logging/service/logback/SocketServer.java)
for clients that connect through a socket. Clients send log events with
[`DeferredProcessingSocketAppender`](https://github.com/jdunkerley/enso/blob/develop/lib/scala/logging-service-logback/src/main/java/org/enso/logging/service/logback/DeferredProcessingSocketAppender.java),
and
[`SocketLoggingNode`](https://github.com/jdunkerley/enso/blob/develop/lib/scala/logging-service-logback/src/main/java/org/enso/logging/service/logback/SocketLoggingNode.java)
dispatches each received event to the server's appenders.

The logging server listens on the loopback address only (`127.0.0.1`, or `::1`
when `java.net.preferIPv6Addresses` is set), on the port from
`logging-service.server.port` (`$ENSO_LOGSERVER_PORT`). All of its clients run
on the same machine, so it cannot be reached from another host; pointing a
socket appender's `hostname` at a remote machine will not work.

### One logging server per language server

Every language server starts its own logging server
(`logging-service.server.start` in `application-ls.conf`) and forwards its own
logs to it. The server writes them to that language server's project log file
(`<logs>/<project id>/enso-language-server-*.log`), and passes them to the
[telemetry](#telemetry) and `opensearch` appenders. So each project's log file
holds that project's language server's logs, and only those.

- **Port.** `logging-service.server.port` defaults to `0`: the server binds any
  free loopback port the operating system assigns, and the language server
  connects its socket appender to the port actually bound. Several language
  servers - several projects, or several IDE instances - therefore never compete
  for a port, nothing has to allocate ports for them, and closing one project
  does not affect another's logging. `$ENSO_LOGSERVER_PORT` still sets a fixed
  port explicitly.
- **Bind failure.** The server binds its port before `LoggingServer.start`
  returns (Note [Logging Server Binds Before It Starts] in `SocketServer`), so a
  port that cannot be bound - typically an explicit `$ENSO_LOGSERVER_PORT` that
  is already in use - fails the start. `LoggingSetupHelper` then writes the
  language server's logs directly to the sinks the server would have used, in
  the same process, and logs a warning that starts
  `Could not start the logging server on port <port>`. It never connects to
  whoever else holds the port.

Until [#164](https://github.com/jdunkerley/enso/pull/164) the port was fixed at
6000 and a failed bind went unnoticed: the first language server hosted the
server and every later one sent its logs into the first project's log file, lost
them once that project closed, or - when an unrelated program owned port 6000 -
sent them to that program. See Note [Each Process Hosts Its Own Logging Server]
in `LoggingSetupHelper`.

### What the IDE does with the logs

Nothing else hosts a logging server. The IDE's project manager,
[`app/project-manager-shim`](Project-Manager-Shim), starts each language server
with `ENSO_LOCAL_PROJECT_ID` and `ENSO_LOCAL_PROJECT_SESSION_ID` in its
environment. The project ID picks the log file's directory,
`<logs>/<project id>/`, and the Settings switches above add `--vm.D` logger
levels. The shim then follows the active log file (`src/engineLogs/`) and
streams it to the GUI's Logs panel; see
[Project-Manager-Shim](Project-Manager-Shim#filesystem-and-log-commands).

## Telemetry

Telemetry events are log messages in a special format, sent by a logger in the
`org.enso.telemetry` namespace. The engine and several standard libraries (their
`Internal/Telemetry.enso` modules) still emit them. The language server's socket
appender lets every telemetry event through to the logging server, whose
`telemetry` appender is meant to send them to Enso Cloud (`ENSO_CLOUD_API_URL`,
by default `https://api.cloud.enso.org`). The runner's CLI config has no
`telemetry` appender, so CLI runs send nothing.

**The IDE normally sends nothing.** The `telemetry` and `opensearch` appenders
(`RemoteAppender` in `lib/java/logging-service-common`) send only with Enso
Cloud credentials, read from `$ENSO_CLOUD_CREDENTIALS_FILE` or
`~/.enso/credentials`. The local-only IDE has no sign-in and never writes that
file. Without it, the appender logs a warning that it will not send, and drops
the events. **But** if that file exists, for example left by an upstream Enso
install, both appenders are active: telemetry and info-level engine logs go to
`https://api.cloud.enso.org` (or `ENSO_CLOUD_API_URL`). Set
`ENSO_OPENSEARCH_APPENDER_ENABLED=false` to stop the log upload.

### Logger namespace

A telemetry event must use a logger inside the `org.enso.telemetry` namespace.
From Java:

```java
var logger = org.slf4j.LoggerFactory.getLogger("org.enso.telemetry.MyLogger");
```

From Enso:

```
polyglot java import org.slf4j.LoggerFactory
logger = LoggerFactory.getLogger "org.enso.telemetry.MyLogger"
```

### LogEvent format

A telemetry message has two parts, delimited by a colon:
`<message>: <arguments>`. The `message` part describes the event. The
`arguments` part is a comma-separated list of `name={}` pairs. For compatibility
with the standard `ch.qos.logback` appenders, each value must be `{}`: the
actual values are passed as the event's argument array
(`ILoggingEvent.getArgumentArray()`), and their number must match the number of
pairs in the message.

An example in Java:

```java
logger.trace("MyEvent: name={}, age={}", "John", 42);
```

In Enso, use
[org.slf4j.spi.LoggingEventBuilder](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/spi/LoggingEventBuilder.java):

```
event_bldr = logger.atTrace
event_bldr.setMessage "MyEvent: name={}, age={}"
event_bldr.addArgument "John"
event_bldr.addArgument 42
event_bldr.log
```

This is because `trace` takes varargs, and there is no way to pass varargs from
Enso to Java. That is a Truffle API limitation, not something that could be
fixed on the Enso side.

`TelemetryLogFormatter` turns a correctly formatted event into a JSON payload,
roughly:

```json
{
  "message": "MyEvent",
  "metadata": {
    "loggerName": "org.enso.telemetry.MyLogger",
    "name": "John",
    "age": 42
  }
}
```

An event that does not follow the format is not sent; the formatter logs an
`Incorrect log message format` warning instead.

### Log level

The `telemetry` appender takes events at all levels. To keep an event out of the
other appenders, log it at `TRACE` or `DEBUG`. At `INFO` it also goes to the
[file appender](#file-appender) by default, and at higher levels to the console
as well.

Changing the log level of the `org.enso.telemetry` namespace, in the config file
or with a system property, does not affect the `telemetry` appender.

## JVM Architecture

Enso's logging uses three logging APIs: `System.getLogger`, `java.util.logging`
and `org.slf4j`. The Truffle runtime uses `jul`, and the rest of the code uses
slf4j.

The actual logging is done by the off-the-shelf `Logback` implementation with
some custom setup. All the logging APIs send their messages to `Logback`. The
configuration depends on parsing the `enso` runner's command line arguments.
That happens as early as possible, but may still suffer from bootstrapping
quirks.

### SLF4J Interface

Code must not call any of the underlying implementations, such as Log4J or
Logback, and should only request loggers through factory methods:

- use `org.slf4j.LoggerFactory` directly to get a class-specific logger;
- alternatively, use the JDK's `System.getLogger`;
- avoid `java.util.logging` unless a third-party library does it;
- Scala code is likely to use `com.typesafe.scalalogging.Logger`.

Typical logging code in Java:

```java
package foo;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class Foo {
    private Logger logger = LoggerFactory.getLogger(Foo.class);

    public void bar() {
        logger.info("Hello world!");
    }
}
```

For anything more, see the [SLF4J manual](https://www.slf4j.org/manual.html).
For an exception's full stack trace to be printed, the appender's pattern must
not contain the `%nopex` key (see [Format](#format)).

### Setting Up Logging

The `org.slf4j.Logger` instances have to know where to send log events. This is
set once, when the service starts, and applies globally while it runs; it cannot
be changed dynamically. The main (abstract) class for setting up logging is
`org.enso.logging.config.LoggerSetup`, whose instance comes from the thread-safe
`LoggerSetup.get` factory method. It has `setupXYZAppender` methods that direct
loggers to an `XYZ` appender. Avoid those; call one of the overloaded `setup`
variants instead, which initialize loggers from the `logging-service`
configuration.

```java
package foo;
import org.enso.logging.config.LoggerSetup;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.slf4j.event.Level;

public class MyService {

  private Logger logger = LoggerFactory.getLogger(MyService.class);
  ...
  public void start(Level logLevel) {
    LoggerSetup.get().setup(logLevel);
    logger.info("My service is starting...");
    ...
  }
  ...
}
```

`org.enso.logging.service.LoggingSetupHelper` covers the most common cases:
logging to a file in Enso's log directory, starting this process's own logging
server and connecting to it, or connecting to an existing logging server. When a
logging server cannot be started or reached, it falls back to logging locally
and logs a warning that says so. That is why services don't call `LoggerSetup`
directly, but provide a service-specific subclass of `LoggingSetupHelper` (the
language server's is `Logging` in `engine/language-server`).
`LoggingSetupHelper` and `LoggerSetup` provide `teardown` methods to dispose of
log events properly.

### Log Masking

Logs should not contain personally identifiable information (PII). The following
is considered PII:

- user code;
- values of executed expressions;
- values of user environment variables (variable names are not PII and can be
  logged);
- file paths inside the user project directory (system and distribution paths,
  and the path to the user project, can be logged).

The `logging-utils` library (`org.enso.logger.masking`) masks PII. To use it:

1. The logged object implements `ToLogString`, which defines its masked
   log-string representation.
2. The logging is done with a template string with `{}` placeholders, and the
   arguments:
   ```scala
   log.debug("Created {} at [{}].", obj, path)
   ```

Avoid string interpolation in log statements (`s"Created $obj"`): it uses the
default `toString` and can leak information even when the object implements
masked logging. The runner's `--no-log-masking` option turns masking off.

### Logging in Tests

`org.enso.logger.ObservedMessage.collect(logger, action)` runs `action` and
returns every message the logger reported meanwhile, so a test can check that
the expected messages were logged. `ObservedMessage.observe` delivers them to a
consumer instead.
