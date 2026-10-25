# Literals

Enso supports a small set of literals that allow the expression of some common
types in literal form in the source code.

## Numeric Literals

Enso supports decimal numeric literals, with or without a fractional part, and
integer literals in binary, octal and hexadecimal.

- A decimal literal is a run of digits. Single `_` characters may separate the
  digits, so `1_000_000` is one million.
- A fractional part follows an unspaced `.`, with digits on both sides:
  `12345.39`.
- The prefixes `0b`, `0o` and `0x` give binary, octal and hexadecimal
  literals. Their digits take no `_` separators.
- There is no exponent syntax.

Some examples of numeric literals follow:

```ruby
decimal           = 12345.39
decimal_separated = 10_1029301    # the decimal number 101029301
octal             = 0o122137
hex               = 0xae2f14
binary            = 0b10011101010
```

The older `16_ae2f14` form, with the base before an underscore, is a syntax
error.

## Text Literals

Enso provides rich support for textual literals in the language, supporting both
raw and escaped strings natively.

- **Raw Strings:** Raw strings are delimited using the standard double-quote
  character (`"`). Raw strings don't support any escape sequences.

  ```ruby
  raw_string = "Hello, world!"
  ```

- **Interpolated Strings:** Interpolated strings are delimited using the
  single-quote (`'`) character. They support all kinds of
  [escape sequences](#escape-sequences). The parser also accepts splices,
  delimited using the backtick (`` ` ``) character, but the compiler does not
  support them yet: a literal containing a splice is reported as unsupported
  syntax.

  ```ruby
  fmt_string = 'Name:\tValue'
  ```

### Inline Text Literals

In Enso, inline text literals are opened and closed using the corresponding
quote type for the literal. They may contain escape sequences but may _not_ be
broken across lines.

```ruby
inline_raw = "Foo bar baz"
inline_interpolated = 'Foo\tbar baz'
```

### Text Block Literals

In Enso, text block literals rely on _layout_ to determine the end of the block,
allowing users to only _open_ the literal. Block literals are opened with three
(or more) of the relevant quote type, and the contents of the block are
determined by the following layout rules:

- The first child line of the block sets the baseline left margin for the block.
  Any indentation up to this margin will be removed.
- Any indentation further than this baseline will be retained as part of the
  text literal.
- The literal is _closed_ by the first non-blank line indented no deeper than
  the line that opened it, and will not contain the final blank lines.

```
block_raw = '''
    part of the string
        still part of the string

    also part of the string

not_string_expr = foo bar
```

### Inline Block Literals

The text of a block literal may also start on the same line as its opening
quotes. The literal still follows the block rules above: it ends at the first
line indented no deeper than the line that opened it.

```
inline_block =
    """this is all part of the literal
    but_this_is_not
```

### Escape Sequences

Interpolated literals in Enso support many kinds of escape sequence. These are
described below.

| Name         | Escape Sequence |  Unicode   | Notes                                                                                     |
| :----------- | :-------------: | :--------: | :---------------------------------------------------------------------------------------- |
| Byte Escape  |     `\x##`      |  `U+00##`  | 8-bit character specification.                                                            |
| U16 Escape   |    `\u####`     |  `U+####`  | 16-bit unicode character, where each `#` is a hex digit.                                  |
| U21 Escape   |  `\u{######}`   | `U+######` | 21-bit unicode character, where `######` is 1-6 hex digits.                               |
| U32 Escape   |  `\U########`   | `U+######` | 32-bit unicode character, where each `#` is a hex digit and the first two bytes are `00`. |
| Null         |      `\0`       |  `U+0000`  | The null character.                                                                       |
| Alert        |      `\a`       |  `U+0007`  | The bell/alert character.                                                                 |
| Backspace    |      `\b`       |  `U+0008`  | The backspace character.                                                                  |
| Escape       |      `\e`       |  `U+001B`  | The escape character.                                                                     |
| Form Feed    |      `\f`       |  `U+000C`  | The form-feed character.                                                                  |
| LF           |      `\n`       |  `U+000A`  | The line-feed character (newline on unix systems).                                        |
| CR           |      `\r`       |  `U+000D`  | The carriage return character (part of newline on windows systems).                       |
| Tab          |      `\t`       |  `U+0009`  | The horizontal tab character.                                                             |
| Vertical Tab |      `\v`       |  `U+000B`  | The vertical tab character.                                                               |
| Backslash    |      `\\`       |  `U+005C`  | A literal backslash character.                                                            |
| Double Quote |      `\"`       |  `U+0022`  | A literal double quote character.                                                         |
| Single Quote |      `\'`       |  `U+0027`  | A literal single quote character.                                                         |
| Backtick     |    `` \` ``     |  `U+0060`  | A literal backtick character.                                                             |

Any other escape is a compile error. None of these escape sequences is supported
in a raw text literal, not even `\"`: a `\` is a literal backslash, and the next
`"` closes the literal.

## Vector Literals

Enso also supports vector literals, which allow users to create literal vectors
of elements.

```ruby
literal = [elem_1, elem_2, elem_3]
empty = []
```

A vector literal works as follows:

- It is begun by the `[` character.
- It is ended by the `]` character.
- Elements are separated by `,`. The brackets are a built-in macro, and `,` is
  only a separator inside them, not an operator on vectors.

`{a, b}` parses as a tuple, but the compiler rejects it as unsupported syntax.
