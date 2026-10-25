# Native Debugging

The engine runner (`enso`) can be built as a
[native image](Infrastructure-Native-Image#engine-configuration), and the IDE
ships it that way. Such a mode is _fast to start_ and is thus really suitable
for production. In majority of cases it behaves exactly the same as so called
`--jvm` mode used during development. As such there shall not be so much need,
to debug the _native image_ itself. Use
[runtime debugging](Debugger-Runtime-Debugging) in the JVM mode where possible.
Should JVM debugging not be enough, continue reading.

## Building for Debugging

By default the
[native image execution mode](Infrastructure-Native-Image#engine-configuration)
doesn't contain enough information for debugging. The _native executable_ needs
to be re-built with such debugging information:

```bash
enso$ ENSO_LAUNCHER=native,-ls,fast,debug sbt buildEngineDistribution
```

and then use VSCode with
[Enso extension](https://marketplace.visualstudio.com/items?itemName=Enso.enso4vscode)
to debug `enso` native executable. Btw. no need for `-ls,fast` - they just make
the build faster. The `ENSO_LAUNCHER` flags are parsed in
[`project/GraalVM.scala`](https://github.com/jdunkerley/enso/blob/develop/project/GraalVM.scala).

The extension is built from
[`tools/enso4igv`](https://github.com/jdunkerley/enso/tree/develop/tools/enso4igv).
Install it from the marketplace (published upstream), or install the `.vsix`
that this repository's `enso4igv.yml` workflow uploads as its _VSCode
Extension_ artifact.

## Enso VSCode Extension

With the
[Enso extension](https://marketplace.visualstudio.com/items?itemName=Enso.enso4vscode)
one can experience following:

![VSCode](https://github.com/user-attachments/assets/612eca0a-5125-4f57-a7dc-60f7b10ae15a)

The above picture shows what needs to be done in VSCode:

- once the _debug ready_ built is finished

- switch to _"Run and Debug"_ perspective
- select _"Launch Native Image"_ configuration (from
  [`.vscode/launch.json`](https://github.com/jdunkerley/enso/blob/develop/.vscode/launch.json);
  check that its `nativeImagePath` points at your build)
- select an `.enso` file in editor like `Vector_Spec.enso`
- press F5 to start debugging it

![debugging](https://github.com/user-attachments/assets/f78a7030-0136-4c20-8271-7b7addba0ea0)

- as soon as the output appears
- pause the execution
- inspect stack and local variables
- add breakpoints
- step in, step over, step out, continue

## Mixed Debugging

[Mixed Debugging](Debugger-Runtime-Debugging#mapping-java-and-enso-code) is
usually performed in JVM mode.
However with a bit of patience it is possible to do mixed debugging also in
_Launch Native Image_ mode with some more manual steps:

![Mixed debugging](https://github.com/user-attachments/assets/d80d604a-68c9-4a55-b2cc-a492107aab64)

- modify `launch.json` to provide `polyglot.dap` property (the commented-out
  `--vm.D=polyglot.dap=4711` argument of _Launch Native Image_)
- _Launch Native Image_ normally while an `.enso` file is selected
- wait for a request to attach DAP debugger being printed in terminal
- then start 2nd debugging via _Debug Adapter Protocol_ configuration (see
  [Debugger-DAP](Debugger-DAP))

One can debug Java via NI debugger and Enso code via the DAP. One just needs to
carefully switch between those two debugging sessions in VSCode.
