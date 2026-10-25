# Enso Polyglot Support

Enso supports robust interoperability with other programming languages - e.g.
Enso is a _polyglot programming_ language.

### interoperability with Java

Unlike many other programming languages the _system language_ of Enso (e.g. the
language that is used to do low-level operating system tasks) is **Java**. As
such a lot of attention has been dedicated to make interoperability with
**Java** as smooth as possible:

- [**Java:**](Polyglot-Java) Detailed info about the Java polyglot bindings.

Many `Standard` libraries are using these `polyglot java import` statements.
Custom projects and libraries are encouraged to do the same. Interoperability
with Java is a first class citizen in the Enso programming language.

### Interoperability with Python, JavaScript & co.

Enso benefits from the [polyglot ecosystem of GraalVM](http://graalvm.org).
The engine ships with **JavaScript** and **Python**; other GraalVM languages
work through the same mechanism when they are available to the engine.

- [**Python:**](Polyglot-Python) Specifics of the Python polyglot bindings.

Interop with these _dynamic languages_ is primarily supported via
[foreign function definitions](Polyglot-Bindings#foreign-functions). When
accessing Python, as well as other dynamic languages, the same pattern is used:
a language included in the [distribution](Distribution-Overview) is exposed to
Enso programs through the `foreign` directive.

## Implementation

Additional overview is provided in following documents:

- [**Polyglot Bindings:**](Polyglot-Bindings) A document providing an
  overview of the mechanisms provided to work with polyglot bindings in Enso.

Implementation details are described in
[EpbLanguage javadoc](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-language-epb/src/main/java/org/enso/interpreter/epb/EpbLanguage.java).

## Archive

These pages are upstream designs or notes that don't describe current code:

- [**Typing Polyglot Bindings:**](Polyglot-Typing-Polyglot-Bindings) An exploration
  of how we can provide a modicum of type safety for the polyglot bindings in
  Enso.
