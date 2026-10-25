# Debug Adapter Protocol

[Debug Adapter Protocol](https://www.graalvm.org/latest/tools/dap/) is yet
another instrument available for a Truffle language. The DAP is a native
protocol for VSCode and as such, works only via VSCode. To start Enso with DAP
server waiting for a client to attach, launch enso via:

```
env JAVA_TOOL_OPTIONS='-Dpolyglot.dap' ./built-distribution/enso-engine-*/enso-*/bin/enso --run ./test/Base_Tests/src/Data/Numbers_Spec.enso
```

`JAVA_TOOL_OPTIONS` only reaches a runner that starts a JVM. The runner's own
`--vm.D` option sets the same property and works for the native image runner
too:

```
./built-distribution/enso-engine-*/enso-*/bin/enso --vm.D=polyglot.dap=4711 --run ./test/Base_Tests/src/Data/Numbers_Spec.enso
```

Once DAP server is started and ready for a client to be attached, the following
output will be printed:

```
[Graal DAP] Starting server and listening on /127.0.0.1:4711
```

There is a
[Launch configuration](https://code.visualstudio.com/docs/editor/debugging#_launch-configurations)
in the repository in
[.vscode/launch.json](https://github.com/jdunkerley/enso/blob/develop/.vscode/launch.json)
named `Debug Adapter Protocol`, which attaches to port 4711. You can start
debugging via
[Run and Debug view](https://code.visualstudio.com/docs/editor/debugging#_run-and-debug-view)
by selecting the `Debug Adapter Protocol` configuration and pressing play.

Note that the port 4711 is the default port for DAP.
