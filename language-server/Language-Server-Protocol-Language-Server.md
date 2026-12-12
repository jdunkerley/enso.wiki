# Enso Protocol Language Server Message Specification

This document contains the specification of the Enso protocol messages that
pertain to the language server component. Please familiarise yourself with the
[common](Language-Server-Protocol-Common) features of the protocol before reading this
document.

For information on the design and architecture of the protocol, as well as its
transport formats, see
[Language-Server-Protocol-Architecture](Language-Server-Protocol-Architecture).

## Types

There are a number of types that are used only within the language server's
protocol messages. These are specified here.

### `ExpressionId`

An identifier used for Enso expressions.

```typescript
type ExpressionId = UUID;
```

### `ContextId`

An identifier used for execution contexts.

```typescript
type ContextId = UUID;
```

### `StackItem`

A representation of an executable position in code, used by the execution APIs.

`ExplicitCall` is a call performed at the top of the stack, to initialize the
context with first execution. The `thisArgumentsPosition` field can be omitted,
in which case the context will try to infer the argument on a best-effort basis.
E.g. for a module-level method, or a method defined on a parameter-less type,
`self` will be substituted for the unambiguous singleton instance.

`LocalCall` is a call corresponding to "entering a function call".

```typescript
type StackItem = ExplicitCall | LocalCall;

interface ExplicitCall {
  methodPointer: MethodPointer;
  thisArgumentExpression?: string;
  positionalArgumentsExpressions: string[];
}

interface LocalCall {
  expressionId: ExpressionId;
}
```

### `MethodCall`

A representation of a method call.

```typescript
interface MethodCall {
  /** The method pointer of a call. */
  methodPointer: MethodPointer;

  /** Indexes of arguments that have not been applied to this method. */
  notAppliedArguments: number[];
}
```

### `MethodPointer`

Points to a method definition.

```typescript
interface MethodPointer {
  /** The fully qualified module name. */
  module: string;

  /** The type on which the method is defined. */
  definedOnType: string;

  /** The method name. */
  name: string;
}
```

### `ProfilingInfo`

Profiling information on an executed expression. It is implemented as a union as
additional types of information will be added in the future.

```typescript
type ProfilingInfo = ExecutionTime;
```

Where:

```typescript
interface ExecutionTime {
  /** The time elapsed during the expression's evaluation, in nanoseconds. */
  nanoTime: number;
}
```

### `ExecutionEnvironment`

The execution environment of Enso runtime.

```typescript
type ExecutionEnvironment = Design | Live;
```

### `ExpressionConfig`

The expression configuration used in the recompute request.

```typescript
interface ExpressionConfig {
  /** The expression identifier. */
  expressionId: ExpressionId;
  /** The execution environment that should be used to run this expression. */
  executionEnvironment?: ExecutionEnvironment;
}
```

### `ExpressionUpdate`

An update about the computed expression.

```typescript
interface ExpressionUpdate {
  /** The id of updated expression. */
  expressionId: ExpressionId;
  /** The updated type of the expression.
   *
   *  Possible values:
   *  - empty array indicates no type information for this expression
   *  - array with a single value contains a value of this expression
   *  - array with multiple values represents an intersetion type
   */
  type: string[];
  /**
   * The list of types this expression can be converted to.
   */
  hiddenType: string[];
  /** The updated method call info. */
  methodCall?: MethodCall;
  /** Profiling information about the expression. */
  profilingInfo: ProfilingInfo[];
  /** Whether the expression's value came from the cache. */
  fromCache: boolean;
  /** An extra information about the computed value. */
  payload: ExpressionUpdatePayload;
}
```

### `ExpressionUpdatePayload`

An information about the computed value.

```typescript
type ExpressionUpdatePayload = Value | DataflowError | Panic | Pending;

/** Indicates that the expression was computed to a value. */
interface Value {
  /** Information about attached warnings. */
  warnings?: Warnings;
  /** The schema of returned function value. */
  functionSchema?: FunctionSchema;
}

/** Indicates that the expression was computed to an error. */
interface DataflowError {
  /** The list of expressions leading to the root error. */
  trace: ExpressionId[];
}

/** Indicates that the expression failed with the runtime exception. */
interface Panic {
  /** The error message. */
  message: string;
  /** The stack trace. */
  trace: ExpressionId[];
}

/** Indicates the expression is currently being computed. Optionally it
 * provides a description and fraction of completion (`0.0-1.0`). */
interface Pending {
  /** Optional message describing current operation. */
  message?: string;
  /** Optional amount of already done work as a number between `0.0` to `1.0`.
   */
  progress?: number;
  /** Indicates whether the computation of the expression has been interrupted and will be retried. */
  wasInterrupted: boolean;
}

/** Information about warnings associated with the value. */
interface Warnings {
  /** The number of attached warnings. */
  count: number;
  /** If the value has a single warning attached, this field contains textual
   * representation of the attached warning. In general, warning values should
   * be obtained by attaching an appropriate visualization to a value. */
  value?: string;
}

/** Contains a method pointer with information on the partially applied argument
 * positions. */
interface FunctionSchema {
  /** The method pointer of this function. */
  methodPointer: MethodPointer;
  /** Indexes of arguments that have not been applied to this function. */
  notAppliedArguments: number[];
}
```

### `SuggestionEntryArgument`

The argument of a [`SuggestionEntry`](#suggestionentry).

#### Format

```typescript
// The argument of a constructor, method or function suggestion.
interface SuggestionEntryArgument {
  /** The argument name. */
  name: string;
  /** The argument type. String 'Any' is used to specify generic types. */
  reprType: string;
  /** Indicates whether the argument is lazy. */
  isSuspended: boolean;
  /** Indicates whether the argument has default value. */
  hasDefault: boolean;
  /** Optional default value. */
  defaultValue?: string;
  /** Optional list of possible values that this argument takes. */
  tagValues?: string[];
}
```

### `SuggestionEntry`

The language construct that can be returned as a suggestion.

#### Format

```typescript
// The definition scope
interface SuggestionEntryScope {
  // The start position of the definition scope
  start: Position;
  // The end position of the definition scope
  end: Position;
}

// A type of suggestion entries.
type SuggestionEntry =
  // A module
  | Module
  // A type
  | Type
  // A type constructor
  | Constructor
  // A method defined on a type
  | Method
  // A function
  | Function
  // A local value
  | Local;

interface Module {
  /** The fully qualified module name. */
  module: string;

  /** The documentation string. */
  documentation?: string;

  /** The fully qualified module name re-exporting this module.
   *
   * @deprecated use reexports field instead
   */
  reexport?: string;

  /** The list of fully qualified module names re-exporting this module. */
  reexports: string[];

  /**
   * The entry comes from the catalogue of an installed library that is not
   * loaded yet. Absent means `false`.
   */
  fromCatalogue?: boolean;
}

interface Type {
  /** The external id. */
  externalId?: UUID;

  /** The type name. */
  name: string;

  /** The qualified module name where the type is defined. */
  module: string;

  /** The list of type parameters. */
  params: SuggestionEntryArgument[];

  /** Qualified name of the parent type. */
  parentType?: string;

  /** The fully qualified module name re-exporting this type.
   *
   * @deprecated use reexports field instead
   */
  reexport?: string;

  /** The list of fully qualified module names re-exporting this type. */
  reexports: string[];

  /**
   * The entry comes from the catalogue of an installed library that is not
   * loaded yet. Absent means `false`.
   */
  fromCatalogue?: boolean;

  /** The documentation string. */
  documentation?: string;
}

interface Constructor {
  /** The external id. */
  externalId?: UUID;

  /** The constructor name. */
  name: string;

  /** The qualified module name where this constructor is defined. */
  module: string;

  /** The list of arguments. */
  arguments: SuggestionEntryArgument[];

  /** The type of the constructor. */
  returnType: string;

  /** The fully qualified module name re-exporting this constructor.
   *
   * @deprecated use reexports field instead
   */
  reexport?: string;

  /** The list of fully qualified module names re-exporting this constructor. */
  reexports: string[];

  /** The documentation string. */
  documentation?: string;

  /** The list of annotations. */
  annotations: string[];

  /**
   * The entry comes from the catalogue of an installed library that is not
   * loaded yet. Absent means `false`.
   */
  fromCatalogue?: boolean;
}

interface Method {
  /** The external id. */
  externalId?: UUID;

  /** The method name. */
  name: string;

  /** The module name where this method is defined. */
  module: string;

  /** The list of arguments. */
  arguments: SuggestionEntryArgument[];

  /** The method self type. */
  selfType: string;

  /** The return type of this method. */
  returnType: string;

  /** The flag indicating whether this method is static or instance. */
  isStatic: boolean;

  /** The fully qualified module name re-exporting this method.
   *
   * @deprecated use reexports field instead
   */
  reexport?: string;

  /** The list of fully qualified module names re-exporting this method. */
  reexports: string[];

  /** The documentation string. */
  documentation?: string;

  /** The list of annotations. */
  annotations: string[];

  /**
   * The entry comes from the catalogue of an installed library that is not
   * loaded yet. Absent means `false`.
   */
  fromCatalogue?: boolean;
}

interface Function {
  /** The external id. */
  externalId?: UUID;

  /** The function name. */
  name: string;

  /** The module name where this function is defined. */
  module: string;

  /** The list of arguments. */
  arguments: SuggestionEntryArgument[];

  /** The function return type. */
  returnType: string;

  /** The scope where the function is defined. */
  scope: SuggestionEntryScope;

  /** The documentation string. */
  documentation?: string;
}

interface Local {
  /** The external id. */
  externalId?: UUID;

  /** The name of a value. */
  name: string;

  /** The module where this value is defined. */
  module: string;

  /** The type of a value. */
  returnType: string;

  /** The scope where the value is defined. */
  scope: SuggestionEntryScope;

  /** The documentation string. */
  documentation?: string;
}
```

### `SuggestionEntryType`

The suggestion entry type that is used as a filter in search requests.

#### Format

```typescript
// The kind of a suggestion.
type SuggestionEntryType =
  Module | Type | Constructor | Method | Conversion | Function | Local;
```

### `SuggestionId`

The suggestion entry id of the suggestions database.

#### Format

```typescript
type SuggestionId = number;
```

### `SuggestionsDatabaseEntry`

The entry in the suggestions database.

#### Format

```typescript
interface SuggestionsDatabaseEntry {
  /** The suggestion entry id. */
  id: SuggestionId;
  /** The suggestion entry. */
  suggestion: SuggestionEntry;
}
```

### `FieldAction`

The modifying action on a record field.

#### Format

```typescript
type FieldAction = "Remove" | "Set";
```

### `FieldUpdate`

An object representing a modification of a field in a record.

#### Format

```typescript
interface FieldUpdate<T> {
  /** The modifying action. */
  tag: FieldAction;
  /** The updated value. */
  value?: T;
}
```

### `SuggestionArgumentUpdate`

An operation applied to the suggestion argument.

#### Format

```typescript
type SuggestionArgumentUpdate =
  SuggestionArgumentAdd | SuggestionArgumentRemove | SuggestionArgumentModify;

interface SuggestionArgumentAdd {
  /** The position of the argument. */
  index: int;
  /** The argument to add. */
  argument: SuggestionEntryArgument;
}

interface SuggestionArgumentRemove {
  /** The position of the argument. */
  index: int;
}

interface SuggestionArgumentModify {
  /** The position of the argument. */
  index: int;
  /** The new name. */
  name?: FieldUpdate<string>;
  /** The new argument type. */
  reprType?: FieldUpdate<string>;
  /** The new `isSuspended` flag. */
  isSuspended?: FieldUpdate<boolean>;
  /** The new `hasDefault` flag. */
  hasDefault?: FieldUpdate<boolean>;
  /** The new default value. */
  defaultValue?: FieldUpdate<string>;
}
```

### `SuggestionsDatabaseUpdate`

The update of the suggestions database.

#### Format

```typescript
/** The kind of the suggestions database update. */
type SuggestionsDatabaseUpdate =
  | SuggestionsDatabaseUpdateAdd
  | SuggestionsDatabaseUpdateRemove
  | SuggestionsDatabaseUpdateModify;

interface SuggestionsDatabaseUpdateAdd {
  /** Suggestion entry id. */
  id: SuggestionId;
  /** Suggestion entry. */
  suggestion: SuggestionEntry;
}

interface SuggestionsDatabaseUpdateRemove {
  /** Suggestion entry id. */
  id: SuggestionId;
}

interface SuggestionsDatabaseUpdateModify {
  /** Suggestion entry id. */
  id: SuggestionId;
  /** The new external id. */
  externalId?: FieldUpdate<UUID>;
  /** The list of argument updates. */
  arguments?: SuggestionArgumentUpdate[];
  /** The new module name. */
  module?: FieldUpdate<string>;
  /** The new self type. */
  selfType?: FieldUpdate<string>;
  /** The new return type. */
  returnType?: FieldUpdate<string>;
  /** The new documentation string. */
  documentation?: FieldUpdate<string>;
  /** The new scope. */
  scope?: FieldUpdate<SuggestionEntryScope>;
  /** The new reexport field. */
  reexport?: FieldUpdate<string>;
}
```

### `Export`

The info about module re-export.

#### Format

```typescript
type Export = ExportQualified | ExportUnqualified;

interface ExportQualified {
  /** The module that re-exports the given module. */
  module: string;
  /** The new name of the given module if it was renamed in the export clause.
   *
   * e.g. `X` in `export A.B as X`. */
  alias?: string;
}

interface ExportUnqualified {
  /** The module name that re-exports the given module. */
  module: string;
}
```

### `File`

A representation of a file on disk.

#### Format

```typescript
interface File {
  /** Includes the file extension. */
  name: string;
  type: string;
}
```

### `DirectoryTree`

A directory tree is a recursive type used to represent tree structures of files
and directories. It contains files and symlinks in the `files` section and
directories in the `directories` section. When the tree was requested with the
parameter limiting the maximum depth, the bottom of the `DirectoryTree` will
contain `Directory` node in the `files` section indicating that there is a
directory, but the contents are unknown because we've reached the maximum depth.

#### Format

```typescript
interface DirectoryTree {
  path: Path;
  name: string;
  files: FileSystemObject[];
  directories: DirectoryTree[];
}
```

### `FileAttributes`

A description of the attributes of a file required by the IDE. These attributes
may be expanded in future.

#### Format

```typescript
/** A representation of the attributes of a file.
 *
 * @param creationTime creation time
 * @param lastAccessTime last access time
 * @param lastModifiedTime last modified time
 * @param kind type of [[FileSystemObject]], can be: `Directory`, `File`, `Other`
 * @param byteSize size in bytes */
interface FileAttributes {
  creationTime: UTCDateTime;
  lastAccessTime: UTCDateTime;
  lastModifiedTime: UTCDateTime;
  kind: FileSystemObject;
  byteSize: number;
}
```

### `UTCDateTime`

Time in UTC time zone represented as ISO-8601 string

#### Format

```typescript
type UTCDateTime = string;
```

### `FileEventKind`

The kind of event being described for a watched file.

#### Format

```typescript
type FileEventKind = "Added" | "Removed" | "Modified";
```

### `Position`

A representation of a position in a text file.

#### Format

```typescript
interface Position {
  /** Line position in a document (zero-based). */
  line: number;
  /** Character offset on a line in a document (zero-based). Assuming that the
   * line is represented as a string, the `character` value represents the gap
   * between the `character` and `character + 1`.
   *
   * If the character value is greater than the line length it defaults back to
   * the line length. */
  character: number;
}
```

```csharp
namespace org.enso.languageserver.protocol.binary;

struct Position {
  // Line position in a document (zero-based)
  line: uint64;
  // Character offset on a line in a document (zero-based)
  character: uint64;
}
```

### `Range`

A representation of a range of text in a text file.

For example, given the function.

```rust
0|inc x =
1|    x + 1
  ^^^^^^^^^
  012345678
```

The range of `inc` is

```typescript
{
    start: { line: 0, character: 0},
    end: { line: 0, character: 3}
}
```

The range of `1` is

```typescript
{
    start: { line: 1, character: 8},
    end: { line: 1, character: 9}
}
```

For unicode characters, the range is measured in code units, for example given
the function with the old key emoji `foo 🗝 = ...` argument consisting of two
unicode code units `\uD83D` and `\uDDDD`.

```rust
0|foo \uD83D\uDDDD = ...
  ^^^^^^^^^^^^^^^^^^
  01234     5     67
```

The range of old key emoji `🗝` argument is

```typescript
{
    start: { line: 0, character: 4},
    end: { line: 0, character: 6}
}
```

#### Format

```typescript
interface Range {
  /** The range's start position (inclusive). */
  start: Position;
  /** The range's end position (exclusive). */
  end: Position;
}
```

### `TextEdit`

A representation of a change to a text file at a given position.

#### Format

```typescript
interface TextEdit {
  /** The range of text in a text file. */
  range: Range;
  /** The change to a text file. */
  text: string;
}
```

### `DiagnosticType`

The type of diagnostic message.

#### Format

```typescript
type DiagnosticType = "Error" | "Warning";
```

### `StackTraceElement`

The frame of the stack trace. If the error refer to a builtin node, the `path`
and `location` fields will be empty.

#### Format

```typescript
interface StackTraceElement {
  /** The function name containing the stack trace element. */
  functionName: string;
  /** The location of the file. */
  path?: Path;
  /** The location of the element in the file. */
  location?: Range;
}
```

### `ExecutionResult`

An execution result object is produced as a result of an execution attempt.
Compared to `Diagnostic` object it can also represent a critical failure
information.

### `Diagnostic`

A diagnostic object is produced as a result of an execution attempt, like
pushing the method pointer to a call stack, or editing the file. It can
represent a compiler warning, a compilation error, or a runtime error. The
message has optional `path`, `location` and `stack` fields containing
information about the location in the source code.

In case of the runtime errors, the `path` and `location` fields may be empty if
the error happens in a builtin node. Then, to locate the error in the code, you
can use the `stack` field with a stack trace to find the first element with
non-empty location (as the head of the stack will point to the builtin element).

#### Format

```typescript
interface Diagnostic {
  /** The type of diagnostic message. */
  kind: DiagnosticType;
  /** The diagnostic message. */
  message: string;
  /** The location of the file containing the diagnostic. */
  path?: Path;
  /** The location of the diagnostic object in the file. */
  location?: Range;
  /** The id of the related expression. */
  expressionId?: ExpressionId;
  /** The stack trace. */
  stack: StackTraceElement[];
}
```

### `SHA3-224`

The `SHA3-224` message digest encoded as a base16 string. For the equivalent
structure on the binary connection please see [`EnsoDigest`](#ensodigest)

#### Format

```typescript
type SHA3_224 = string;
```

### `FileEdit`

A representation of a batch of edits to a file, versioned.

`SHA3_224` represents hash of the file contents. `oldVersion` is the version
you're applying your update on, `newVersion` is what you compute as the hash
after applying the changes. In other words,

```python
hash(origFile) == oldVersion
hash(applyEdits(origFile, edits)) == newVersion
```

it's a sanity check to make sure that the diffs are applied consistently.

Consecutive text edits are applied sequentially, every one acting on the result
of applying previous ones on the original buffer contents. In pseudocode:

```haskell
applyEdits buffer [] = buffer
applyEdits buffer (first : rest) = applyEdits (applyTextEdit buffer first) rest
```

#### Format

```typescript
interface FileEdit {
  path: Path;
  edits: TextEdit[];
  oldVersion: SHA3_224;
  newVersion: SHA3_224;
}
```

### `FileContents`

A representation of the contents of a file.

#### Format

```typescript
interface FileContents<T> {
  contents: T;
}

class TextFileContents extends FileContents<string> {}
```

### `FileSystemObject`

A representation of what kind of type a filesystem object can be.

#### Format

```typescript
type FileSystemObject = Directory | SymlinkLoop | File | Other;

/**
 * Represents a directory.
 *
 * @param name a name of the directory
 * @param path a path to the directory
 */
interface Directory {
  name: string;
  path: Path;
}

/**
 * Represents a symbolic link that creates a loop.
 *
 * @param name a name of the symlink
 * @param path a path to the symlink
 * @param target a target of the symlink. Since it is a loop,
 * target is a subpath of the symlink
 */
interface SymlinkLoop {
  name: string;
  path: Path;
  target: Path;
}

/**
 * Represents a file.
 *
 * @param name a name of the file
 * @param path a path to the file
 */
interface File {
  name: string;
  path: Path;
}

/**
 * Represents unrecognized object.
 * Example is a broken symbolic link.
 */
interface Other {
  name: string;
  path: Path;
}
```

### `WorkspaceEdit`

This is a message to be specified once we better understand the intricacies of
undo/redo.

### `EnsoDigest`

A counterpart to [SHA3-224](#sha3-224) for the binary connection, this is a
standard message digest encoded using FlatBuffers.

```csharp
namespace org.enso.languageserver.protocol.binary;

table EnsoDigest {
  bytes : [ubyte] (required);
}
```

Notes:

- It is an error for the length of the vector `bytes` to not be equal to 28 (224
  / 8). This is the length of the chosen digest in bytes.

### `FileSegment`

A representation of a segment of a file for use in the binary protocol.

```csharp
namespace org.enso.languageserver.protocol.binary;

table FileSegment {
  // The file to access.
  path : Path (required);
  // The byte offset in the file to read from.
  byteOffset : ulong;
  // The number of bytes to read.
  length : ulong;
}
```

The `byteOffset` property is zero-indexed, so the last byte in the file is at
index `file.length - 1`.

### `ContentRoot`

A representation of a content root for use in the IDE. A content root represents
a location on a real file-system that has been virtualised for use in the Enso
VFS.

```typescript
type ContentRoot = Project | FileSystemRoot | Home | Library | Custom;
```

```typescript
/** This content root points to the project home. */
interface Project {
  /** A unique identifier for the content root. */
  id: UUID;
}

/** This content root points to the system root (`/`) on unix systems, or to a
 * drive root on Windows. In Windows' case, there may be multiple `Root` entries
 * corresponding to the various drives. */
interface FileSystemRoot {
  /** A unique identifier for the content root. */
  id: UUID;
  /** The absolute filesystem path of the content root. */
  path: string;
}

/** The user's home directory. */
interface Home {
  /** A unique identifier for the content root. */
  id: UUID;
}

/** An Enso library location. */
interface Library {
  /** A unique identifier for the content root. */
  id: UUID;
  /** The namespace of the library. */
  namespace: string;
  /** The name of the library. */
  name: string;
  /** The version of the library.
   * It is either a semver version or the string "local". */
  version: string;
}

/** A content root that has been added by the IDE (unused for now). */
interface Custom {
  /** A unique identifier for the content root. */
  id: UUID;
}
```

### `LibraryEntry`

Represents a library available in a resolved edition.

```typescript
interface LibraryEntry {
  namespace: string;
  name: string;
  version: LibraryVersion;
  isCached: boolean;
}
```

### `LibraryVersion`

Represents a library version, as returned in `LibraryEntry`.

```typescript
type LibraryVersion = LocalLibraryVersion | PublishedLibraryVersion;

/** A library version that references a version of the library published in some
 * repository. */
interface PublishedLibraryVersion {
  /** A semver-compliant version of the library. */
  version: string;
  /** A URL to the repository from which this library will be downloaded. */
  repositoryUrl: string;
}

/** A library version that references a locally editable version of the library.
 */
interface LocalLibraryVersion {}
```

### `Contact`

Represents contact information of authors or maintainers.

Both fields are optional, but for the contact to be valid, at least one of them
must be defined.

```typescript
interface Contact {
  name?: string;
  email?: string;
}
```

### `EditionReference`

A reference to a specific edition.

Currently, it can either reference an edition by its name, or reference the
edition associated with the currently open project.

```typescript
type EditionReference = NamedEdition | CurrentProjectEdition;

/** The edition associated with the current project, with all of its overrides.
 */
interface CurrentProjectEdition {}

/** An edition stored under a given name. */
interface NamedEdition {
  editionName: string;
}
```

### `LibraryComponentGroups`

The description of component groups provided by the package. Object fields can
be omitted if the corresponding list is empty.

```typescript
interface LibraryComponentGroups {
  /** The list of component groups provided by the package. */
  newGroups?: LibraryComponentGroup[];

  /** The list of component groups that this package extends.*/
  extendedGroups?: LibraryComponentGroup[];
}
```

### `LibraryComponentGroup`

The component group provided by a library.

```typescript
interface LibraryComponentGroup {
  /** The fully qualified library name. A string consisting of a namespace and
   * a library name separated by a dot `<namespace>.<library name>`,
   * e.g. `Standard.Base`. */
  library: string;
  /** The group name without the library name prefix.
   *  e.g. given the `Standard.Base.Group 1` group reference,
   * the `name` field contains `Group 1`. */
  name: string;
  color?: string;
  icon?: string;
  /** A list of components provided by this component group. */
  exports: LibraryComponent[];
}
```

### `LibraryComponent`

A single component of a component group.

```typescript
interface LibraryComponent {
  /** The component name. */
  name: string;
  /** The component shortcut. */
  shortcut?: string;
}
```

## Connection Management

In order to properly set-up and tear-down the language server connection, we
need a set of messages to control this process.

### `session/initProtocolConnection`

This message initializes the connection used to send the textual protocol
messages. This initialization is important such that the client identifier can
be correlated between the textual and data connections.

The subsequent `session/initProtocolConnection` calls with same clientId will
immediately return success message. Until the session is initialised, every
other request except `heartbeat/ping` and `refactoring/renameProject` fails with
[`SessionNotInitialisedError`](#sessionnotinitialisederror).

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface SessionInitProtocolConnectionParameters {
  clientId: UUID;
}
```

#### Result

```typescript
interface SessionInitProtocolConnectionResult {
  /** The version of the engine. */
  ensoVersion: string;
  /** The edition the engine was built with. */
  currentEdition: string;
  contentRoots: ContentRoot[];
  /** The optional protocol features the server supports. A client that does
   *  not find a feature does not use it. `callSamples`:
   *  `executionContext/setCallSamples` and `executionContext/callSamples`. */
  features: string[];
}
```

#### Errors

- [`SessionAlreadyInitialisedError`](#sessionalreadyinitialisederror) to signal
  that the session is already initialized with different clientId.
- [`ResourcesInitializationError`](#resourcesinitializationerror) to signal
  about the error during the initialization of Language Server resources.

### `session/initBinaryConnection`

This message initializes the data connection used for transferring binary data
between engine and clients. This initialization is important such that the
client identifier can be correlated between the data and textual connections.

This is not a JSON-RPC method: the heading names the binary-protocol
`InitSessionCommand`. The server ignores every other binary command until it has
received this one.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Data
- **Visibility:** Public

#### Parameters

```csharp
namespace org.enso.languageserver.protocol.binary;

// A command initializing a data session.
table InitSessionCommand {
  // A unique identifier of a client initializing the session.
  identifier: EnsoUUID (required);
}

root_type InitSessionCommand;
```

#### Result

```csharp
namespace org.enso.languageserver.protocol.binary;

// Indicates an operation has succeeded.
table Success {}
```

#### Errors

None

## Capability Management

In order to mediate between multiple clients properly, the language server has a
robust notion of capability management to grant and remove permissions from
clients.

### `capability/acquire`

This requests that the server grant the specified capability to the requesting
client.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface CapabilityAcquireParameters {
  method: string;
  registerOptions?: any;
}
```

The `registerOptions` are determined by the `method`. The method must be listed
in the section on [capabilities](#capabilities) below.

#### Result

```typescript
type CapabilityAcquireResult = null;
```

#### Errors

TBC

### `capability/release`

This requests that the server acknowledge that the client is releasing a given
capability.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface CapabilityReleaseParameters {
  registration: CapabilityRegistration;
}
```

#### Result

```typescript
type CapabilityReleaseResult = null;
```

#### Errors

TBC

### `capability/granted`

This notifies the client that it has been granted a capability without any
action on its part.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface CapabilityGrantedNotification {
  registration: CapabilityRegistration;
}
```

### `capability/forceReleased`

This notifies the client that a capability has been forcibly removed from its
capability set.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface CapabilityForceReleasedNotification {
  registration: CapabilityRegistration;
}
```

#### Errors

TBC

## Capabilities

The capability management features work with the following capabilities.

### `text/canEdit`

This capability states that the capability has the ability to perform both
`text/applyEdit` and `text/save` for the specified file.

- **method:** `text/canEdit`
- **registerOptions:** `{path: Path;}`

#### Enables

- [`text/applyEdit`](#textapplyedit)
- [`text/save`](#textsave)

#### Disables

None

### `file/receivesTreeUpdates`

This capability states that the client will receive updates for any watched
content roots in the current project.

- **method:** `file/receivesTreeUpdates`
- **registerOptions:** `{ path: Path; }`

#### Enables

- [`file/event`](#fileevent)

#### Disables

None

#### Errors

[`capability/acquire`](#capabilityacquire):

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`FileNotFound`](#filenotfound) informs that path cannot be found.

[`capability/release`](#capabilityrelease):

- [`CapabilityNotAcquired`](#capabilitynotacquired) informs that requested
  capability is not acquired.

### `executionContext/canModify`

This capability states that the client has the ability to modify an execution
context, including modifying the execution stack, invalidating caches, or
destroying the context.

- **method:** `executionContext/canModify`
- **registerOptions:** `{ contextId: ContextId; }`

#### Enables

- [`executionContext/destroy`](#executioncontextdestroy)
- [`executionContext/recompute`](#executioncontextrecompute)
- [`executionContext/setCallSamples`](#executioncontextsetcallsamples)
- [`executionContext/interrupt`](#executioncontextinterrupt)
- [`executionContext/push`](#executioncontextpush)
- [`executionContext/pop`](#executioncontextpop)

(Visualization attach/detach/modify and update/failed notifications and the
one-shot `executeExpression` request were all moved off JSON-RPC to the vis
subdoc; see [Infrastructure-Ydoc](Infrastructure-Ydoc).)

#### Disables

None

### `executionContext/receivesUpdates`

This capability states that the client receives expression value updates from a
given execution context.

- **method:** `executionContext/receivesUpdates`
- **registerOptions:** `{ contextId: ContextId; }`

#### Enables

- [`executionContext/expressionUpdates`](#executioncontextexpressionupdates)
- [`executionContext/executionFailed`](#executioncontextexecutionfailed)
- [`executionContext/executionStatus`](#executioncontextexecutionstatus)
- [`executionContext/callSamples`](#executioncontextcallsamples)

#### Disables

None

### `search/receivesSuggestionsDatabaseUpdates`

This capability states that the client receives the search database updates for
a given execution context.

- **method:** `search/receivesSuggestionsDatabaseUpdates`
- **registerOptions:** `{}`

#### Enables

- [`search/suggestionsDatabaseUpdates`](#searchsuggestionsdatabaseupdates)

#### Disables

None

## File Management Operations

The language server also provides file operations to the IDE.

The headings `file/writeBinary`, `file/readBinary`, `file/writeBytes`,
`file/readBytes` and `file/checksumBytes` are not JSON-RPC methods. They name
binary-protocol commands (`WriteFileCommand`, `ReadFileCommand`,
`WriteBytesCommand`, `ReadBytesCommand` and `ChecksumBytesCommand`), sent on the
binary connection inside an `InboundMessage`. The schema is
[`binary_protocol.fbs`](https://github.com/jdunkerley/enso/blob/develop/engine/language-server/src/main/schema/binary_protocol.fbs).

### `file/write`

This requests that the file manager component write to a specified file with the
specified contents.

- **Type:** Request
- **Direction:** Client -> Server

This request is _explicitly_ allowed to write to files that do not exist, and
will create them under such circumstances. If a file is recorded as 'open' by
one of the clients, and another client attempts to write to that file, the write
must fail.

#### Parameters

```typescript
interface FileWriteParameters {
  path: Path;
  contents: FileContents<T>;
}
```

#### Result

```typescript
type FileWriteResult = null;
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`AccessDeniedError`](#accessdeniederror) to signal that a user doesn't have
  access to a resource.

### `file/read`

This requests that the file manager component reads the contents of a specified
file.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

If the file is recorded as open by the language server, then the result will
return the contents from the in-memory buffer rather than the file on disk.

#### Parameters

```typescript
interface FileReadParameters {
  path: Path;
}
```

#### Result

```typescript
interface FileReadResult {
  contents: FileContents<T>;
}
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`AccessDeniedError`](#accessdeniederror) to signal that a user doesn't have
  access to a resource.
- [`FileNotFound`](#filenotfound) informs that file cannot be found.

### `file/writeBinary`

This requests that the file manager component write to a specified file with the
binary contents.

- **Type:** Request
- **Connection:** Binary
- **Direction:** Client -> Server

This request is _explicitly_ allowed to write to files that do not exist, and
will create them under such circumstances. If a file is recorded as 'open' by
one of the clients, and another client attempts to write to that file, the write
must fail.

#### Parameters

```csharp
namespace org.enso.languageserver.protocol.binary;

// A command writing binary contents to a file.
table WriteFileCommand {
  // A path to a file.
  path: Path;
  // Binary contents.
  contents: [ubyte];
}

```

#### Result

```csharp
namespace org.enso.languageserver.protocol.binary;

// Indicates an operation has succeeded.
table Success {}
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`AccessDeniedError`](#accessdeniederror) to signal that a user doesn't have
  access to a resource.

### `file/readBinary`

This requests that the file manager component reads the binary contents of a
specified file.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Binary
- **Visibility:** Public

If the file is recorded as open by the language server, then the result will
return the contents from the in-memory buffer rather than the file on disk.

#### Parameters

```csharp
namespace org.enso.languageserver.protocol.binary;

// A command reading binary contents from a file.
table ReadFileCommand {
  // A path to a file.
  path: Path;
}
```

#### Result

```csharp
namespace org.enso.languageserver.protocol.binary;

// A reply for a ReadFileCommand.
table FileContentsReply {
  // Binary contents.
  contents: [ubyte];
}
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`AccessDeniedError`](#accessdeniederror) to signal that a user doesn't have
  access to a resource.
- [`FileNotFound`](#filenotfound) informs that file cannot be found.

### `file/writeBytes`

This requests that the file manager component writes a set of bytes to the
specified file at the specified offset.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Binary
- **Visibility:** Public

This method will create a file if no file is present at `path`.

- The `overwriteExisting` boolean should be set if `byteOffset` is less than the
  length of the file.
- The `byteOffset` property is zero-indexed. To append to the file you begin
  writing at index `file.length`.
- If `byteOffset` is less than the length of the file and `overwriteExisting` is
  set, it will truncate the file to length `byteOffset + bytes.length`.
- If `byteOffset > file.length`, the bytes in the range
  `[file.length, byteOffset)` will be filled with null bytes. Please note that,
  in this case, the checksum in the response will also be calculated on the null
  bytes.

#### Parameters

```csharp
namespace org.enso.languageserver.protocol.binary;

table WriteBytesCommand {
  // The file to write to.
  path: Path (required);
  // The byte offset in the file to write from.
  byte_offset: ulong;
  // Whether existing content should be overwritten.
  overwrite_existing: bool;
  // The file contents.
  bytes: [ubyte] (required);
}
```

#### Result

```csharp
namespace org.enso.languageserver.protocol.binary;

table WriteBytesReply {
  // The checksum of the written bytes.
  checksum: EnsoDigest (required);
}
```

Notes:

- The `checksum` is only of the `bytes` in the request as they were written to
  disk. This does _not_ include checksumming the entire file. For that, please
  see [`file/checksumBytes`](#filechecksumbytes).

#### Errors

- [`CannotOverwrite`](#cannotoverwrite) to signal that an overwrite would be
  necessary to perform the operation but that `overwriteExisting` is not set.
- [`NotFile`](#notfile) if the provided `segment.path` is not a file.

### `file/readBytes`

Asks the language server to read the specified number of bytes at the specified
offset in the file.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Binary
- **Visibility:** Public

It will attempt to read _as many as_ `segment.length` bytes, but does not
guarantee that the response will contain `segment.length` bytes (e.g. if
`segment.length` would require reading off the end of the file).

#### Parameters

```csharp
namespace org.enso.languageserver.protocol.binary;

table ReadBytesCommand {
  // The segment in a file to read bytes from.
  segment: FileSegment (required);
}
```

#### Result

```csharp
namespace org.enso.languageserver.protocol.binary;

table ReadBytesReply {
  // The checksum of the bytes in this response.
  checksum: EnsoDigest (required);
  // The requested file contents.
  bytes: [ubyte] (required);
}
```

Notes:

- The `checksum` is of the `bytes` as they have been read from disk.

#### Errors

- [`FileNotFound`](#filenotfound) if the file at `segment.path` does not exist.
- [`ReadOutOfBounds`](#readoutofbounds) if `segment.byteOffset` is not present
  in the file at `segment.path`.
- [`NotFile`](#notfile) if the provided `segment.path` is not a file.

### `file/create`

This request asks the file manager to create the specified file system object.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

This will fail if the specified object already exists.

#### Parameters

```typescript
interface FileCreateParameters {
  object: FileSystemObject;
}
```

#### Result

```typescript
type FileCreateResult = null;
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`AccessDeniedError`](#accessdeniederror) to signal that a user doesn't have
  access to a resource.

### `file/delete`

This request asks the file manager to delete the specified file system object.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface FileCreateParameters {
  path: Path;
}
```

#### Result

```typescript
type FileDeleteResult = null;
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`FileNotFound`](#filenotfound) informs that file cannot be found.
- [`FileExists`](#fileexists) informs that file already exists

### `file/copy`

This request asks the file manager to copy a specified filesystem object to
another location.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface FileCopyParameters {
  from: Path;
  to: Path;
}
```

#### Result

```typescript
type FileCopyResult = null;
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`FileNotFound`](#filenotfound) informs that file cannot be found.

### `file/move`

This request asks the file manager to move a specified filesystem object to
another location.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

The move should be specified by filesystem events, and such notifications should
inform the client that the currently edited file has been moved.

#### Parameters

```typescript
interface FileMoveParameters {
  from: Path;
  to: Path;
}
```

#### Result

```typescript
type FileMoveResult = null;
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`FileNotFound`](#filenotfound) informs that file cannot be found.
- [`FileExists`](#fileexists) informs that target file already exists.

### `file/exists`

This request asks the file manager to check whether a filesystem object exists
at the specified path.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface FileExistsParameters {
  path: Path;
}
```

#### Result

```typescript
interface FileExistsResult {
  exists: boolean;
}
```

#### Errors

- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.

### `file/tree`

This request asks the file manager component to generate and provide the
directory tree starting at a given path.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface FileTreeParameters {
  path: Path;
  depth?: number;
}
```

#### Result

```typescript
interface FileTreeResult {
  tree: DirectoryTree;
}
```

#### Errors

- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`FileNotFound`](#filenotfound) informs that requested path does not exist or
  provided depth argument is <= 0.
- [`NotDirectory`](#notdirectory) informs that requested path is not a
  directory.

### `file/list`

This request lists the contents of a given filesystem object. For a file it will
just return the file, while for a directory it will list the contents of the
directory.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface FileListParameters {
  path: Path;
}
```

#### Result

```typescript
interface FileListResult {
  paths: FileSystemObject[];
}
```

#### Errors

- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`FileNotFound`](#filenotfound) informs that requested path does not exist.
- [`NotDirectory`](#notdirectory) informs that requested path is not a
  directory.

### `file/info`

This request gets information about a specified filesystem object.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

This request should work for all kinds of filesystem object.

#### Parameters

```typescript
interface FileInfoParameters {
  path: Path;
}
```

#### Result

```typescript
interface FileInfoResult {
  attributes: FileAttributes;
}
```

#### Errors

- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`FileNotFound`](#filenotfound) informs that requested path does not exist.

### `file/checksum`

Requests that the language server provide the checksum of the provided file.
Only defined when the provided `path` is a file.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

It calculates the checksum of the entire file.

#### Parameters

```typescript
interface ChecksumRequest {
  /** The path to the file to get the checksum for. */
  path: Path;
}
```

#### Result

```typescript
interface ChecksumResponse {
  /** The checksum of the file at `path`. */
  checksum: SHA3_224;
}
```

#### Errors

- [`FileNotFound`](#filenotfound) if the file at `path` does not exist.
- [`NotFile`](#notfile) if the provided `path` does not point to a file.

### `file/checksumBytes`

Requests that the language server provides the checksum of the provided byte
range.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Binary
- **Visibility:** Public

#### Parameters

```csharp
namespace org.enso.languageserver.protocol.binary;

table ChecksumBytesCommand {
  // The segment in a file to checksum.
  segment : FileSegment (required);
}
```

#### Result

```csharp
namespace org.enso.languageserver.protocol.binary;

table ChecksumBytesReply {
  // The checksum of the requested bytes.
  checksum : EnsoDigest (required);
}
```

#### Errors

- [`FileNotFound`](#filenotfound) if the file at `segment.path` does not exist.
- [`ReadOutOfBounds`](#readoutofbounds) if `segment.byteOffset` is not present
  in the file at `segment.path`, or if `segment.length` does not fit within the
  file.
- [`NotFile`](#notfile) if the provided `segment.path` is not a file.

### `file/event`

This is a notification that is sent every time something under a watched content
root changes. It is used to ensure that the client's filesystem representation
stays in synchronisation with reality.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

Events should be sent from server to client for every event observed under one
of the (possibly multiple) content roots.

#### Notification

```typescript
interface FileEventNotification {
  path: Path;
  kind: FileEventKind;
  attributes?: FileAttributes;
}
```

### `file/rootAdded`

This is a notification sent to all clients to inform them that a content root
has been added.

At the beginning, a series of notifications is sent that lists all content roots
that are present at the current moment. This message may contain the same
content roots that were already present in the `session/initProtocolConnection`.
That is done, because there is no guarantee that no root has been added between
the init message and the time when notifications start being sent, and this
ensures that no content root is missed.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface FileRootAddedNotification {
  root: ContentRoot;
}
```

### `file/rootRemoved`

This is a notification sent to all clients other than the one performing the
removal of the content root in order to inform them of the removal of the root.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface FileRootRemovedNotification {
  /** The ID of the content root. */
  id: UUID;
}
```

## Text Editing Operations

The language server also has a set of text editing operations to ensure that it
stays in sync with the clients.

### `text/openFile`

This requests the language server to open the specified file.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

If no client has write lock on the opened file, the capability is granted to the
client that sent the `text/openFile` message.

#### Parameters

```typescript
interface TextOpenFileParameters {
  path: Path;
}
```

#### Result

```typescript
interface TextOpenFileResult {
  writeCapability?: CapabilityRegistration;
  content: string;
  currentVersion: SHA3_224;
}
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`AccessDeniedError`](#accessdeniederror) to signal that a user doesn't have
  access to a resource.
- [`FileNotFound`](#filenotfound) informs that file cannot be found.

### `text/openBuffer`

This requests the language server to open a specified in-memory buffer mapped to
the provided path. If the path exists, this command behaves the same as
[`text/openFile`](#textopenfile). If the path does not exist, the command
creates empty in-memory buffer for the provided path.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

If no client has write lock on the opened file, the capability is granted to the
client that sent the `text/openBuffer` message. The in-memory buffers can be
used to define hidden modules with visualization functions. In a nutshell, the
request behaves the same as [`text/openFile`](#textopenfile) but does not
require the file to exist.

#### Parameters

```typescript
interface TextOpenBufferParameters {
  path: Path;
}
```

#### Result

```typescript
interface TextOpenBufferResult {
  writeCapability?: CapabilityRegistration;
  content: string;
  currentVersion: SHA3_224;
}
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`AccessDeniedError`](#accessdeniederror) to signal that a user doesn't have
  access to a resource.

### `text/closeFile`

This requests the language server to close the specified file.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

Any pending changes to files will be saved before closing the file.

#### Parameters

```typescript
interface TextCloseFileParameters {
  path: Path;
}
```

#### Result

```typescript
type TextOpenFileResult = null;
```

#### Errors

- [`FileNotOpenedError`](#filenotopenederror) to signal that a file wasn't
  opened.

### `text/save`

This requests for the language server to save the specified file.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

The request may fail if the requesting client does not have permission to edit
that file, or if the client is requesting a save of an outdated version. Note
that language-server autosaves changes to the file, making this operation
obsolete.

#### Parameters

```typescript
interface TextSaveParameters {
  path: Path;
  currentVersion: SHA3 - 224;
}
```

#### Result

```typescript
type TextSaveResult = null;
```

#### Errors

- [`FileNotOpenedError`](#filenotopenederror) to signal that the file isn't
  open.
- [`InvalidVersionError`](#invalidversionerror) to signal that the version
  provided by the client doesn't match the version computed by the server.
- [`WriteDeniedError`](#writedeniederror) to signal that the client doesn't hold
  write lock for the buffer.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.
- [`ContentRootNotFoundError`](#contentrootnotfounderror) to signal that the
  requested content root cannot be found.
- [`AccessDeniedError`](#accessdeniederror) to signal that the user doesn't have
  access to a resource.

### `text/applyEdit`

This requests that the server apply a series of edits to the project. These
edits solely concern text files.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

This operation may fail if the requesting client does not have permission to
edit the resources for which edits are sent. This failure _may_ be partial, in
that some edits are applied and others are not.

#### Parameters

```typescript
interface TextApplyEditParameters {
  /** The file edit. */
  edit: FileEdit;

  /**
   * A flag indicating whether we should re-execute the program after applying
   * the edit. Default value is `true`, indicating the program should be
   * re-executed.
   */
  execute?: boolean;

  /**
   * An identifiers map associated with this file as an array of
   * index, length, uuid triples. The old id map format that was used in the
   * source file is also supported.
   */
  idMap?: [number, number, UUID][];
}
```

#### Result

```typescript
type TextApplyEditResult = null;
```

#### Errors

- [`FileNotOpenedError`](#filenotopenederror) to signal that the file isn't
  open.
- [`TextEditValidationError`](#texteditvalidationerror) to signal that
  validation has failed for a series of edits.
- [`InvalidVersionError`](#invalidversionerror) to signal that the version
  provided by the client doesn't match the version computed by the server.
- [`WriteDeniedError`](#writedeniederror) to signal that the client doesn't hold
  write lock for the buffer.

### `text/applyExpressionValue`

This requests to set an expression to a new value. For example, it can update a
literal value, like changing `98` to `99`, `true` to `false` or `"Hello"` to
`"World!"`. This method is a more specific version of
[`text/applyEdit`](#textapplyedit) and guarantees that the syntax tree is not
changed after applying the edit. This way the engine can perform a more
efficient value swap instead of reparsing and recompiling the whole module.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

This operation may fail if the requesting client does not have permission to
edit the resources for which edits are sent.

#### Parameters

```typescript
interface TextApplyExpressionValueParameters {
  /** The expression id to update. */
  expressionId: ExpressionId;
  /** The path to the file. */
  path: Path;
  /** The file edit containing the new expression value. */
  edit: TextEdit;
  /** The current version of the buffer. */
  oldVersion: SHA3_224;
  /** The version of the buffer after applying the edit. */
  newVersion: SHA3_224;
}
```

#### Result

```typescript
type TextApplyExpressionValueResult = null;
```

#### Errors

- [`FileNotOpenedError`](#filenotopenederror) to signal that the file isn't
  open.
- [`TextEditValidationError`](#texteditvalidationerror) to signal that
  validation has failed for this edit.
- [`InvalidVersionError`](#invalidversionerror) to signal that the version
  provided by the client doesn't match the version computed by the server.
- [`WriteDeniedError`](#writedeniederror) to signal that the client doesn't hold
  write lock for the buffer.

### `text/didChange`

This is a notification sent from the server to the clients to inform them of any
changes made to files that they have open.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

This notification must _only_ be sent for files that the client has open.

#### Notification

```typescript
interface TextDidChangeNotification {
  edits: FileEdit[];
}
```

### `text/autoSave`

This is a notification sent from the server to the clients to inform them of any
successful auto-save action.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

This notification must _only_ be sent for files that the client has open.

#### Notification

```typescript
interface TextAutoSaveNotification {
  path: Path;
}
```

### `text/fileModifiedOnDisk`

This is a notification sent from the server to the clients to inform them that
the file was modified on disk by an external editor.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface TextFileModifiedOnDiskNotification {
  path: Path;
}
```

## Workspace Operations

The language server also has a set of operations useful for managing the client
workspace.

### `workspace/projectInfo`

This request allows the IDE to request information about the currently open
project in situations where it does not have a project manager to connect to.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface WorkspaceProjectInfoParameters {}
```

#### Result

```typescript
interface WorkspaceProjectInfoResult {
  /** The name of the project. */
  projectName: string;
  /** The engine version on which the project is running. */
  engineVersion: string;
  /** The version of graal on which the project is running. */
  graalVersion: string;
}
```

#### Errors

- [`CannotDecode`](#cannotdecode) if the project configuration cannot be
  decoded.
- [`FileNotFound`](#filenotfound) if the project configuration cannot be found.

## Monitoring

The language server also has a heartbeat operation to monitor the Language
server. This API is private. The project manager does not send it: it checks the
server through the [HTTP endpoints](Language-Server-HTTP-Endpoints), and
`/_health/liveness` runs the same check as `heartbeat/ping`.

### `heartbeat/ping`

This request is sent from the supervisor process to the server to check the
health of the Language Server.

- **Type:** Request
- **Direction:** Supervisor -> Server
- **Connection:** Protocol
- **Visibility:** Private

#### Parameters

```typescript
interface HeartbeatPingParameters {}
```

#### Result

```typescript
type HeartbeatPingResult = null;
```

#### Errors

None

### `heartbeat/init`

This request is sent from a supervisor to check if the started language server
instance has finished initialization. A reply should only be sent when the main
module has been fully initialized.

- **Type:** Request
- **Direction:** Supervisor -> Server
- **Connection:** Protocol
- **Visibility:** Private

#### Parameters

```typescript
interface HeartbeatInitParameters {}
```

#### Result

```typescript
type HeartbeatInitResult = null;
```

#### Errors

None

## Refactoring

The language server also provides refactoring operations to restructure an
internal body of code.

### `refactoring/renameProject`

This request is sent from the project manager to the server to refactor project
name in an interpreter runtime.

The project manager sends it as an HTTP request,
[`POST /refactoring/renameProject`](Language-Server-HTTP-Endpoints#refactoringrenameproject),
whose body holds these parameters. Over JSON-RPC it is accepted even before the
session is initialised.

- **Type:** Request
- **Direction:** Project Manager -> Server
- **Connection:** Protocol
- **Visibility:** Private

#### Parameters

```typescript
interface RefactoringRenameProjectParameters {
  namespace: string;
  oldName: string;
  newName: string;
}
```

#### Result

```typescript
type RefactoringRenameProjectResult = null;
```

#### Errors

- [`ProjectRenameFailed`](#projectrenamefailed) to signal that the project
  rename operation has failed.

### `refactoring/renameSymbol`

Sent from the client to the server to rename a symbol in the program. The text
edits required to perform the refactoring will be returned as a
[`text/didChange`](#textdidchange) notification.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Supported refactorings

Refactoring supports only limited cases listed below.

##### Local definition

```rust
main =
    operator1 = 42
    ^^^^^^^^^
```

Expression id in the request should point to the left hand side symbol of the
assignment.

##### Module method

```rust
function1 x = x
^^^^^^^^^

main =
    operator1 = Main.function1 42
```

Expression id in the request should point to the symbol defining the function.

Current limitations of the method renaming are:

- Methods defined on types are not supported, i.e.
  ```rust
  Main.function1 x = x
  ```

#### Parameters

```typescript
interface RefactoringRenameSymbolParameters {
  /** The qualified module name. */
  module: string;
  /** The symbol to rename. */
  expressionId: ExpressionId;
  /** The new name of the symbol. If the provided name is not a valid Enso
   * identifier (contains unsupported symbols, spaces, etc.), it will be normalized.
   * The final name will be returned in the response. */
  newName: string;
}
```

#### Result

```typescript
interface RefactoringRenameSymbolResult {
  newName: string;
}
```

#### Errors

- [`ModuleNotFoundError`](#modulenotfounderror) to signal that the requested
  module cannot be found.
- [`ExpressionNotFoundError`](#expressionnotfounderror) to signal that the given
  expression cannot be found.
- [`FailedToApplyEdits`](#failedtoapplyedits) to signal that the refactoring
  operation was not able to apply generated edits.
- [`RefactoringNotSupported`](#refactoringnotsupported) to signal that the
  refactoring of the given expression is not supported.
- [`DefinitionAlreadyExists`](#definitionalreadyexists) to signal that the
  definition with the provided name already exists in scope.

### `refactoring/projectRenamed`

This is a notification sent from the server to the clients to inform them about
the new project name.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface RefactoringProjectRenamedNotification {
  /** Old normalized name of the project. */
  oldNormalizedName: string;
  /** New normalized name of the prject. */
  newNormalizedName: string;
  /** New display name of the project. */
  newName: string;
}
```

## Execution Management Operations

The execution management portion of the language server API deals with exposing
fine-grained control over program and expression execution to the clients of the
language server. This is incredibly important for enabling the high levels of
interactivity required by the IDE.

> **Visualization transport note.** The historically JSON-RPC-based
> visualization endpoints `executionContext/attachVisualization`,
> `detachVisualization`, `modifyVisualization`, `executeExpression`,
> `visualizationUpdate`, and `visualizationEvaluationFailed` have all been
> replaced by a dedicated Yjs subdoc synchronized through the ydoc-server.
> Clients write request slots into the subdoc and receive response bytes via
> CRDT sync; no JSON-RPC or FlatBuffers call is involved. See
> [Infrastructure-Ydoc](Infrastructure-Ydoc) for the new transport. The backing
> JSON-RPC handlers and the FlatBuffers `VisualizationUpdate` table have been
> deleted.

### Execution Management Example

Given the default project structure.

```text
├── package.yaml
└── src
    └── Main.enso
```

```bash
$ cat src/Main.enso

main =
    x = 6
    y = x.foo 5
    z = y + 5
    z

Number.foo = x ->
    y = self + 3
    z = y * x
    z

#### METADATA ####
[[{"index": {"value": 98}, "size": {"value": 5}}, "5fc0c11d-bd83-4ca3-b847-b8e362f7658c"],[{"index": {"value": 81}, "size": {"value": 8}}, "1cda3676-bd62-41f8-b6a1-a1e1b7c73d18"],[{"index": {"value": 42}, "size": {"value": 5}}, "899a11e5-4d2b-43dc-a867-2f2ef2d2ba62"],[{"index": {"value": 26}, "size": {"value": 7}}, "37f284d4-c593-4e65-a4be-4948fbd2adfb"],[{"index": {"value": 16}, "size": {"value": 1}}, "c553533e-a2b9-4305-9f12-b8fe7781f933"]]
[]
```

Notice extra newline in the beginning of the `Main.enso` file, it is important
for the precalculated metadata indexes.

### Create Execution Context

```json
{
  "jsonrpc": "2.0",
  "method": "executionContext/create",
  "id": 0,
  "params": null
}
```

Return capabilities together with a newly created `ContextId`.

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "contextId": "1eb5ad04-4094-4c1f-be54-e9d29ddf19a3",
    "canModify": {
      "method": "executionContext/canModify",
      "registerOptions": {
        "contextId": "1eb5ad04-4094-4c1f-be54-e9d29ddf19a3"
      }
    },
    "receivesUpdates": {
      "method": "executionContext/receivesUpdates",
      "registerOptions": {
        "contextId": "1eb5ad04-4094-4c1f-be54-e9d29ddf19a3"
      }
    }
  }
}
```

### Push Item

Entering the `main` method. First item on the stack should always be an
`ExplicitCall`.

```json
{
  "jsonrpc": "2.0",
  "method": "executionContext/push",
  "id": 0,
  "params": {
    "contextId": "1eb5ad04-4094-4c1f-be54-e9d29ddf19a3",
    "stackItem": {
      "type": "ExplicitCall",
      "methodPointer": {
        "file": {
          "rootId": "18f642a2-5f69-4fc8-add6-13bf199ca326",
          "segments": ["src", "Main.enso"]
        },
        "definedOnType": "Main",
        "name": "main"
      },
      "thisArgumentExpression": null,
      "positionalArgumentsExpressions": []
    }
  }
}
```

Returns successful reponse.

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": null
}
```

And a value update, result of the method `foo` call defined on type `Number`.

```json
{
  "jsonrpc": "2.0",
  "method": "executionContext/expressionValuesComputed",
  "params": {
    "contextId": "1eb5ad04-4094-4c1f-be54-e9d29ddf19a3",
    "updates": [
      {
        "id": "37f284d4-c593-4e65-a4be-4948fbd2adfb",
        "type": "Number",
        "shortValue": "45",
        "methodCall": {
          "file": {
            "rootId": "18f642a2-5f69-4fc8-add6-13bf199ca326",
            "segments": ["src", "Main.enso"]
          },
          "definedOnType": "Number",
          "name": "foo"
        }
      }
    ]
  }
}
```

We can go deeper and evaluate the method `foo` call by pushing the `LocalCall`
on the stack. In general, all consequent stack items should be `LocalCall`s.

```json
{
  "jsonrpc": "2.0",
  "method": "executionContext/push",
  "id": 0,
  "params": {
    "contextId": "1eb5ad04-4094-4c1f-be54-e9d29ddf19a3",
    "stackItem": {
      "type": "LocalCall",
      "expressionId": "37f284d4-c593-4e65-a4be-4948fbd2adfb"
    }
  }
}
```

Returns successful response.

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": null
}
```

And update of some value inside the function `foo`.

```json
{
  "jsonrpc": "2.0",
  "method": "executionContext/expressionValuesComputed",
  "params": {
    "contextId": "1eb5ad04-4094-4c1f-be54-e9d29ddf19a3",
    "updates": [
      {
        "id": "1cda3676-bd62-41f8-b6a1-a1e1b7c73d18",
        "type": "Number",
        "shortValue": "9",
        "methodCall": null
      }
    ]
  }
}
```

### Pop Item

```json
{
  "jsonrpc": "2.0",
  "method": "executionContext/pop",
  "id": 0,
  "params": {
    "contextId": "1eb5ad04-4094-4c1f-be54-e9d29ddf19a3"
  }
}
```

Popping one item will return us into the `main` method. Second call will clear
the stack. Subsequent pop calls will result in an error indicating that the
stack is empty.

### `executionContext/create`

Sent from the client to the server to create a new execution context. Return
capabilities [`executionContext/canModify`](#executioncontextcanmodify) and
[`executionContext/receivesUpdates`](#executioncontextreceivesupdates). The
command takes optional `contextId` parameter with the id to create. The command
is idempotent and returns success if the context with provided id already
exists.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ExecutionContextCreateParameters {
  contextId?: ContextId;
}
```

#### Result

```typescript
interface ExecutionContextCreateResult {
  contextId: ContextId;
  canModify: CapabilityRegistration;
  receivesUpdates: CapabilityRegistration;
}
```

#### Errors

None

### `executionContext/destroy`

Sent from the client to the server destroy an execution context and free its
resources.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ExecutionContextDestroyParameters {
  contextId: ContextId;
}
```

#### Result

```typescript
type ExecutionContextDestroyResult = null;
```

#### Errors

- [`AccessDeniedError`](#accessdeniederror) when the user does not hold the
  `executionContext/canModify` capability for this context.
- [`ContextNotFoundError`](#contextnotfounderror) when context can not be found
  by provided id.

### `executionContext/push`

Sent from the client to the server execute item and move the execution context
to a new location deeper down the stack. If a stack item becomes invalid because
of a text edit (e.g. the root function of the view was removed), it will stop
executing. If the function reappears, execution should resume as normal.

**Push does not run anything by default.** Unless `execute` is `true`, the
server only pushes the stack frame and compiles; it schedules no execution
(see [`PushHandler`](https://github.com/jdunkerley/enso/blob/develop/engine/language-server/src/main/scala/org/enso/languageserver/requesthandler/executioncontext/PushHandler.scala)
and [`PushContextCmd`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-instrument-common/src/main/scala/org/enso/interpreter/instrument/command/PushContextCmd.scala)).
A client that pushes and then waits for
[`executionContext/executionComplete`](#executioncontextexecutioncomplete)
will wait forever unless it also sends `execute: true`, sends
[`executionContext/recompute`](#executioncontextrecompute), or attaches a
visualisation (which starts an execution, see
[`AttachVisualizationCmd`](https://github.com/jdunkerley/enso/blob/develop/engine/runtime-instrument-common/src/main/scala/org/enso/interpreter/instrument/command/AttachVisualizationCmd.scala)),
or an edit triggers a recompute. This is the designed behaviour; the IDE always
attaches, so it is unaffected.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ExecutionContextPushParameters {
  contextId: ContextId;
  stackItem: StackItem;
  /** Whether to execute the context after the push. Defaults to `false`. */
  execute?: boolean;
}
```

#### Result

```typescript
type ExecutionContextPushResult = null;
```

#### Errors

- [`AccessDeniedError`](#accessdeniederror) when the user does not hold the
  `executionContext/canModify` capability for this context.
- [`StackItemNotFoundError`](#stackitemnotfounderror) when the request stack
  item could not be found.
- [`InvalidStackItemError`](#invalidstackitemerror) when pushing `LocalCall` on
  top of the empty stack, or pushing `ExplicitCall` on top of non-empty stack.

### `executionContext/pop`

Sent from the client to the server move the execution context up the stack,
corresponding to the client clicking out of the current breadcrumb.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ExecutionContextPopParameters {
  contextId: ContextId;
}
```

#### Result

```typescript
type ExecutionContextPopResult = null;
```

#### Errors

- [`AccessDeniedError`](#accessdeniederror) when the user does not hold the
  `executionContext/canModify` capability for this context.
- [`EmptyStackError`](#emptystackerror) when the user tries to pop an empty
  stack.

### `executionContext/recompute`

Sent from the client to the server to force recomputation of current position.
May include a list of expressions for which caches should be invalidated.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ExecutionContextRecomputeParameters {
  /** The execution context identifier. */
  contextId: ContextId;

  /** The expressions that will be invalidated before the execution.
   *
   *  Only the provided expression ids are invalidated excluding the dependencies.
   */
  invalidatedExpressions?: "all" | ExpressionId[];

  /** The execution environment that will be used in the execution. */
  executionEnvironment?: ExecutionEnvironment;

  /** The execution configurations for particular expressions.
   *
   *  The provided expressions will be invalidated from the cache with the
   *  dependencies. The result of the execution will stay in the cache until the
   *  cache is invalidated by editing the node or other means.
   */
  expressionConfigs?: ExpressionConfig[];
}
```

#### Result

```typescript
type ExecutionContextRecomputeResult = null;
```

#### Errors

- [`AccessDeniedError`](#accessdeniederror) when the user does not hold the
  `executionContext/canModify` capability for this context.
- [`EmptyStackError`](#emptystackerror) when the user tries to recompute an
  empty stack.

### `executionContext/setCallSamples`

Sent from the client to the server to replace the whole set of selected calls
of an execution context (function frames). A call is one execution of a
lambda's body. A selection names the lambda by the lambda expression's own id;
for a curried chain (`index-> item-> body`) that is the outermost lambda's id.
After this, every run of the context that reaches its end sends
[`executionContext/callSamples`](#executioncontextcallsamples) with one entry per
selection, before its `executionComplete` or `executionFailed`. The exception is
a run interrupted by [`executionContext/interrupt`](#executioncontextinterrupt)
or aborted by a later request: it sends no `callSamples` (or has already sent
them, if the interrupt lands after), and the client sends
[`executionContext/recompute`](#executioncontextrecompute) to get an answer.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

The set replaces the previous set in full; `[]` clears every selection. The
server applies the requests in the order they arrive on the connection: it
stamps each one on arrival, and a set that arrived before the one in force is
dropped, whatever order the requests are then processed in. It does not retry a
request on its own: a client whose request fails sends the whole set again.
When sets overlap (a set arrives while a run of the previous one is still
going), the last set received wins: it is the one in force, and the runs that
start with it echo its revision. A run that started with an earlier set still
answers that set, with the earlier revision. A set equal in content to the one
in force updates the revision and runs nothing; the next run answers under the
new revision (replaying the kept entries with their `snapshot` when the hosts
are cached). A selection that is
added, or whose call changes, starts a run of the context (when its stack is not
empty); removing selections starts none. The selections are a parameter of the
context: they stay while the stack changes, while the code is edited, and when a
run does not find their lambda.

`revision` is a number the client picks for the set; the server does not
interpret it, and echoes it in the call samples of every run that starts with
this set. A client must not use the same revision for two different sets.
Sending the same request again (a retry) does no harm.

Which id to send: the id of the lambda expression itself, the lambda that starts
at its first parameter. For a curried chain (`index-> item-> body`) that is the
outermost lambda's id.

| Code                                      | Send the id of                         |
| ----------------------------------------- | -------------------------------------- |
| `prices.map item-> item * rate`           | `item-> item * rate`                   |
| `prices.map item->` + block body          | the lambda, `item->` to the body's end |
| `prices.map (item-> item * rate)`         | `item-> item * rate` (inside the `()`) |
| `prices.fold 0 (acc-> item-> acc + item)` | the outer `acc-> …` (curried chain)    |
| `prices.map_with_index index-> item-> …`  | the outer `index-> …`                  |
| `f = item-> …` then `prices.map f`        | `item-> …` on the binding's right side |

Only the lambdas written in the function the context runs (the top of its
stack) are sampled; any other selection is reported as `notFound`.

Support: the result of
[`session/initProtocolConnection`](#sessioninitprotocolconnection) lists
`callSamples` in `features`. An older server answers this request with
JSON-RPC error `-32601` (method not found).

#### Parameters

```typescript
interface ExecutionContextSetCallSamplesParameters {
  /** The execution context identifier. */
  contextId: ContextId;

  /** The client's number for this set, echoed in the call samples. */
  revision: number;

  /** The selected calls, at most one per lambda. */
  selections: CallSampleSelection[];
}

interface CallSampleSelection {
  /** The lambda expression's own id (the outermost lambda of a curried chain). */
  expressionId: ExpressionId;

  /** The selected call, from 1. */
  call: number;
}
```

#### Result

```typescript
type ExecutionContextSetCallSamplesResult = null;
```

#### Errors

- [`ContextNotFoundError`](#contextnotfounderror) when the context does not
  exist.
- [`InvalidCallSampleError`](#invalidcallsampleerror) when a call is below 1 or
  a lambda is selected twice. The whole request is refused and the selections
  in force stay as they were.
- [`AccessDeniedError`](#accessdeniederror) when the user does not hold the
  `executionContext/canModify` capability for this context.

### `executionContext/interrupt`

Sent from the client to the server to interrupt the program execution in the
provided execution context.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ExecutionContextInterruptParameters {
  contextId: ContextId;
}
```

#### Result

```typescript
type ExecutionContextInterruptResult = null;
```

#### Errors

- [`AccessDeniedError`](#accessdeniederror) when the user does not hold the
  `executionContext/canModify` capability for this context.

### `executionContext/setExecutionEnvironment`

Sent from the client to the server to set the execution context environment.
After setting the environment, the runtime interrupts the current execution,
clears the caches, and schedules execution of the context.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ExecutionContextSetExecutionEnvironmentParameters {
  contextId: ContextId;
  executionEnvironment: ExecutionEnvironment;
}
```

#### Result

```typescript
type ExecutionContextSetExecutionEnvironmentResult = null;
```

#### Errors

- [`AccessDeniedError`](#accessdeniederror) when the user does not hold the
  `executionContext/canModify` capability for this context.

### `executionContext/getComponentGroups`

Sent from the client to the server to get the list of component groups available
in runtime.

#### Deprecated

The request is deprecated in favor of
[`runtime/getComponentGroups`](#runtimegetcomponentgroups).

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ExecutionContextGetComponentGroupsParameters {
  contextId: ContextId;
}
```

#### Result

```typescript
interface ExecutionContextGetComponentGroupsResult {
  componentGroups: LibraryComponentGroup[];
}
```

#### Errors

- [`AccessDeniedError`](#accessdeniederror) when context with the provided id
  does not exist.

### `executionContext/expressionUpdates`

Sent from the server to the client to inform about new information for certain
expressions becoming available.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface ExecutionContextExpressionUpdatesNotification {
  contextId: ContextId;
  updates: ExpressionUpdate[];
}
```

### `executionContext/executionFailed`

Sent from the server to the client to inform about a failure when attempting to
execute a context.

The [`executionContext/executionStatus`](#executioncontextexecutionstatus)
notifies about potential problems in the code found by compiler which did not
prevent the execution from completing successfully. This message signals about
the non-critical errors during runtime, or critical failures in the logic or the
implementation. A critical failure can be a compiler crash, an attempt to
execute an empty stack, an error location a method or a module when issuing a
[`executionContext/push`](#executioncontextpush) command.

`executionContext/executionFailed` and
[`executionContext/executionComplete`](#executioncontextexecutioncomplete)
messages are mutually exclusive, indicating a failed or a successful execution,
respectively.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface ExecutionContextExecutionFailedNotification {
  /** The identifier of the execution context. */
  contextId: ContextId;
  /** The details of the failed execution. */
  result: ExecutionResult;
}
```

### `executionContext/executionComplete`

Sent from the server to the client to inform about the successful execution of a
context.

`executionContext/executionFailed` and
[`executionContext/executionComplete`](#executioncontextexecutioncomplete)
messages are mutually exclusive, indicating a failed or a successful execution,
respectively.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface ExecutionContextExecutionFailedNotification {
  /** The identifier of the execution context. */
  contextId: ContextId;
}
```

### `executionContext/callSamples`

Sent from the server to the client after every run of an execution context with
selected calls (see
[`executionContext/setCallSamples`](#executioncontextsetcallsamples)) that
reaches its end: it completes, a panic leaves the function it runs, or it fails
before it reaches that function (a failure in a frame lower on the stack, or an
empty stack), in which case every entry is `notEvaluated`. It holds one entry
per selection of the set the run started with, and comes before that run's
[`executionContext/executionComplete`](#executioncontextexecutioncomplete) or
[`executionContext/executionFailed`](#executioncontextexecutionfailed). So for a
context with selections, every `executionComplete` of a run that was not
interrupted by [`executionContext/interrupt`](#executioncontextinterrupt) is
preceded by a `callSamples` with that run's revision. A run interrupted that way
still ends with `executionComplete` but sends no `callSamples`, and a run
aborted by a later request sends nothing; after either, the selection stays
pending until the next run answers it. Nothing starts that run by itself: after
an interrupt the client sends
[`executionContext/recompute`](#executioncontextrecompute), or changes the set,
to get an answer (sending a set equal in content to the one in force runs
nothing). An interrupt can also land after a run has sent its `callSamples` and
before its `executionComplete`: the entry stands, and the body visualization
outcomes it had not delivered yet arrive with the next run that sends that
entry.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

The statuses:

- `sampled`: call `requestedCall` ran. `values` holds one item per identified
  expression of the lambda's own body that completed in that call, in the item
  shape of
  [`executionContext/expressionUpdates`](#executioncontextexpressionupdates);
  `unavailable` holds every other expression of the body, with a reason:
  `notExecuted` (it did not complete in that call: a branch not taken, a
  suspended value forced after the call, a call that ended earlier) or
  `tailCall` (it left the body by a tail call that the engine's loop finished,
  so its value was not observed). Every body expression that can have a value
  is in exactly one of the two (the names that bindings define are in
  neither). The bodies of lambdas written inside the lambda are not part of it:
  they belong to those lambdas' own selections. Visualizations of body
  expressions are served from the sample only. The few body nodes the server
  observes as on any run (an `if` branch, a lambda bound to a name) still appear
  in `expressionUpdates` as without a selection.
- `notReached`: the lambda ran `totalCalls` times, fewer than `requestedCall`
  (possibly none: an empty input). The server does not pick another call; the
  client decides.
- `notEvaluated`: the run did not evaluate the lambda expression (its host did
  not create it, the host did not run, or the sampled call of an enclosing
  selected lambda did not create it).
- `notFound`: the function the context runs has no lambda with this id (the id
  is unknown, is not a lambda, belongs to another function, or was removed by an
  edit). The selection is kept.

`snapshot` is a number the server assigns per context; it changes only when the
entry's contents are new. A run that takes every host of the lambda from the
cache sends the stored entry again with the same `snapshot`, and a client may
skip it; when only some hosts are cached, or the lambda is called from a line
that is not a binding (the function's last line, `IO.println (xs.map f)`), the
run evaluates them all again, so the counts are always whole.

Which wins, `callSamples` or `expressionUpdates`: for an id listed in an
entry's `values` or `unavailable`, the entry is the authority on that id for
the selected call, and it wins over `expressionUpdates`. `expressionUpdates`
are batched and may arrive after the `callSamples` or even after the
`executionComplete` of the same run; a client must not let such a late update
overwrite what the entry says about a body expression.

What a selection changes: never what one evaluation of the program computes,
its stack or its warnings. A selection or a step does run the lambda's hosts
again (with whatever effects they have, as any recompute does), and the sampled
values are described after the program has run (which can run a value's
`to_display_text`).

How calls are counted: a call is one execution of the lambda's body, counted
across every place that calls the lambda, in the order they run. A selected
lambda written inside another selected lambda is counted only within the outer
lambda's sampled call (including the tail call that may end it, until the
program's next expression outside the selected lambdas completes). Calls made by
visualization code are not counted. A call that ends in a tail call counts as
not failed even if what the tail call runs fails, and each re-entry of a lambda
that tail-calls itself is one call.

A visualization of a body expression is evaluated from the sampled call's value
(no run), and only after the client has the entry answering the selection. When
the entry answering the selection has no value for the expression (it is in
`unavailable`, or the entry is `notReached` or `notEvaluated`), the
visualization stays attached and is sent a visualization evaluation failure
(`VisualizationEvaluationFailed`, through the visualization transport of
[Infrastructure-Ydoc](Infrastructure-Ydoc)) with a message saying why, both
when it is attached and each time a later entry has no value for it; a later
entry with a value is sent to it as usual. Only the
run whose entries the server keeps evaluates body visualizations: a run whose
set was replaced while it ran sends its `callSamples` but no visualization
updates. A visualization result for a body expression always belongs to the
stored entry for the current selection and to the visualization's latest
configuration: a result computed for an entry that has been replaced in the
meantime, or for a configuration that a modify has replaced, is dropped, and
every visualization of a body expression that can be set up (also one attached
while a run was going) receives exactly one outcome per entry and
configuration, its value or `VisualizationEvaluationFailed`; a modify is a new
configuration. A visualization whose own set-up fails (a missing module, an
expression that does not compile) is answered as on an ordinary node. After an
edit that is executed, an entry of code changed since is not served to a newly
attached visualization; a run answers the selection again (an edit sent with
`execute: false` invalidates nothing yet, as for ordinary nodes). The outcomes
travel through the visualization transport of
[Infrastructure-Ydoc](Infrastructure-Ydoc). Visualization outcomes carry
no revision, so a client uses a new visualization id for each selection and
revision it attaches for, and may ignore outcomes for ids it has detached;
within one revision a visualization id cannot tell two snapshots of an entry
apart. An
`InFrame` one-shot visualization of a body expression fails with
`VisualizationEvaluationFailed`.

#### Parameters

```typescript
interface ExecutionContextCallSamplesNotification {
  /** The execution context identifier. */
  contextId: ContextId;

  /** The revision of the selections the run started with. */
  revision: number;

  /** One entry per selection. */
  samples: CallSample[];
}

interface CallSample {
  /** The id of the lambda expression. */
  expressionId: ExpressionId;

  /** The selected call this entry answers. */
  requestedCall: number;

  status: "sampled" | "notReached" | "notEvaluated" | "notFound";

  /** Changes only when the entry's contents are new. */
  snapshot: number;

  /** How many times the lambda's body ran. */
  totalCalls: number;

  /** How many of those calls returned a dataflow error or were left by a
   *  panic. */
  failedCalls: number;

  /** The number of the first failed call; absent when none failed. */
  firstFailedCall?: number;

  /** Only when the status is `sampled`. */
  values?: ExpressionUpdate[];

  /** Only when the status is `sampled`. */
  unavailable?: UnavailableValue[];
}

interface UnavailableValue {
  expressionId: ExpressionId;
  reason: "notExecuted" | "tailCall";
}
```

### `executionContext/executionStatus`

Sent from the server to the client to inform about a status of execution.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface ExecutionContextExecutionStatusNotification {
  /** The identifier of the execution context. */
  contextId: ContextId;
  /** The list of encountered problems. */
  diagnostics: Diagnostic[];
}
```

## Search Operations

Search operations allow requesting for the autocomplete suggestions and search
for the documentation. Search operations return links to the items in the
Suggestions Database instead of returning full entries. Suggestions Database is
a key-value storage with [`SuggestionEntry`](#suggestionentry) values.

### Suggestions Database Example

The following code snippet shows examples of the database entries.

```ruby
type MyType a b

type Maybe
    Nothing
    Just a

    is_just = case self of
        Just _  -> True
        Nothing -> False

foo x =
    10 - x

Number.baz x =
    self + x * 10

main =
    x = foo 42
    y = x.baz x
    IO.println y
```

#### MyType

```typescript
<Constructor>{
  name: "MyType",
  arguments: [],
  returnType: "MyType",
};
```

#### Maybe.Nothing

```typescript
<Constructor>{
  name: "Nothing",
  arguments: [],
  returnType: "Maybe",
};
```

#### Maybe.Just

```typescript
<Constructor>{
  name: "Just",
  arguments: [
    {
      name: "a",
      type: "Any",
      isSuspended: false,
      hasDefault: false,
    },
  ],
  returnType: "Maybe",
};
```

#### Maybe.is_just

```typescript
<Method>{
  name: "is_just",
  arguments: [],
  selfType: "Maybe",
  returnType: "Bool",
};
```

#### foo

```typescript
<Function>{
  name: "foo",
  arguments: [
    {
      name: "x",
      type: "Number",
      isSuspended: false,
      hasDefault: false,
    },
  ],
  returnType: "Bool",
};
```

#### Number.baz

```typescript
<Method>{
  name: "baz",
  arguments: [
    {
      name: "x",
      type: "Number",
      isSuspended: false,
      hasDefault: false,
    },
  ],
  selfType: "Number",
  returnType: "Number",
};
```

#### Local x

```typescript
<Local>{
  name: "x",
  returnType: "Number",
};
```

#### Local y

```typescript
<Local>{
  name: "y",
  returnType: "Number",
};
```

### `search/getSuggestionsDatabase`

Sent from client to the server to receive the full suggestions database.

#### Deprecated

The request always returns empty `entries` field with the correct
`currentVersion`. The suggestions are sent during the initial project
compilation as a part of
[`search/suggestionsDatabaseUpdates`](#searchsuggestionsdatabaseupdates)
notification.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface SearchGetSuggestionsDatabaseParameters {}
```

#### Result

```typescript
interface SearchGetSuggestionsDatabaseResult {
  /** The list of suggestions database entries. */
  entries: SuggestionsDatabaseEntry[];
  /** The version of the received suggestions database. */
  currentVersion: number;
}
```

#### Errors

- [`SuggestionsDatabaseError`](#suggestionsdatabaseerror) an error accessing the
  suggestions database
- [`ProjectNotFoundError`](#projectnotfounderror) project is not found in the
  root directory

### `search/invalidateSuggestionsDatabase`

Sent from client to the server to clean the suggestions database resetting the
version.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface SearchInvalidateSuggestionsDatabaseParameters {}
```

#### Result

```typescript
type SearchInvalidateSuggestionsDatabase = null;
```

#### Errors

- [`SuggestionsDatabaseError`](#suggestionsdatabaseerror) an error accessing the
  suggestions database

### `search/getSuggestionsDatabaseVersion`

Sent from client to the server to receive the current version of the suggestions
database.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface SearchGetSuggestionsDatabaseVersionParameters {}
```

#### Result

```typescript
interface SearchGetSuggestionsDatabaseVersionResult {
  /** The version of the suggestions database. */
  currentVersion: number;
}
```

#### Errors

- [`SuggestionsDatabaseError`](#suggestionsdatabaseerror) an error accessing the
  suggestions database
- [`ProjectNotFoundError`](#projectnotfounderror) project is not found in the
  root directory

### `search/suggestionsDatabaseUpdates`

Sent from server to the client to inform about the change in the suggestions
database.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface SearchSuggestionsDatabaseUpdatesNotification {
  updates: SuggestionsDatabaseUpdate[];
  currentVersion: number;
}
```

#### Library catalogues

Each time the database is filled (after `search/getSuggestionsDatabase` and
`search/invalidateSuggestionsDatabase`), once the first execution has completed
or failed (or after a timeout, if none does), the server sends one notification
adding the catalogue entries (`fromCatalogue: true`) of every installed library
the project resolves that is not loaded and has a valid `catalogue.json` (its
`format` known, its `sourceHash` matching the library's sources). When such a
library loads, one notification removes its catalogue entries and adds its real
ones. Clients apply each notification as one batch.

### `search/completion`

Sent from client to the server to receive the autocomplete suggestion.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface SearchCompletionParameters {
  /** The edited file. */
  file: Path;
  /** The cursor position. */
  position: Position;
  /** Filter by methods with the provided self type. */
  selfType?: string;
  /** Filter by the return type. */
  returnType?: string;
  /** Filter by the suggestion types. */
  tags?: SuggestionEntryType[];
  /** Filter by `static` attribute of method suggestions. */
  isStatic?: boolean;
}
```

#### Result

The identifiers in `results` are guaranteed to be ordered by the specificity of
the type match.

```typescript
interface SearchCompletionResult {
  results: SuggestionId[];
  currentVersion: number;
}
```

#### Errors

- [`SuggestionsDatabaseError`](#suggestionsdatabaseerror) an error accessing the
  suggestions database
- [`ProjectNotFoundError`](#projectnotfounderror) project is not found in the
  root directory
- [`ModuleNameNotResolvedError`](#modulenamenotresolvederror) the module name
  cannot be extracted from the provided file path parameter
- [`SuggestionNotFoundError`](#suggestionnotfounderror) the requested suggestion
  was not found in the suggestions database

## Input/Output Operations

The input/output portion of the language server API deals with redirecting
stdin/stdout/stderr of Enso programs to the clients of the language server. This
is incredibly important for enabling the high levels of interactivity required
by Enso Studio.

### `io/redirectStandardOutput`

This message allows a client to redirect the standard output of Enso programs.
Once the standard output is redirected, the Language server will notify the
client about new output data by emitting `io/standardOutputAppended` messages.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface IORedirectStandardOutputParameters {}
```

#### Result

```typescript
type IORedirectStandardOutput = null;
```

#### Errors

None

### `io/suppressStandardOutput`

This message allows a client to suppress the redirection of the standard output.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface IOSuppressStandardOutputParameters {}
```

#### Result

```typescript
type IOSuppressStandardOutputResult = null;
```

#### Errors

None

### `io/standardOutputAppended`

Sent from the server to the client to inform that new output data are available
for the standard output.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface IOStandardOutputAppendedNotification {
  output: string;
}
```

### `io/redirectStandardError`

This message allows a client to redirect the standard error of Enso programs.
Once the standard error is redirected, the Language server will notify the
client about new output data by emitting `io/standardErrorAppended` messages.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface IORedirectStandardErrorParameters {}
```

#### Result

```typescript
type IORedirectStandardError = null;
```

#### Errors

None

### `io/suppressStandardError`

This message allows a client to suppress the redirection of the standard error.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface IOSuppressStandardErrorParameters {}
```

#### Result

```typescript
type IOSuppressStandardErrorResult = null;
```

#### Errors

None

### `io/standardErrorAppended`

Sent from the server to the client to inform that new output data are available
for the standard error.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface IOStandardErrorAppendedNotification {
  output: string;
}
```

### `io/feedStandardInput`

This message allows a client to feed the standard input of Enso programs.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface IOFeedStandardInputParameters {
  input: string;
  isLineTerminated: boolean;
}
```

#### Result

```typescript
type IOFeedStandardInputResult = null;
```

#### Errors

None

### `io/waitingForStandardInput`

Sent from the server to the client to inform that an Enso program is suspended
by `IO.readln`. This message is used to notify a client that she should feed the
standard input.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
type IOWaitingForStandardInputNotification = null;
```

## Library-Related Operations

The library-related operations provide the Language Server with capabilities to
check and modify project's edition settings, list editions published in a given
edition, create local library projects which can be imported in the currently
opened project and publish them.

### `editions/listAvailable`

Lists editions available on the system.

Moreover, if `update` is set to `true`, it will download any new editions from
the repositories and include them in the result as well.

> Currently, if `update` was `true` but some downloads failed, the endpoint will
> still return a success, just containing the editions that were already
> available. In the future it should emit warnings using proper notification
> channels.

#### Parameters

```typescript
interface EditionsListAvailableParameters {
  update: boolean;
}
```

#### Result

```typescript
interface EditionsListAvailableResult {
  editionNames: string[];
}
```

### `editions/resolve`

Resolves settings implied by the edition.

> Currently, it only resolves the engine version, as only it is needed, but
> other settings may be added if necessary.

#### Parameters

```typescript
interface EditionsResolveParameters {
  edition: EditionReference;
}
```

#### Result

```typescript
interface EditionsResolveResult {
  engineVersion: string;
}
```

#### Errors

- [`EditionNotFoundError`](#editionnotfounderror) indicates that the requested
  edition, or some edition referenced in the ancestors of the edition being
  resolved, could not be found.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `editions/getProjectSettings`

Returns the currently set edition-related settings of the project.

Currently, it only returns the parent edition and local library preference. Once
more advanced edition settings are to be supported in the IDE, this endpoint
will be extended.

#### Parameters

```typescript
interface EditionsGetProjectSettingsParameters {}
```

#### Result

```typescript
interface EditionsGetProjectSettingsResult {
  parentEdition?: string;
  preferLocalLibraries: boolean;
}
```

The `parentEdition` may be missing if it is not set. It is possible to manually
edit the `package.yaml` and generate a valid edition config that does not
specify a parent edition.

### `editions/setParentEdition`

Sets the parent edition of the project to a specific edition.

This change may even change the version of the engine associated with the
project, so for the changes to take effect, the language server may need to be
restarted. The endpoint only modifies the `package.yaml` file, which is
preloaded in the Language Server, so it is IDE's responsibility to re-open the
project.

It returns an optional field `needsRestart` which specifies whether the Language
Server needs to be restarted for the change to take effect. If the field is
missing, it should be treated as set to `false`. In the current version it is
always set to `true`.

#### Parameters

```typescript
interface EditionsSetParentEditionParameters {
  newEditionName: string;
}
```

#### Result

```typescript
interface EditionsSetParentEditionResult {
  needsRestart?: boolean;
}
```

#### Errors

- [`EditionNotFoundError`](#editionnotfounderror) indicates that the requested
  edition could not be found.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `editions/checkSwitch`

Says whether switching the project's parent edition, to the given edition or by
default to the one the engine bundles, would let the project load the libraries
that failed to load ([`library/listLoadFailures`](#librarylistloadfailures)),
and `Standard.Base`, without downloading anything. It checks the edition that
[`editions/setParentEdition`](#editionssetparentedition) would write: the
project's own edition with only its parent replaced, so the project's own
`libraries` overrides are kept. A library counts as resolved when it is cached
or bundled at the version that edition selects, or, for a project that prefers
local libraries, local. Nothing is written. The IDE offers the switch only when
`resolves` is `true`.

#### Parameters

```typescript
interface EditionsCheckSwitchParameters {
  /** The edition to switch to; the engine's bundled edition if absent. */
  edition?: string;
}
```

#### Result

```typescript
interface EditionsCheckSwitchResult {
  /** The project's parent edition now, if it names one. */
  current: string | null;
  target: string;
  /** Every library checked loads without a download. */
  resolves: boolean;
  /** The checked libraries whose version the switch changes. */
  changes: { library: string; from: string | null; to: string }[];
  /** The checked libraries that would still not load. */
  stillMissing: string[];
}
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  error, such as an unreadable `package.yaml`.

### `editions/setProjectLocalLibrariesPreference`

Sets the `prefer-local-libraries` setting of the project, which specifies if
libraries from `ENSO_HOME/libraries` should take precedence over the ones
defined in the edition.

> This may change which libraries should be loaded in the project. In the future
> it may be possible that this reload could happen dynamically, however
> currently, the language server needs to be restarted (in the same way as for
> `editions/setParentEdition`) for the changes to take effect.

It returns an optional field `needsRestart` which specifies whether the Language
Server needs to be restarted for the change to take effect. If the field is
missing, it should be treated as set to `false`. In the current version it is
always set to `true`.

#### Parameters

```typescript
interface EditionsSetProjectLocalLibrariesPreferenceParameters {
  preferLocalLibraries: boolean;
}
```

#### Result

```typescript
interface EditionsSetProjectLocalLibrariesPreferenceResult {
  needsRestart?: boolean;
}
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `editions/listDefinedLibraries`

Lists all libraries defined in an edition (or all of its parents).

This can be used to display which libraries can be downloaded / added to the
project.

This does not include local libraries not defined explicitly in the project's
edition, even if they can be resolved as per `prefer-local-libraries` setting.
To get local libraries that are not directly referenced in the edition, use
[`library/listLocal`](#librarylistlocal) instead.

#### Parameters

```typescript
interface EditionsListDefinedLibrariesParameters {
  edition: EditionReference;
}
```

#### Result

```typescript
interface EditionsListDefinedLibrariesResult {
  availableLibraries: LibraryEntry[];
}
```

#### Errors

- [`EditionNotFoundError`](#editionnotfounderror) indicates that the requested
  edition, or an edition referenced in one of its parents, could not be found.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `editions/listDefinedComponents`

Lists all the component groups defined in an edition.

#### Parameters

```typescript
interface EditionsListDefinedComponentsParameters {
  edition: EditionReference;
}
```

#### Result

```typescript
interface EditionsListDefinedComponentsResult {
  availableComponents: LibraryComponentGroup[];
}
```

#### Errors

- [`EditionNotFoundError`](#editionnotfounderror) indicates that the requested
  edition, or an edition referenced in one of its parents, could not be found.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `library/listLocal`

Lists all local libraries available in the system.

#### Parameters

```typescript
interface LibraryListLocalParameters {}
```

#### Result

```typescript
interface LibraryListLocalResult {
  localLibraries: LibraryEntry[];
}
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `library/listPublicTypes`

Lists the types the current project's installed libraries declare in their
`package.yaml` (`public-types:`, see
[Distribution-Packaging](Distribution-Packaging#other-fields)). A library is
installed when the project can resolve it without a download: an edition
library that is cached or bundled, or a local library when the project prefers
local libraries ([Installed Libraries](Libraries-Editions#installed-libraries)).
The IDE uses the list to add an import for a type whose library the project does
not import yet. Libraries are listed in name order, each library's types in the
order it declares them; nothing is loaded or compiled.

#### Parameters

```typescript
interface LibraryListPublicTypesParameters {}
```

#### Result

```typescript
interface LibraryListPublicTypesResult {
  publicTypes: LibraryPublicType[];
}

interface LibraryPublicType {
  /** The type's name, as its library's `Main.enso` exports it. */
  name: string;
  /** The library's qualified name, e.g. `Standard.DuckDB`. */
  library: string;
}
```

If the project's edition cannot be resolved (its edition file is not
installed), the types are listed from the default edition, which is the one the
runtime then runs the project on. [`library/listLoadFailures`](#librarylistloadfailures)
reports that case.

#### Errors

- [`EditionNotFoundError`](#editionnotfounderror) to signal that the default
  edition, or an edition referenced in one of its parents, could not be found.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `library/loadFailed`

Sent to every client when the runtime could not load a library that the
project imports (only imports: a module looked up by name, such as a
visualization's, is not reported). The import itself becomes a compile error as
before.

A failed download, and a library the edition does not define (unless the
project prefers local libraries), are remembered: later imports of the library
fail with the same error without trying again, so a library that cannot be
downloaded is not downloaded again for every import. They are tried again only
after the project is reopened. A missing local library, or one that could not
be loaded from disk, is tried again by the next import, so one created or
repaired while the project is open loads without a reopen. Each library is
reported once per failure; it is reported again only if a later attempt fails
differently.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface LibraryLoadFailedNotification {
  /** The library's qualified name, e.g. `Standard.Table`. */
  library: string;
  /** The version the edition selected, or `null` if it did not get that far. */
  version: string | null;
  /** Why it failed. */
  kind: "NotInEdition" | "DownloadFailed" | "LocalMissing" | "LoadingError";
  /** A description of the failure, for the user. */
  message: string;
}
```

- `NotInEdition`: the project's edition does not define the library.
- `DownloadFailed`: the library is neither in the cache nor bundled, and
  downloading it failed.
- `LocalMissing`: the edition asks for the local copy, and there is none.
- `LoadingError`: the library was found but could not be loaded.

### `library/listLoadFailures`

Lists what [`library/loadFailed`](#libraryloadfailed) has reported so far, for
a client that connects after the notifications were sent, in the order they
were reported. Before them comes one more entry if the project's edition cannot
be resolved: the runtime and the language server then run the project on the
default edition (the edition the engine bundles), and the entry has the kind
`EditionNotFound`, no `library`, and the project's edition name as `version`.

A failure can reach a client both as a notification and in this listing (one
that arrives while the listing is answered): clients de-duplicate by `library`,
keeping the latest. The listing keeps the latest failure of each library, and
does not drop one whose library later loaded.

#### Parameters

```typescript
interface LibraryListLoadFailuresParameters {}
```

#### Result

```typescript
interface LibraryListLoadFailuresResult {
  failures: LibraryLoadFailure[];
}

interface LibraryLoadFailure {
  /** The library's qualified name; `null` for `EditionNotFound`. */
  library: string | null;
  /** The selected version, or the edition's name for `EditionNotFound`. */
  version: string | null;
  kind:
    | "NotInEdition"
    | "DownloadFailed"
    | "LocalMissing"
    | "LoadingError"
    | "EditionNotFound";
  message: string;
}
```

#### Errors

- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  error.

### `library/create`

Creates a new project package, but placed not in the projects directory, but in
the local libraries directory, so that other projects (including the current
one) that can resolve local libraries will be able to import it.

The created library package inherits all edition settings from the current
project.

The endpoint just returns an empty message at success. Once this operation
finishes, the IDE can add the import `import <namespace>.<name>` to the open
file which will import the newly created library (the IDE must also ensure that
`prefer-local-libraries` is set to `true` or otherwise, it must add a proper
override to its own edition file to see this local library). Once the import is
added, the library will be loaded and its content root will be sent in a
[`file/rootAdded`](#filerootadded) notification.

#### Parameters

```typescript
interface LibraryCreateParameters {
  namespace: string;
  name: string;
  authors: Contact[];
  maintainers: Contact[];
  license: string;
}
```

#### Result

```typescript
type LibraryCreateResult = null;
```

#### Errors

- [`InvalidLibraryName`](#invalidlibraryname) to signal that the selected
  library name is not valid.
- [`LibraryAlreadyExists`](#libraryalreadyexists) to signal that a library with
  the given namespace and name already exists.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `library/getMetadata`

Gets metadata associated with a specific library version.

If the version is `LocalLibraryVersion`, it will try to read the manifest file
of the local library and return an empty result if the manifest does not exist.

If the version is `PublishedLibraryVersion`, it will fetch the manifest from the
library repository. A cached manifest may also be used, if it is available.

All returned fields are optional, as they may be missing.

#### Parameters

```typescript
interface LibraryGetMetadataParameters {
  namespace: string;
  name: string;
  version: LibraryVersion;
}
```

#### Results

```typescript
interface LibraryGetMetadataResult {
  description?: string;
  tagLine?: string;
}
```

#### Errors

- [`LocalLibraryNotFound`](#locallibrarynotfound) to signal that a local library
  with the given name does not exist on the local libraries path.
- [`InvalidSemverVersion`](#invalidsemverversion) to signal that the provided
  version string is not a valid semver version.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `library/setMetadata`

Sets metadata associated with a local library that will be used for publishing.

All metadata fields are optional. If a field is not set in the parameters, it
will be removed from the metadata (if it was present before).

#### Parameters

```typescript
interface LibrarySetMetadataParameters {
  namespace: string;
  name: string;
  description?: string;
  tagLine?: string;
}
```

#### Results

```typescript
type LibrarySetMetadataResult = null;
```

#### Errors

- [`LocalLibraryNotFound`](#locallibrarynotfound) to signal that a local library
  with the given name does not exist on the local libraries path.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `library/getPackage`

Gets the package config associated with a specific library version.

If the version is `LocalLibraryVersion`, it will try to read the package file of
the local library and return an empty result if the manifest does not exist.

If the version is `PublishedLibraryVersion`, it will fetch the package config
from the library repository. A cached package config may also be used, if it is
available.

All returned fields are optional, as they may be missing.

#### Parameters

```typescript
interface LibraryGetPackageParameters {
  namespace: string;
  name: string;
  version: LibraryVersion;
}
```

#### Results

```typescript
interface LibraryGetPackageResult {
  license?: string;
  componentGroups?: LibraryComponentGroups;
}
```

#### Errors

- [`LocalLibraryNotFound`](#locallibrarynotfound) to signal that a local library
  with the given name does not exist on the local libraries path.
- [`InvalidSemverVersion`](#invalidsemverversion) to signal that the provided
  version string is not a valid semver version.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `library/publish`

Publishes a library located in the local libraries directory to the main Enso
library repository.

If `bumpVersionAfterPublish` is set to true, after publishing the library, its
version is bumped automatically, so that future publications will not clash
versions. This is a temporary solution and in the longer-term it should be
replaced with separate settings allowing to arbitrarily modify the library
version from the IDE.

The `uploadUrl` is the URL of the library repository that accepts library
uploads.

The metadata for publishing the library can be set with
[`library/setMetadata`](#librarysetmetadata). If it was not set, the publish
operation will still proceed, but that metadata will be missing.

#### Parameters

```typescript
interface LibraryPublishParameters {
  namespace: string;
  name: string;
  authToken: string;
  uploadUrl: string;
  bumpVersionAfterPublish?: boolean;
}
```

#### Result

```typescript
type LibraryPublishResult = null;
```

#### Errors

- [`LocalLibraryNotFound`](#locallibrarynotfound) to signal that a local library
  with the given name does not exist on the local libraries path.
- [`LibraryPublishError`](#librarypublisherror) to signal that the server did
  not accept to publish the library (for example because a library with the same
  version already exists).
- [`LibraryRepositoryAuthenticationError`](#libraryrepositoryauthenticationerror)
  to signal an authentication failure.
- [`LibraryUploadError`](#libraryuploaderror) to signal that the upload
  operation has failed, for network-related reasons.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

### `library/preinstall`

Ensures that the requested library and all of its (transitive) dependencies, at
versions as resolved by the current project's edition, are downloaded.

Once this operation completes, the library import can be added to the project
and it is guaranteed that (unless there were unexpected changes to the system,
like files being manually deleted) no further downloads will be needed, so that
the import should load quickly.

This can be used by the IDE to predownload the library that is about to be added
to a project, to avoid freezing the compiler for the time the dependencies are
being downloaded.

While this operation is in progress, multiple series of
[`task/*` notifications](#task-progress-notifications) may be sent, indicating
progress of particular components being downloaded and installed.

#### Parameters

```typescript
interface LibraryPreinstallParameters {
  namespace: string;
  name: string;
}
```

#### Result

```typescript
type LibraryPreinstallResult = null;
```

#### Errors

- [`LibraryNotResolved`](#librarynotresolved) to signal that the requested
  library or one of its dependencies could not be resolved.
- [`DependencyDiscoveryError`](#dependencydiscoveryerror) to signal that
  dependencies of the library could not be established.
- [`LibraryDownloadError`](#librarydownloaderror) to signal that the download
  operation has failed, for network-related reasons, or because the library was
  missing in the repository. The error includes the name and version of the
  library that failed to download - as when preinstalling a specific library the
  failure may be tied not to that library itself but also one of its
  dependencies.
- [`FileSystemError`](#filesystemerror) to signal a generic, unrecoverable
  file-system error.

## Runtime Operations

### `runtime/getComponentGroups`

Sent from the client to the server to get the list of component groups available
in runtime.

The engine is started with an empty list of libraries loaded. It means that the
request should be sent after the first
[`executionContext/executionComplete`](#executioncontextexecutioncomplete)
notification indicating that all the libraries are loaded, and the component
group list is populated. If the request is sent before the first notification,
the response may be empty or not contain all available components.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface RuntimeGetComponentGroupsParameters {}
```

#### Result

```typescript
interface RuntimeGetComponentGroupsResult {
  componentGroups: LibraryComponentGroup[];
}
```

#### Errors

None

## Profiling Operations

### `profiling/start`

Sent from the client to the server to initiate gathering the profiling data.
This command should be followed by the [`profiling/stop`](#profilingstop)
request to store the gathered data. After the profiling is started, subsequent
`profiling/start` commands will do nothing.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ProfilingStartParameters {
  /** Also take a memory snapshot when the profiling is stopped. */
  memorySnapshot?: boolean;
}
```

#### Result

```typescript
interface ProfilingStartResult {}
```

#### Errors

None

### `profiling/stop`

Sent from the client to the server to finish gathering the profiling data. The
collected data is stored in the `ENSO_DATA_DIRECTORY/profiling` directory. After
the profiling is stopped, subsequent `profiling/stop` commands will do nothing.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ProfilingStopParameters {}
```

#### Result

```typescript
interface ProfilingStopResult {}
```

#### Errors

None

### `profiling/snapshot`

Sent from the client to the server to take a memory snapshot (a heap dump) of
the language server's JVM. The snapshot is stored as an `.hprof` file in the
`ENSO_DATA_DIRECTORY/profiling` directory. It does not need a running
[`profiling/start`](#profilingstart) session.

- **Type:** Request
- **Direction:** Client -> Server
- **Connection:** Protocol
- **Visibility:** Public

#### Parameters

```typescript
interface ProfilingSnapshotParameters {}
```

#### Result

```typescript
interface ProfilingSnapshotResult {}
```

#### Errors

None

## Task Progress Notifications

The server reports the progress of long-running operations in the runtime, such
as downloading and installing libraries during
[`library/preinstall`](#librarypreinstall), with these notifications. Each task
sends one `task/started`, any number of `task/progress-update`, and one
`task/finished`, all with the same `taskId`. They are defined in
`lib/scala/task-progress-notifications`.

### `task/started`

Sent from the server to the client when a task starts.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface TaskStartedNotification {
  taskId: UUID;
  /** The operation the task belongs to. */
  relatedOperation: string;
  /** The unit of `total` and `done`. */
  unit: "Bytes" | "Other";
  /** The total amount of work, if known. */
  total?: number;
}
```

### `task/progress-update`

Sent from the server to the client when a task makes progress.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface TaskProgressUpdateNotification {
  taskId: UUID;
  message?: string;
  /** The amount of work done so far, in the unit given at the start. */
  done: number;
}
```

### `task/finished`

Sent from the server to the client when a task finishes.

- **Type:** Notification
- **Direction:** Server -> Client
- **Connection:** Protocol
- **Visibility:** Public

#### Notification

```typescript
interface TaskFinishedNotification {
  taskId: UUID;
  message?: string;
  success: boolean;
}
```

## Errors

The language server component also has its own set of errors. This section is
not a complete specification and will be updated as new errors are added.

Besides the required `code` and `message` fields, the errors may have a `data`
field which can store additional error-specific payload.

### `Error`

An error container for the binary connection that contains a code, message and
payload.

```csharp
namespace org.enso.languageserver.protocol.binary;

table Error {
  // A unique error code identifying error type.
  code: int;
  // An error message.
  message: string (required);
  // Additional payloads for the error.
  data : ErrorPayload;
}

union ErrorPayload {
  ...
}
```

Note:

- The union `ErrorPayload` will be extended with additional payloads as
  necessary.
- All textual-protocol errors can be represented using this structure.

### `AccessDeniedError`

It signals that a user doesn't have access to a resource.

```typescript
"error" : {
  "code" : 100,
  "message" : "Access denied"
}
```

### `FileSystemError`

This error signals generic file system errors.

```typescript
"error" : {
  "code" : 1000,
  "message" : string
}
```

### `ContentRootNotFoundError`

The error informs that the requested content root cannot be found.

```typescript
"error" : {
  "code" : 1001,
  "message" : "Content root not found"
}
```

### `FileNotFound`

It signals that requested file doesn't exist.

```typescript
"error" : {
  "code" : 1003,
  "message" : "File not found"
}
```

### `FileExists`

It signals that file already exists.

```typescript
"error" : {
  "code" : 1004,
  "message" : "File already exists"
}
```

### `OperationTimeoutError`

It signals that IO operation timed out.

```typescript
"error" : {
  "code" : 1005,
  "message" : "IO operation timeout"
}
```

### `NotDirectory`

It signals that provided path is not a directory.

```typescript
"error" : {
  "code" : 1006,
  "message" : "Path is not a directory"
}
```

### `NotFile`

It signals that the provided path is not a file.

```typescript
"error" : {
  "code" : 1007,
  "message" : "Path is not a file"
}
```

### `CannotOverwrite`

Signals that a streaming file write cannot overwrite a portion of the requested
file.

```typescript
"error" : {
  "code" : 1008,
  "message" : "Cannot overwrite the file without `overwriteExisting` set"
}
```

### `ReadOutOfBounds`

Signals that the requested file read was out of bounds for the file's size.

```typescript
"error" : {
  "code" : 1009
  "message" : "Read is out of bounds for the file"
  "payload" : {
    "fileLength" : 0
  }
}
```

### `CannotDecode`

Signals that the project configuration cannot be decoded.

```typescript
"error" : {
  "code" : 1010
  "message" : "Cannot decode the project configuration"
}
```

```csharp
namespace org.enso.languageserver.protocol.binary;

table ReadOutOfBoundsError {
  // The actual length of the file.
  fileLength : ulong (required);
}
```

### `StackItemNotFoundError`

It signals that provided stack item was not found.

```typescript
"error" : {
  "code" : 2001,
  "message" : "Stack item not found"
}

```

### `ContextNotFoundError`

It signals that provided context was not found.

```typescript
"error" : {
  "code" : 2002,
  "message" : "Context not found"
}
```

### `EmptyStackError`

It signals that stack is empty.

```typescript
"error" : {
  "code" : 2003,
  "message" : "Stack is empty"
}
```

### `InvalidStackItemError`

It signals that stack is invalid in this context.

```typescript
"error" : {
  "code" : 2004,
  "message" : "Invalid stack item"
}
```

### `ModuleNotFoundError`

It signals that the given module cannot be found.

```typescript
"error" : {
  "code" : 2005,
  "message" : "Module not found [Foo.Bar.Baz]"
}
```

### `InvalidCallSampleError`

It signals that
[`executionContext/setCallSamples`](#executioncontextsetcallsamples) selects a
call below 1 (calls are numbered from 1) or selects a lambda twice. The whole
request is refused.

```typescript
"error" : {
  "code" : 2008,
  "message" : "Invalid call sample: call 0 is below 1"
}
```

### `FileNotOpenedError`

Signals that a file wasn't opened.

```typescript
"error" : {
  "code" : 3001,
  "message" : "File not opened"
}
```

### `TextEditValidationError`

Signals that validation has failed for a series of edits.

```typescript
"error" : {
  "code" : 3002,
  "message" : "The start position is after the end position"
}
```

### `InvalidVersionError`

Signals that version provided by a client doesn't match to the version computed
by the server.

```typescript
"error" : {
  "code" : 3003,
  "message" : "Invalid version [client version: ade2967cab172183d1a67ea40cb8e92e23218764bc9934c3795fcea5, server version: 7602967cab172183d1a67ea40cb8e92e23218764bc9934c3795fcea5]"
}
```

### `WriteDeniedError`

Signals that the client doesn't hold write lock to the buffer.

```typescript
"error" : {
  "code" : 3004,
  "message" : "Write denied"
}
```

### `CapabilityNotAcquired`

Signals that requested capability is not acquired.

```typescript
"error" : {
  "code" : 5001,
  "message" : "Capability not acquired"
}
```

### `SessionNotInitialisedError`

Signals that the request cannot be proccessed, because the session is not
initialized.

```typescript
"error" : {
  "code" : 6001,
  "message" : "Session not initialised"
}
```

### `SessionAlreadyInitialisedError`

Signals that the session is already initialized.

```typescript
"error" : {
  "code" : 6002,
  "message" : "Session already initialised"
}
```

### `ResourcesInitializationError`

Signals about an error in the Language Server initialization process.

```typescript
"error" : {
  "code" : 6003,
  "message" : "Failed to initialize the Language Server resources"
}
```

### `SuggestionsDatabaseError`

Signals about an error accessing the suggestions database.

```typescript
"error" : {
  "code" : 7001,
  "message" : "Suggestions database error"
}
```

### `ProjectNotFoundError`

Signals that the project could not be found in the root directory.

```typescript
"error" : {
  "code" : 7002,
  "message" : "Project not found in the root directory"
}
```

### `ModuleNameNotResolvedError`

Signals that the module name could not be resolved for the given file.

```typescript
"error" : {
  "code" : 7003,
  "message" : "Module name can't be resolved for the given file"
}
```

### `SuggestionNotFoundError`

Signals that the requested suggestion could not be found.

```typescript
"error" : {
  "code" : 7004,
  "message" : "Requested suggestion was not found"
}
```

### `EditionNotFoundError`

Signals that an edition could not be found.

Its payload includes the name of the edition that could not be found.

```typescript
"error" : {
  "code" : 8001,
  "message" : "Edition [<name>] could not be found.",
  "payload" : {
    "editionName": "<name>"
  }
}
```

### `LibraryAlreadyExists`

Signals that a local library with the specified namespace and name combination
already exists, so it cannot be created again.

```typescript
"error" : {
  "code" : 8002,
  "message" : "Library [<namespace>.<name>] already exists."
}
```

### `LibraryRepositoryAuthenticationError`

Signals that authentication to the library repository was declined.

```typescript
"error" : {
  "code" : 8003,
  "message" : "Authentication failed: [message]"
}
```

### `LibraryPublishError`

Signals that a request to the library repository failed.

```typescript
"error" : {
  "code" : 8004,
  "message" : "Could not publish the library: [message]"
}
```

### `LibraryUploadError`

Signals that uploading the library failed for network-related reasons.

```typescript
"error" : {
  "code" : 8005,
  "message" : "Could not upload the library: [message]"
}
```

### `LibraryDownloadError`

Signals that downloading the library failed for network-related reasons or that
it was not available in the repository.

```typescript
"error" : {
  "code" : 8006,
  "message" : "Could not download the library: [message]",
  "payload" : {
    "namespace" : "<namespace>",
    "name" : "<name>",
    "version": "<version>"
  }
}
```

### `LocalLibraryNotFound`

Signals that a local library with the specified namespace and name combination
was not found on the local libraries path.

```typescript
"error" : {
  "code" : 8007,
  "message" : "Local library [<namespace>.<name>] has not been found."
}
```

### `LibraryNotResolved`

Signals that a library could not be resolved - it was not defined in the edition
and the settings did not allow to resolve local libraries or it did not exist
there either.

```typescript
"error" : {
  "code" : 8008,
  "message" : "Could not resolve [<namespace>.<name>].",
  "payload" : {
    "namespace" : "<namespace>",
    "name" : "<name>"
  }
}
```

### `InvalidLibraryName`

Signals that the chosen library name is invalid.

It contains a suggestion of a similar name that is valid.

For example for `FooBar` it will suggest `Foo_Bar`.

```typescript
"error" : {
  "code" : 8009,
  "message" : "[<name>] is not a valid name: <reason>.",
  "payload" : {
    "suggestedName" : "<fixed-name>"
  }
}
```

### `DependencyDiscoveryError`

Signals that the library preinstall endpoint could not properly find
dependencies of the requested library.

```typescript
"error" : {
  "code" : 8010,
  "message" : "Error occurred while discovering dependencies: <reason>."
}
```

### `InvalidSemverVersion`

Signals that the provided version string is not a valid semver version. The
message contains the invalid version in the payload.

```typescript
"error" : {
  "code" : 8011,
  "message" : "[<invalid-version>] is not a valid semver version.",
  "payload" : {
    "version" : "<invalid-version>"
  }
}
```

### `ExpressionNotFoundError`

Signals that the expression cannot be found by the provided id.

```typescript
"error" : {
  "code" : 9001,
  "message" : "Expression not found by id [<expression-id>]"
}
```

### `FailedToApplyEdits`

Signals that the refactoring operation was not able to apply generated edits.

```typescript
"error" : {
  "code" : 9002,
  "message" : "Failed to apply edits to module [<module-name>]"
}
```

### `RefactoringNotSupported`

Signals that the refactoring of the given expression is not supported.

```typescript
"error" : {
  "code" : 9003,
  "message" : "Refactoring not supported for expression [<expression-id>]"
}
```

### `ProjectRenameFailed`

Signals that the project rename failed.

```typescript
"error" : {
  "code" : 9004,
  "message" : "Project rename failed [<oldName>, <newName>]"
}
```

### `DefinitionAlreadyExists`

Signals that the definition with the provided name already exists in the scope.

```typescript
"error" : {
  "code" : 9005,
  "message" : "Definition [<name>] already exists"
}
```
