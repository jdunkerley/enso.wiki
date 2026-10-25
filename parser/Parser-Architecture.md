# Parser Architecture

The parser is one crate, `enso-parser`, in
[`lib/rust/parser/src`](https://github.com/jdunkerley/enso/tree/develop/lib/rust/parser/src).
Its entry point is `Parser` in `lib.rs`, with two methods: `parse_module` for a
whole file and `parse_block` for the statements of a body block. Both return
one `Tree`.

There are no separate passes over the input. The lexer pushes each token into
the macro resolver as soon as it has it, and the resolver hands finished lines
to the statement and expression parsers when the input ends.

```
source &str
   │
   ▼
lexer::Lexer ──tokens, newlines, block start/end, ( )──▶ macros::resolver::Resolver
                                                         │ lines of Items
                                                         ▼
                                    syntax::statement (BodyBlockParser)
                                                         │ expressions
                                                         ▼
                                    syntax::expression (ExpressionParser)
                                                         │
                                                         ▼
                                                       Tree
```

How the tree then reaches the engine and the GUI is on
[Rust-Parser-Build](Rust-Parser-Build). What each construct means is on
[Syntax-Reference](Syntax-Reference).

## The lexer

`src/lexer.rs` is hand-written: one pass, no backtracking, one character of
lookahead. It turns the text into tokens and works out the block structure
from indentation, so the later stages never look at whitespace again except
through the offsets stored on tokens. It accepts any input; anything it can't
classify becomes an `Invalid` token. See [Parser-Lexer](Parser-Lexer).

The lexer is generic over its output. It calls the traits in
`syntax/expression/consumer.rs` (`TokenConsumer`, `NewlineConsumer`,
`BlockHierarchyConsumer`) and `GroupDelimiterConsumer` in `lexer.rs`. In the
parser the consumer is the macro resolver. `lexer::run` uses a plain
`Vec<Token>` instead, which turns block events into `BlockStart` and
`BlockEnd` tokens; the `lexer` debug binary prints that.

## Macro resolution

`src/macros/resolver.rs` collects tokens into lines of `Item`s. An `Item` is a
token, a finished `Tree`, an indented block of lines, or a parenthesised group.
Parentheses never reach the macros as tokens: the lexer reports them as group
delimiters, and the resolver nests a group's contents itself.

Along the way it matches the built-in macros, such as `if ... then ... else`,
`case ... of`, `\ ... ->`, `[ ... ]` and the import forms. When a macro is
complete, its body function builds a `Tree`, and that tree goes back into the
line as a single item. There are no user-defined macros; the set is fixed in
`src/macros/built_in.rs`. See
[Parser-Macro-Resolution](Parser-Macro-Resolution).

The module docs at the top of
[`lib.rs`](https://github.com/jdunkerley/enso/blob/develop/lib/rust/parser/src/lib.rs)
describe this step in more detail, but are older than the code in places:
the `MacroMatchTree` they name is now `SegmentMap`, macros no longer have
left-hand prefixes, and parentheses and the bare `x -> y` lambda are not
macros.

## Statements and blocks

When the input ends, the resolver passes its lines to `BodyBlockParser`
(`src/syntax/statement.rs`), through `parse_module` or `parse_block` in
`src/syntax/tree/block.rs`. For each line it tries, in order:

1. leading `private` keywords;
2. an annotation line (`@name expr`), a type definition (`type`, in
   `statement/type_def.rs`) or a doc comment;
3. a top-level `=` or `:`, which makes a binding, a function definition
   (`statement/function_def.rs`, which also handles `foreign`) or a type
   signature;
4. otherwise, an expression statement.

Doc comments, annotations and signatures are prefixes: they are joined to the
statement that follows them. Indented blocks inside an expression become
`BodyBlock`, `ArgumentBlockApplication` or `OperatorBlockApplication` trees,
depending on what precedes them.

## Operator precedence

`ExpressionParser` (`src/syntax/expression/parser.rs`) turns a list of items
into one tree. It is a pipeline of small stack machines, each in its own file
under `src/syntax/expression/`:

| Stage                                   | Job                                                       |
| --------------------------------------- | --------------------------------------------------------- |
| `FlattenBlockTrees`, `FlattenGroups`    | Unpack blocks and groups into a flat stream with markers  |
| `CompoundTokens`                        | Assemble tokens that form one term, such as text literals |
| `ParseNumbers`                          | Build numbers, including fractions and negation           |
| `PeekSpacing`                           | Record whether each term is preceded by whitespace        |
| `ParseAnnotations`, `ParseAppNames`     | `@annotation` and `name=value` arguments                  |
| `ClassifyArity`                         | Decide if each operator is unary, binary or a section     |
| `InsertApps`                            | Insert function application between adjacent terms        |
| `BuildGroups`                           | Rebuild parenthesised groups                              |
| `Reduce`                                | Shunting-yard reduction to a `Tree`                       |

`Reduce` (`reducer.rs`) is a shunting-yard algorithm extended for operator
sections, application and unary operators. Precedence is spacing-aware: an
operator with no space around it binds more tightly than application and the
functional operators. Each operator's precedence and associativity come from
`token::OperatorProperties` (`src/syntax/token/operator.rs`), set from its text
by `analyze_non_syntactic_operator` in `lexer.rs`. The rules themselves are on
[Syntax-Reference](Syntax-Reference#operators-and-precedence).

## The AST

The tree types are in `src/syntax/tree.rs` and `src/syntax/token.rs`. They are
the contract with the engine and the GUI: `#[derive(Reflect)]` on them drives
the generated Java and TypeScript, so any change has to be carried to both
sides ([Rust-Parser-Build](Rust-Parser-Build#changing-the-ast)).

**`Token<'s, T>`** has a left offset (the whitespace before it), its code, and
a variant `T`. The variants are listed in `with_token_definition!` in
`token.rs`: identifiers, the operator kinds, digits, text pieces, keywords,
newlines and `Invalid`. `Token` with no parameter means
`Token<'s, Variant>`, any variant.

**`Tree<'s>`** has a span, a set of warnings, and a variant. The variants are
listed in `with_ast_definition!` in `tree.rs`, among them `Ident`, `Number`,
`TextLiteral`, `App`, `NamedApp`, `OprApp`, `UnaryOprApp`, `Function`,
`Assignment`, `TypeDef`, `Import`, `CaseOf`, `Lambda`, `Annotation`,
`Documentation`, the three block kinds and `MultiSegmentApp` (a matched macro
that has no dedicated variant). Child nodes and their tokens are fields of each
variant.

**Errors and warnings.** A syntax error is an `Invalid` variant holding an
`Error` and the tree it applies to; `Tree::with_error(SyntaxError::...)` wraps
a tree this way. The `SyntaxError` enum in `tree.rs` lists every error the
parser reports. Warnings are lighter: today the only one is inconsistent
spacing around an operator (`Warnings` in `expression/types.rs`).

The tree can be walked with the visitors derived by the crate in
`src/syntax/tree/visitor` (the `debug` feature). With that feature,
`Tree::code()` prints the source back.

## Spans and offsets

Positions are in `src/source/`. Every token holds:

- **`Offset`** (left offset): the whitespace before the token, as its width in
  columns (`VisibleOffset`, where a tab counts 4) and as `Code`;
- **`Code`**: the token's text, its start `Location`, and its `Length`.

A `Location` is counted four ways at once: UTF-8 bytes, UTF-16 code units,
line, and UTF-16 column. The UTF-16 counts are there because the engine and
the GUI both index source by UTF-16. A serialized `Code` is a reference into
the input buffer, not a copy of the text.

A tree does not store its own text. Its **`Span`** is a left offset plus the
`Length` of everything it covers, computed from its children. When a node is
built, the left offset of its first child moves up to the node
(`FirstChildTrim` in `span.rs`): in ` a b`, the leading space belongs to the
application, not to `a`. So to find where a node starts, add up the offsets
and lengths of everything before it, or read the `Location` on its first
token.
