# Layout Rules

Enso is a layout-aware programming language, in that layout rules are used to
determine code structure. The layout rules in Enso are intended to provide for
an intuitive way to format code.

This document describes the layout rules for Enso's white-space.

## Line Length

There is no maximum line length: neither the parser nor the compiler checks it.
Long expressions are split across lines with the block rules below. A newline
closes any open parenthesis, so a parenthesised group cannot span lines, and
there is no line-continuation character.

## Indented Blocks

Indentation in Enso is used to start a block. Every indented line is considered
to be a sub-structure of the nearest previous line with lower indentation. We
refer to these as the 'child' and the 'parent' lines respectively. This means
that any region at the same indentation is considered to be part of the same
block, and blocks may contain blocks.

```ruby
block =
    x = [1, 2, 3] . map .to_text . join ","
    IO.println x
```

In addition, we have a set of custom layout rules that impact exactly how blocks
are defined. These are described in the following subsections.

### Trailing Operator on the Parent Line

If a line ends with an operator then all of its child lines form a
[_code_ block](Syntax-Functions#code-blocks), which becomes the operator's right
operand. The most common usage of this kind of indented block is a function
definition body (following the `=` or `->`). The keywords `then`, `else` and
`of` take a block in the same way.

```ruby
test = a -> b ->
    sum = a + b
    sum * 2
```

### Leading Operator on All Child Lines

If all the child lines in a block begin with an operator followed by a space,
the lines in the block are considered to form a single expression.

This expression is built as follows:

1. Every line in the block is built as a standard inline expression, ignoring
   the leading operator.
2. The final expression is built top to bottom, treating the leading operators
   as left-associative. They bind more loosely than any operator inside the
   lines, but more tightly than `=`.

Please note that the operator at the _beginning_ of each child line is used
_after_ the line expression is formed. This example is from
`Base/0.0.0-dev/src/Enso_Cloud/Data_Link_Helpers.enso`:

```ruby
Writable_Data_Link.find data_link_instance . as_writable_file
    . with_overridden_return file.underlying
```

### No Leading or Trailing Operators

In the case where neither the parent line ends with a trailing operator, or the
child lines begin with an operator, every child line is considered to form a
separate expression passed as an argument to the parent expression. The most
common usage of this is to split long expressions across multiple lines. These
two lines are equivalent:

```ruby
x = f 1 n=2 3 4
x = f 1 n=2
    3
    4
```
