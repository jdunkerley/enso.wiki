# IR Caching in the Enso Compiler

While the parser (written in Rust) is fast, the compiler passes that follow are
slow and demanding, and without caching the engine would recompile the entire
standard library on every project load. To avoid that, the engine serializes the
Enso IR to a format that can later be read back in, bypassing the parser and
most compiler passes entirely. The serialization boundary is late in the
compiler pipeline, so most of the compilation work is skipped on load.

The implementation is in
[`engine/runtime/.../interpreter/caches`](https://github.com/jdunkerley/enso/tree/develop/engine/runtime/src/main/java/org/enso/interpreter/caches):
`Cache` holds the common save, load and integrity logic, and `ModuleCache`,
`ImportExportCache` and `SuggestionsCache` define the three kinds of cache.

## Serializing the IR

Using classical Java Serialization turned out to be unsuitably slow. Rather than
switching to other serialization framework that does the same, but faster,
upstream decided (in its PR #8207) to create its _own persistance framework_
(`lib/java/persistance`, package `org.enso.persist`) that radically changes the
way we can read the caches. Rather than loading all the megabytes of stored
data, it reads them _lazily on demand_.

Use following command to generate the Javadoc for the `org.enso.persist`
package, using the `javadoc` of the project's JDK:

```bash
enso$ find lib/java/persistance/src/main/java/ | grep java$ | xargs javadoc -d target/javadoc/ --snippet-path lib/java/persistance/src/test/java/
```

Then open `target/javadoc/index.html` in a browser.

In order to maximize the benefits of this process, the IR is serialized as
_late_ in the compiler pipeline as possible: after the static passes
(`CompilationStage.AFTER_STATIC_PASSES`), just before the code generation step
that generates Truffle nodes (before the `RuntimeStubsGenerator` and
`IrToTruffle` run).

This serialization takes place in an _offloaded thread_ (the single-threaded
`SerializationPool`) so that it doesn't block the compiler from continuing.

### Breaking Links

Doing this naïvely, however, means that we can inadvertently end up serializing
the entire module graph. This is due to the `BindingsMap`, which contains a
reference to the associated `runtime.Module`, from which there is a reference to
the `ModuleScope`. The `ModuleScope` may then reference other `runtime.Module`s
which all contain `IR.Module`s. Therefore, done in a silly fashion, we end up
serializing the entire reachable module graph. This is not what we want.

The `Persistance.Pool` with its `write` method allows an additional
`writeReplace` function to be associated with it. The IR caches system uses such
a function (see `CacheUtils`) to call `prepareForSerialization` on each pass's
metadata just before it is stored down:

- `BindingsMap` and its child types replace each concrete module reference
  (`BindingsMap.ModuleReference.Concrete`) with an unlinked one that holds only
  the module's qualified name (`BindingsMap.ModuleReference.Abstract`).
- As the `MetadataStorage` type that holds the `BindingsMap` is mutable it might
  be tempting to update it in place, but relying on `writeReplace` mechanism is
  safer as it only changes the format of object being written down, rather than
  modifying objects of live `IR` - potentially shared with other parts of the
  system.

Having done this, we have broken any links that the IR may hold between modules,
and can serialize each module individually.

In addition, `serializeModule` in `TruffleCompilerContext` duplicates the IR
before handing it to serialization.

## Storing the IR

There are three caches. Each has a data file and a metadata file next to it, and
the directories include the engine version, so different engine versions never
read each other's caches.

| Cache               | Holds                                     | Files                                    | Location                                                                          |
| ------------------- | ----------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------- |
| `ModuleCache`       | The IR of one module                      | `<Module>.ir`, `<Module>.meta`           | Per user: `<data>/cache/ir/<namespace>/<name>/<version>/<engine version>/…`       |
| `ImportExportCache` | The import/export bindings of one library | `<Lib>.bindings`, `.bindings.meta`       | In the library: `<library>/.enso/cache/bindings/<engine version>/<namespace>/`    |
| `SuggestionsCache`  | The suggestions of one library            | `<Lib>.suggestions`, `.suggestions.meta` | In the library: `<library>/.enso/cache/suggestions/<engine version>/<namespace>/` |

1. **With the Library** distribution: As libraries have a hidden `.enso`
   directory, the library-level caches live within it. The paths come from
   `Package.getBindingsCacheRootForPackage` and
   `Package.getSuggestionsCacheRootForPackage` in the `pkg` library. For the
   standard libraries these caches are generated when the engine distribution is
   built (the standard library indexing step), so they ship with them.
2. **Per user:** Module IR caches are stored out of line, under the IR cache
   directory of `DistributionManager.LocallyInstalledDirectories`
   (`irCacheDirectory`, which is `<data>/cache/ir`). `<data>` is the
   `ENSO_DATA_DIRECTORY` environment variable if set, and otherwise the platform
   default (`$XDG_DATA_HOME/enso` or `~/.local/share/enso` on Linux,
   `~/Library/Application Support/org.enso` on macOS, `%LOCALAPPDATA%\enso` on
   Windows). Below the library and engine version, the IR file is located in a
   directory modelled after its module path, followed by a file named after the
   module itself with the extension `.ir` (e.g. the IR for
   `Standard.Base.Data.Vector` is stored in `…/Data/Vector.ir`). See
   `ModuleCache.getCacheRoots`.

A module is serialized only when it was not itself loaded from the cache. A save
writes the data file and then its [metadata](#metadata-format) file, replacing
any previous ones.

### Metadata Format

The metadata is used for integrity checking of the cached IR to prevent loading
corrupted or out of date data from the cache. Due to the fact that engines can
only load IR created by their versions, and cached IR is located in a directory
named after the engine version, this format need not be forward compatible.

It is a small binary record, written with `DataOutputStream.writeUTF`, of these
strings in order:

| Field              | Meaning                                               |
| ------------------ | ----------------------------------------------------- |
| `sourceHash`       | The hash of the corresponding source file.            |
| `blobHash`         | The hash of the data file.                            |
| `compilationStage` | The compilation stage of the IR (`ModuleCache` only). |

All hashes are SHA-1, hex-encoded (`CacheUtils`), for performance reasons. For
the two library-level caches, `sourceHash` is the hash of the library's
qualified name rather than of any source. The engine version is encoded in the
cache path, and hence does not need to be explicitly specified in the metadata.

### Portability and Versioning

`Persistance.Pool` has a `write` method that creates a `byte[]` from a single
object and a `read` method that reads it back. The array is identified with
following header:

- 4 bytes fixed header
- 4 bytes describing the version
- 4 bytes to locate the beginning of the object (the objects aren't written
  linearly)

E.g. 12 bytes overhead before the actual data start. Following versioning is
recommended when making a change:

- when you change something really core in the `Persistance` implementation -
  change the builtin header first four bytes
- when you add or remove a Persistance implementation the version changes (as it
  is computed from all the IDs present in the system)
- when you change format of some `Persistance.writeObject` method - change its
  ID

That way the same version of Enso will recognize its `.ir` files. Different
versions of Enso will realize that the files aren't in suitable form.

Every `Persistance` class has a unique identifier. In order to keep definitions
consistent one should not attempt to use smaller `id`s than previously assigned.
One should also not delete any `Persistance` classes.

Additionally, `PerMap.serialVersionUID` version provides a seed to the version
stamp calculated from all `Persistance` classes. Increasing the
`serialVersionUID` will invalidate all caches.

## Loading the IR

Loading the IR is a multi-stage process that involves performing integrity
checking on the loaded cache. It works as follows.

1. **Find the Cache:** Check the library's `.enso/cache` folder. If there is a
   `.bindings` file, assume it is up to date and use the module's IR from it. If
   there is no such file in the _library distribution_ look in the _per user
   directory_ for the module's `.ir` file.
2. **Check Integrity:** Check the module's [metadata](#metadata-format) for
   validity according to the [integrity rules](#integrity-checking).
3. **Load:** If the cache passes the integrity check, load the `.ir` file. If
   deserialization fails in any way, immediately fall back to parsing the source
   file.
4. **Re-Link:** Relinking is part of **Load**. When using
   `Persistance.Pool.read` provide own `readResolve` function. Such a function
   gets a chance to change and replace each object read-in with appropriate
   variant respecting the whole compiler environment. The IR caches call
   `restoreFromSerialization` on each pass's metadata.

The main subtlety here is handling the dependencies between modules. We need to
ensure that, when loading multiple cached libraries, we properly handle them
one-by-one. This is done by hooking into `Compiler::parseModule` and setting
`AFTER_STATIC_PASSES` as the compilation state after loading the module. This
ties into the `ImportsResolver` and `ExportsResolver` which are run in an
un-gated fashion in `Compiler::run`.

Unlike classical Java deserialization only registered `Persistance` subclasses
may participate in deserialization making it much safer and less vulnerable.

### Integrity Checking

For a module cache to be usable, the `sourceHash` must match the hash of the
corresponding source file. `Cache` can also check that the `blobHash` matches
the hash of the data file, but none of the three caches turns that check on.

If the check fails, the cache files are deleted where possible, or ignored if
they are in a read-only location.

### Error Handling

It is important, as part of this, that we fail under all circumstances into a
working state. This means that:

- If serialization fails, we report a low-priority error message and continue.
- If deserialization fails, we fall back to loading and parsing the original
  source file.

At no point should this mechanism be exposed to the user in any visible way,
other than the fact that they may be seeing the actual files on disk.

### Imports

Integrity Checking does not check the situation when the cached module imports a
module which cache has been invalidated. For example, module `A` uses a method
`foo` from module `B` and a successful compilation resulted in IR cache for both
`A` and `B`. Later, someone modified module `B` by renaming method `foo` to
`bar`. If we only compared source hashes, `B`'s IR would be re-generated while
`A`'s would be loaded from cache, thus failing to notice method name change,
until a complete cache invalidation was forced.

Therefore, the compiler performs an additional check by invalidating module's
cache if any of its imported modules have been invalidated.

## Testing the Serialization

There are two main elements that need to be tested as part of this feature.

- `persistance` project comes with its own unit tests
- `runtime-parser` project adds tests of various core classes used during `IR`
  serialization - like Scala `List` or checks of the _laziness_ of Scala `Seq`
  (`IrPersistanceTest`)
- We need to test the serialization and deserialization process, including the
  rewrite of `BindingsMap` to work properly.
- We also need to test the discovery of cache locations on the filesystem and
  cache eviction strategies. The best way to do this is to set
  `ENSO_DATA_DIRECTORY` to a temporary directory and then directly interact with
  the filesystem. IR caches can be turned off with the runner's `--no-ir-caches`
  option.

## Import/Export caching of bindings

Import and export resolution is one of the more expensive elements in the
initial pipeline. It is also the element which does not change for the releases
library components as we do not expect users to modify them. During the initial
compilation stage we iteratively parse/load cached ir, do import resolution on
the module, followed by export resolution, and repeat the process with any
dependent modules discovered in the process. Calculating such transitive closure
is an expensive and repeatable process. By caching bindings per library we are
able to skip that process completely and discover all necessary modules of the
library in a single pass.

The bindings are serialized along with the library caches in a file with a
`.bindings` suffix.

Further more the storage of `.ir` files contains usage of _lazy_ `Seq`
references (`IrLazySeq`) to separate the general part of the `IR` tree from
elements representing method bodies. As such the compiler can process the
structure of `.ir` files, but avoid loading in `IR` for methods that aren't
being executed.
