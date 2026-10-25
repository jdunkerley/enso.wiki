# Builtin Base Methods

While we strive to implement most of the Enso standard library in Enso itself,
it is necessary for certain methods, particularly ones involving operations out
of reach for the standard language semantics, or primitive system calls, to be
implemented in Java.

To facilitate this process, we have created an annotation-based DSL for easier
generation of such methods' boilerplate. The annotations and their processors
live in
[`lib/java/interpreter-dsl`](https://github.com/jdunkerley/enso/tree/develop/lib/java/interpreter-dsl/src/main/java/org/enso/interpreter/dsl).

## DSL Overview

The Enso Base DSL exposes certain annotations that allow to generate boilerplate
transforming standard Truffle nodes into a shape that can easily be exported to
the Base library. This DSL facilitates automatic parsing and typechecking of
method arguments and wrapping the node in an actual `Function` object.

On the Enso side, a method is bound to its builtin by using
`@Builtin_Method "Type.name"` as its body, for example
`throw payload -> Error = @Builtin_Method "Error.throw"`.

## `@BuiltinMethod` Annotation

The `@BuiltinMethod` annotation is applied to a Truffle `Node` subclass that
should be treated as a builtin method. It takes the following arguments:

1. `type` **String** the name of the type the method will be registered on.
2. `name` **String** the method name.
3. `description` **String** a summary of the method's behavior, for
   documentation purposes. Optional.
4. `aliases` **String** a comma-separated list of other names to register the
   same method under (each as `type.alias`). Optional.
5. `inlineable` **boolean** whether the builtin may be inlined into its caller,
   sharing the caller's `VirtualFrame`. Optional: when it is not given, it is
   `false` if `execute` takes a `VirtualFrame` and `true` otherwise.

The annotation will generate a subclass of `BuiltinRootNode` in the same package
as the declaring node, with a name basing on the declaring node's name. The name
of the generated node is the name of the original node, with the `Node` suffix
stripped and the `MethodGen` suffix appended. E.g. `AndOperatorNode` will
generate a `AndOperatorMethodGen` root node.

## Structural Requirements

The DSL places certain structural requirements on the declaring node.

1. **Construction:** The node must be constructible using either a
   paremeterless, static `build` method or a parameterless constructor. If a
   suitable `build` method is defined, it will be preferred over the
   constructor.
2. **Execution:** The node must declare a single, accessible (i.e. at least
   package-private), non-void method named `execute`.

## `Execute` Method Semantics

The `execute` method defined by the declaring node has the following semantics.

1. Arguments. The method may take any number of arguments. The arguments have
   following semantics:
   1. Any `VirtualFrame` argument will be passed the current execution frame.
   2. Any `CallerInfo` argument will be passed the current `CallerInfo` and mark
      the method as requiring the caller info at runtime.
   3. Any `Node` argument will be passed the declaring node itself.
   4. All other arguments are treated as positional arguments to the method.
      According to the language specification, any method takes a `self`
      argument first. If the first positional argument is declared, it must be
      called `self`; if `execute` declares no `self` argument, the DSL adds one,
      unused, in the first position.
   5. The positional arguments can be of any typed specified by the runtime type
      system (see `org.enso.interpreter.runtime.type.Types`) or `Object`.
      Annotations change how an argument is passed:
      - `@Suspend` marks the argument as suspended in the generated function
        header; declare it as `Object`. An argument typed as `Thunk` is a
        compile error.
      - `@AcceptsError` lets the argument receive a `DataflowError` instead of
        the method short-circuiting on it. An argument typed as `DataflowError`
        accepts errors without the annotation.
      - `@AcceptsWarning` passes a value with warnings as it is, without
        stripping them.

## Generated Node

The DSL generates a single root node per annotated class. This node handles
reading the arguments from the execution frame and typechecking them, before
delegating to the declaring node.

The generated node also defines a static `makeFunction(EnsoLanguage)` method,
wrapping the node in a runtime function object. When the method is inlineable,
the generated class also implements `InlineableNode.Root`, whose
`createInlineableNode()` lets a call site run the builtin directly in the
caller's frame instead of through a `DirectCallNode`.
