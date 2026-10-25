# Errors

> **Status:** out of date. Much of this page is stale, and it is being
> rewritten.

Due to its hybrid nature, Enso supports two main exception systems that help
users to deal with errors at runtime in the language.

## Asynchronous Exceptions

## Broken Values

There is a special [dynamic dispatch](Types-Dynamic-Dispatch) for `Error`
values. A dataflow error dispatch first checks if it may call a method on
`Error` type.

## Warnings

> [!WARNING] 
> TODO
>
> - Values in Enso may have warnings attached

There is a special [dynamic dispatch](Types-Dynamic-Dispatch) for _values
with warnings_. Before we pass the dispatch to the underlying value, we check if
warning has a method 'overridden' - this is used for `remove_warnings`, etc.
