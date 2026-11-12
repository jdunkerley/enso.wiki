# Enso Developer Wiki

This wiki is the developer documentation for
[jdunkerley/enso](https://github.com/jdunkerley/enso). User documentation is at
[help.enso.org](https://help.enso.org).

The repository holds two products:

- **The Enso IDE**: a desktop app (Electron) with a Vue graph editor and a
  dashboard for local projects. It is local-only: there is no Enso Cloud login
  or cloud drive. It ships as installers (Windows `.exe`, Linux `.AppImage`,
  macOS `.dmg`) on the
  [releases page](https://github.com/jdunkerley/enso/releases).
- **The Enso engine**: the language implementation. It covers the compiler and
  interpreter (Truffle on GraalVM), the language server and the standard
  library. The engine and standard library still support Enso Cloud, even though
  the IDE does not use it.

The two share a Rust parser. It is compiled to WASM for the IDE and to a JNI
library for the engine.

Much of this wiki was written upstream
([enso-org/enso](https://github.com/enso-org/enso)) and is being brought up to
date. Pages that don't describe current code say so in a status line under the
title:

| Status                       | Meaning                                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------------------- |
| **design (not implemented)** | A design that was never built, or only in part. Read it for ideas, not for how things work. |
| **historical (upstream)**    | Upstream's notes or processes. Kept for the record; this fork doesn't follow them.          |
| **out of date**              | Describes the right subject, but much of it is stale. It is being rewritten.                |

A page with no status line describes current code. If you find one that's wrong,
fix it, or open an issue.

## Getting started

- [**Building and Running**](Building-and-Running): prerequisites, building the
  engine and the IDE, running tests, and the formatting commands.
- [**CI and Workflows**](CI-and-Workflows): what runs on a PR, the labels, the
  changelog rule, and how releases are made.
- [**Getting Enso**](Getting-Enso): the installers, release channels and
  updates.
- [**SBT Cheatsheet**](SBT-Cheatsheet): the sbt commands for building, running
  and testing the engine.
- [**Contributing**](https://github.com/jdunkerley/enso/blob/develop/docs/CONTRIBUTING.md):
  how to set up and send changes.
- [**Enso Philosophy**](Enso-Philosophy): why Enso is built the way it is.

The build tools, by what they build:

| Tool                                             | Builds                                                                                                    |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `sbt`                                            | The engine, the language server and the standard library's Java helpers                                   |
| `corepack pnpm`                                  | The TypeScript monorepo: the IDE, ydoc and the build scripts                                              |
| `corepack pnpm --filter build-scripts run <cmd>` | Tasks that span tools, such as `ide-local` (an IDE installer), `toolchain-check`, `version` and `release` |
| `cargo`                                          | The Rust parser (`lib/rust/*`, `app/rust-ffi`)                                                            |

## Architecture

- [**IDE Architecture**](IDE-Architecture): the Electron app, the Vue GUI, the
  project manager and how the GUI reaches the engine.
- [**Project Manager Shim**](Project-Manager-Shim): the IDE's project manager
  and its routes.
- [**Runtime Guide**](Runtime-Guide): a practical tour of the interpreter and
  compiler. The most useful single page for working on the engine.
- [**Runtime**](Runtime): the runtime's design and implementation.
- [**Language Server**](Language-Server): the protocol between the IDE and the
  engine.
- [**Parser**](Parser): the Rust parser and how its output reaches the engine.
- [**Polyglot**](Polyglot): calling Java, JavaScript and Python from Enso.
- [**Infrastructure**](Infrastructure): sbt, logging, ydoc and benchmarks.
- [**Debugger**](Debugger): debugging Enso code and the engine.
- [**Engine Profiling**](Profiler-Engine): finding out why the engine is slow.
- [**Local Secrets**](Local-Secrets): how the IDE stores secrets and how the
  engine reads them.

## Language reference

- [**Syntax Reference**](Syntax-Reference): the syntax as the parser accepts it
  today. The other [Syntax](Syntax) pages go into more depth.
- [**Semantics**](Semantics): what Enso programs mean.
- [**Types in Practice**](Types-in-Practice): how types work in the engine
  today: runtime checks, conversions, dispatch and `private`. The archived
  [Types](Types) section is mostly design.

## Libraries and distribution

- [**Libraries**](Libraries): editions, library repositories and sharing, and
  notes on the Database and JDBC libraries.
- [**Distribution**](Distribution): how Enso is packaged and released,
  nightlies, licensing, and the standard libraries.

## Process

- [**Style Guides**](Style-Guide): the code style for each language.
- [**Cloud Testing**](Cloud-Testing): running the engine's cloud tests.
- [**Security policy**](https://github.com/jdunkerley/enso/blob/develop/docs/SECURITY.md)
  and the
  [**Code of Conduct**](https://github.com/jdunkerley/enso/blob/develop/docs/CODE_OF_CONDUCT.md).

## Archive

Upstream's designs, roadmaps and runbooks that this fork doesn't follow. They
are listed at the bottom of the sidebar, under **Archive**.
