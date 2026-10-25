# Macro Resolution

In the parser, a macro is a piece of syntax made of keywords and the code
between them, such as `if ... then ... else ...`. The macro resolver finds
these in the token stream and turns each into a `Tree`, before operator
precedence runs. Every macro is built in: they are defined in Rust in
[`lib/rust/parser/src/macros/built_in.rs`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/src/macros/built_in.rs),
and there is no way to define one in Enso.

For the pipeline around the resolver, see
[Parser-Architecture](Parser-Architecture). For what each construct means,
see [Syntax-Reference](Syntax-Reference).

## The built-in macros

`built_in::all()` registers two sets. Expression macros start anywhere a token
can. Statement macros start only at the beginning of a line or a block.

| Macro                                       | Set        | Tree it builds              |
| ------------------------------------------- | ---------- | --------------------------- |
| `if a then b`, `if a then b else c`         | expression | `MultiSegmentApp`           |
| `else c` without an `if`                    | expression | `MultiSegmentApp`           |
| `case a of` and its branches                | expression | `CaseOf`                    |
| `\ args -> body`                            | expression | `Lambda`                    |
| `[ a, b ]`                                  | expression | `Array`                     |
| `{ a, b }`                                  | expression | `Tuple`                     |
| `` `expr` `` (a splice in text)             | expression | `TextLiteral` with a splice |
| `SKIP a`, `FREEZE a`                        | expression | `MultiSegmentApp`           |
| `import`, `from ... import`, `polyglot ...` | statement  | `Import`                    |
| `export`, `from ... export`                 | statement  | `Export`                    |

The import and export forms take optional `as`, `all` and `hiding` segments;
each combination is a separate definition. The parser accepts any language
after `polyglot`, and the engine rejects anything but `java` (`TreeToIr`).

Not everything that looks like a keyword is a macro. Parentheses are handled
by the resolver directly, as groups. The bare `x -> y` lambda is the `->`
operator. `type` and `foreign` are recognised by the statement parser
(`src/syntax/statement/`) and `private` by the lexer.

## Defining a macro

A macro is a `Definition` (`src/macros.rs`): a list of segments and a body
function. Each segment is a header, the literal token text that starts it, and
a `Pattern` for the items that follow. The `macro_definition!` macro writes
one compactly. This is the full `if` definition:

```rust
pub fn if_then_else<'s>() -> Definition<'s> {
    crate::macro_definition! {
    ("if", everything(), "then", everything(), "else", or(block(), many(not_block()))) if_body}
}
```

The body has the signature
`fn(NonEmptyVec<MatchedSegment>, &mut ExpressionParser) -> Tree`. It receives
each segment's header token and matched items, parses the items with the
expression parser it is given, and builds the tree. Without a body,
`macro_definition!` builds a `MultiSegmentApp`, one segment per header.

Patterns are in `src/macros/pattern.rs`:

| Pattern                         | Matches                                   |
| ------------------------------- | ----------------------------------------- |
| `everything()`                  | all remaining items, including none       |
| `nothing()`                     | no items                                  |
| `identifier()`                  | one identifier                            |
| `block()`                       | one indented block                        |
| `not_block()`                   | one item that is not a block              |
| `or(a, b)`, `a \| b`            | `a`, or else `b`                          |
| `seq(a, b)`, `a >> b`           | `a` then `b`                              |
| `many(a)`                       | `a` zero or more times                    |
| `expected(msg, a)`              | what `a` matches, marked as error `msg`   |
| `a % msg`                       | `a`, or else anything, marked as an error |
| `named(label, a)`, `a / label`  | `a`, under a label                        |

A segment's pattern matters most in the last segment. `]` uses `nothing()`,
so whatever follows the closing bracket goes back to the enclosing
expression. The `else` pattern above takes either a block or the rest of the
line.

## How resolution works

The resolver is `src/macros/resolver.rs`. It receives tokens one at a time
from the lexer and keeps stacks of open blocks, open parenthesised groups,
partly matched macros, their segments, and the items in each segment.

1. **Starting a macro.** Macros are keyed by the header of their first
   segment, in a `SegmentMap`. If a token's text is a first header in the
   current context, a new partly matched macro is pushed, holding the headers
   that could come next. `if` and `if ... else` share the key `if`, so after
   `if` the next possible header is `then`, and after `then` it is `else`.
2. **Continuing it.** A token whose text is a possible next header of the
   innermost open macro starts a new segment. A token that another open macro
   in the scope is waiting for ends the inner macro first. So in
   `if if a then b then c`, the second `then` closes the inner `if` and then
   continues the outer one.
3. **Everything else** is added as an item to the current segment.
4. **Finishing.** At the end of a line, a group or a block, every macro still
   open in that scope is resolved: each segment's pattern runs on its items,
   and when all match, the body builds the tree. Items left over by the last
   segment's pattern go back to the enclosing segment or line.

The context decides which set applies. It is `Statement` at the start of a
line or block and `Expression` after any token or inside parentheses, so
`import` in the middle of an expression is just an identifier.

Blocks and groups are scopes. A new block or group starts with no open macros,
and macros from outside are not advanced inside it. So every segment of a
macro must start at the top level of the same block, and a group cannot
complete a macro started outside it. As the comments in `resolver.rs` explain,
this means

```
if foo
    then bar
```

is an `if` with the condition `foo` applied to the block `then bar`, and the
error reported is an incomplete `if`.

## Errors

The resolver never fails. A match that goes wrong becomes an `Invalid` node:

- **Extra items** in a segment, which its pattern did not consume: the macro
  becomes a `MultiSegmentApp`, with only the extra items wrapped as
  `MacroUnexpectedTokens`.
- **No complete match**, such as `if a` with no `then`: only the first header
  is marked, as `InvalidMacroInvocation`, and the other tokens are kept as
  ordinary items.

Body functions can report their own errors, for example
`StmtIncompleteImport`. All error kinds are in `SyntaxError` in
`src/syntax/tree.rs`.

## Adding or changing a macro

1. Write the `Definition` in `built_in.rs` and register it in `expression()`
   or `statement()`.
2. Remember that a header is matched on its text alone. Registering `foo` as
   a header makes every `foo` token in that context start the macro, so it is
   in effect a reserved word.
3. If the macro needs a new `Tree` variant, that is an AST change, which the
   engine and the GUI must follow. See
   [Rust-Parser-Build](Rust-Parser-Build#changing-the-ast).
4. Add snapshot tests in `lib/rust/parser/debug/tests/parse.rs`, including
   malformed uses. See [Parser-Testing](Parser-Testing).

`src/macros/expand.rs` holds pattern-variable expansion in the style of Rust
`macro_rules!`, written for user-defined macros. Nothing calls it.
