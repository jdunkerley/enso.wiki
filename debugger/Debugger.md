# Enso Debugger

Various documents related to Enso debugging facilities are collected herein:

- [**Chrome devtools debugger:**](Debugger-Chrome-Devtools) - debug Enso code
  using widely known Chrome devtools - comfortable for frontend developers.
- [**Runtime Debugging:**](Debugger-Runtime-Debugging) - debug Enso code & the
  internal JVM code at once (mixed debugging) in VSCode, IGV and NetBeans.
- [**Native Debugging**](Debugger-Native-Debugging) - debug Java (and Scala)
  internals inside the _native image_ build of the engine runner (`enso`)
- [**Debug adapter protocol:**](Debugger-DAP) - debug Enso code only using
  VSCode's DAP.
- [**GUI Debugging:**](Debugger-GUI-Debugging) - debug Enso GUI code in VSCode
- [**Enso own Debug Protocol:**](Debugger-Protocol) describes the protocol
  between the runtime and the REPL that `Debug.breakpoint` starts.
- [**Debugging Ydoc Server**](Infrastructure-Ydoc#debugging) inside of the
  `enso` engine

## Related

- [**Profiling the engine:**](Profiler-Engine) provides hints on profiling the
  Enso engine
