# Syntax Reference

This page describes Enso's syntax as the Rust parser accepts it today, and
notes where the compiler then rejects something. Where the older `Syntax-*`
pages disagree, the parser wins. The sources are in
[`lib/rust/parser`](https://github.com/jdunkerley/enso/tree/develop/lib/rust/parser):
`src/lexer.rs`, `src/macros/built_in.rs` (the built-in macros),
`src/syntax/token/operator.rs` and the tests in `debug/tests/parse.rs`. To check
a snippet, add a case there. [Rust-Parser-Build](Rust-Parser-Build) covers how
the parser is built. Below, `Table/...` and similar paths are under
`distribution/lib/Standard/`, and bare ones under its `Base/0.0.0-dev/src/`.

## Literals

**Numbers.** Decimal digits may contain single `_` separators. A fractional
part needs digits on both sides of an unspaced `.`. The only other bases are
`0b`, `0o` and `0x`, and their digits take no separators. There is no exponent
syntax, and the old `16_ae2f14` form is a syntax error.

```
lit = 0x6D             # test/Base_Tests/src/Data/Numbers_Spec.enso:91
left = 0b01101101      # same file, line 95
big = 10_000.99        # parser test `delimited`
```

**Text.** Text has two quote styles.

| Form        | Escapes | Splices    | Example       |
| ----------- | ------- | ---------- | ------------- |
| `"..."` raw | none    | none       | `"C:\temp"`   |
| `'...'`     | yes     | parsed (1) | `'a\tb'`      |
| `"""` block | none    | none       | see below     |
| `'''` block | yes     | parsed (1) | same as `"""` |

(1) `` 'Hi `name`' `` parses, but the compiler does not support splices yet:
`TreeToIr.buildTextConstant` reports them as unsupported syntax.

A raw literal has no escapes at all, not even `\"`: a `\` is a plain backslash,
and the next `"` closes the literal. The escapes are
`` \0 \a \b \e \f \n \r \t \v \\ \" \' \` ``, `\xHH`, `\uHHHH`, `\u{H…}` (1 to
6 hex digits) and `\UHHHHHHHH`. Any other escape is a compile error. An inline
literal ends with its line, and an unclosed one is a compile error.

A block literal opens with three or more quotes and is never closed. It runs
until the first non-blank line indented no deeper than the line that opened it.
The text may start right after the quotes or on the next line. This one is from
`Examples/0.0.0-dev/src/Main.enso:114`:

```
json_text = """
    [
      {
        "title": "Lord of the Rings",
```

**Vectors** are `[a, b, c]`, and `[]` is empty. `[` and `]` form a built-in
macro, and `,` is only a separator there. `{a, b}` parses as a tuple, but the
compiler rejects it as unsupported syntax.

## Names

- **Identifiers** are runs of any characters other than whitespace and
  ``!"#$%&()*+,-./:;<=>?@[\]^`{|}~``. Non-ASCII letters are fine. An identifier
  cannot start with a digit or `'`.
- A name whose first character is upper case is a **type or constructor**
  (`Maybe`, `Some`). Any other name is a variable, function or method. By
  convention, types use `Upper_Snake` and everything else uses `lower_snake`.
- **`_`** alone is a blank. In a pattern or parameter it binds nothing. In an
  expression it makes the expression a function: `_ + 1`, `_.foo`.
- **`self`** is a method's receiver and **`Self`** its type. To the parser both
  are plain identifiers; `TreeToIr.sanitizeName` gives them meaning.
- **Operator names** are runs of ``! $ % & * + , - . / : ; < = > ? @ \ ^ | ~``.
  `.` and `=` only form runs of themselves (`..`, `==`). `:`, `,` and `\` are
  always single characters, so `:=` is `:` then `=`. Define an operator method
  like any other method: `+ self that = ...`.

## Operators and precedence

Most precedences are fixed by the operator's text. For an operator not in the
named rows, the **precedence character** decides. It is the first character,
except that a leading `<` or `-` (or `<-`) is skipped when more characters
follow: `<*>` ranks with `*` and `<|>` with `|`. The table runs from loosest to
tightest.

| Level | Operators                                             | Assoc. |
| ----- | ----------------------------------------------------- | ------ |
| 1     | `=` (assignment, named argument, default); `,`        | mixed  |
| 2     | `:` (type ascription and signature)                   | left   |
| 3     | `->` (lambda, function type, case branch)             | right  |
| 4     | `!` (value-or-error type); precedence character `!`   | left   |
| 5     | `\|\|`, `&&`                                          | left   |
| 6     | `==`, `!=`, `>>`, `<<`                                | left   |
| 7     | `\|>`, `\|>>` (left); `<\|`, `<<\|` (right)           | mixed  |
| 8     | precedence character `\|`                             | left   |
| 9     | precedence character `&`                              | left   |
| 10    | `<`, `>`, `<=`, `>=`; precedence character `<` or `>` | left   |
| 11    | `+`, `-`; precedence character `+` or `-`             | left   |
| 12    | `*`, `/`, `%`; precedence character `*`, `/` or `%`   | left   |
| 13    | `^`; precedence character `^`                         | left   |
| 14    | every other operator (`?`, `$`, `;`, ...)             | left   |
| 15    | unary `-`                                             | prefix |
| 16    | function application, `.`                             | left   |
| 17    | `@`, `~`                                              | prefix |

`=` is right-associative and `,` left. A user-defined operator that ends in
`->` (and does not start with `<-`) is right-associative, like `-->`. Level 4 is
why a return type such as `Table & Any ! No_Output_Columns` puts the error type
on the whole of `Table & Any` (`Table/0.0.0-dev/src/Table.enso:646`).

**Whitespace changes grouping.** An operator with no space around it binds more
tightly than application, `.` and the other functional operators: the pipes,
the arrows, `=` and `:`.

```
delimiters.at i-1 . codeunit_end       # (delimiters.at (i-1)).codeunit_end
self.map .to_text . join ", " "[" "]"  # (self.map .to_text).join ", " ...
```

These are from `Data/Text/Extensions.enso:536` and `Data/Vector.enso:983`.
Between two value operators (arithmetic, comparison, logic, and user operators
without arrows) spacing changes nothing: `x+y * z` is `x + (y * z)`, with an
inconsistent-spacing warning on the tree. `=` needs the same spacing on both
sides, so `foo =x` is an error.

**Special operators.**

- **`.`** accesses a method or field: `a.b`, `Any.==`. A leading `.name` is a
  section meaning `x -> x.name` (`map .to_text`). `x. length` is an error.
- **`=`** binds a value inside a block. It defines a function at module or type
  level. In an application it names an argument (`f x=y` or `f (x = y)`). In a
  parameter list it gives a default. `x = y = z` is an error.
- **`:`** at module or type level, on its own line, is a signature for the
  definition of that name (`val : Bool`). Inside an expression it is an
  ascription (`x : Int`, `v:My_Type`).
- **`->`** separates lambda parameters, case patterns and function types. Before
  a definition's `=` it gives the return type:
  `id self that:Integer -> Integer = that`.
- **`..Name`** is autoscope. It needs a capitalised identifier with no space,
  and the constructor is resolved from the expected type:
  `(0.up_to 7).filter (..Greater than=3)` (`Data/Range.enso:257`). There is no
  range operator, so `1..100` is a syntax error.
- **`...`** after a call suspends default arguments: `self.value ...`.
- **`~`** marks a suspended (lazy) parameter:
  `if_then_else self ~on_true ~on_false` (`Data/Boolean.enso:102`). It is valid
  only in parameter lists, a lambda's included.
- **`@`** introduces an annotation. See [Annotations](#annotations).
- **Unary minus.** A `-` is unary when nothing separates it from its operand
  and it starts the expression or follows a space or another operator. So
  `f -x` is `f (-x)`, `y+-z` is `y + (-z)`, and `x=-1` assigns `-1`. Both
  `x - 1` and `x-1` are binary. A lone `- x` is a section. `y +- z` is an
  error.
- **Sections.** An operator with a missing operand is a function: `(+ 1)`,
  `(1 +)`, `(+)`.

## Layout

A block is a run of lines indented deeper than the line before it. Any deeper
column opens a block, and a tab counts as 4 columns. The convention is 4
spaces. There is no line-length limit, and no `\\` continuation: `\` is the
lambda operator. A newline closes any open parenthesis, so a group cannot span
lines. A long expression continues in one of three ways:

1. **Trailing operator or keyword, then a block.** The block is the right
   operand, as after `=`, `->` and `<|`. `then`, `else` and `of` take one too.
2. **Operator block.** Each indented line starts with an operator and a space.
   The lines apply in order to the expression above
   (`Enso_Cloud/Data_Link_Helpers.enso:160`):

   ```
   Writable_Data_Link.find data_link_instance . as_writable_file
       . with_overridden_return file.underlying
   ```

3. **Argument block.** Indented lines with no leading operator each become one
   more argument: `f 1 n=2` followed by lines `3` and `4` is `f 1 n=2 3 4`.

An indented line that builds an unused function is an error: `+x` with no
space, or `x +` followed by a block of several lines.

## Definitions

This is `Data/Pair.enso`, with most of its doc comments trimmed:

```
## A pair of elements.
type Pair
    new first second = Pair.Value first second    # static: no `self`
    Value first second                            # constructor
```

- **`type Name params`** opens a type. Its body holds constructors (capitalised
  lines), methods, signatures and doc comments. Constructor fields go on the
  same line or, one per line, in an indented block. Fields and parameters take
  `name:Type`, `(name : Type)`, `name=default` or `(name : Type = default)`.
- **Methods** with a `self` parameter are instance methods. Without one they
  are static. `Type.name self = ...` outside the type is an extension method.
  A signature line (`name : A -> B`) above a definition applies to it.
- **Conversions** are methods named `from` on the target type. The first
  parameter is `that` (or `_`) with a source type, and any others need
  defaults: `Decimal.from (that : Text) = Decimal.parse that`
  (`Data/Decimal.enso:1475`).
- **`private`** is the lexer's only keyword. On its own line before a module's
  imports, it makes the module project-private. Before a method or constructor
  it makes that private: `private Value (big_decimal : BigDecimal)`. The parser
  rejects `private type`, a `private` local binding, and `private` on anything
  else. See [Semantics-Encapsulation](Semantics-Encapsulation).
- **`foreign lang name args = "body"`** defines a function in another language,
  with a text literal body, as `foreign js create_array arr = """` in
  `test/Base_Tests/src/Data/Array_Polyglot_Spec.enso:95`. `foreign` is a
  keyword only at the start of a definition.

**Imports and exports** must start a line.

| Form                                 | Example                                                  |
| ------------------------------------ | -------------------------------------------------------- |
| `import Q`, `import Q as N`          | `import project.Error.Error as Base_Error`               |
| `from Q import N1, N2`               | `from project.Metadata import Display, Widget`           |
| `from Q import all`                  | `from project.Data.Text.Extensions import all`           |
| `from Q import all hiding N1, N2`    | `from Standard.Base import all hiding First, Last`       |
| `polyglot java import Q`, `... as N` | `polyglot java import java.lang.Integer as Java_Integer` |
| `export Q`, `export Q as N`          | `export project.AWS.AWS`                                 |
| `from Q export N1, N2`               | parser test `export`                                     |

Exports take neither `all` nor `hiding`: the parser rejects both
(`"all" not allowed in export statement`). There is no `from Q as N import`
form, and `polyglot` accepts only `java`.

## Expressions

- **`if c then a else b`**, or `if c then a` with no `else`. Each segment can
  take a block, and `else` can start its own line under the `if` (real use:
  `AWS/0.0.0-dev/src/Database/Redshift/Internal/Redshift_Dialect.enso:386`):

  ```
  label =
      if n > 100 then
          "big"
      else "small"
  ```

- **`case x of`** is followed by branch lines, `pattern -> expression`, or by
  one branch on the same line. Patterns are constructors with fields
  (`Maybe.Some val`), qualified names (`Platform.OS.Windows`), type checks
  (`v:My_Type`, `_:Type_Error`), `_`, and `Ctor ...`. A branch line may carry a
  `##` doc comment.
- **Lambdas.** `\x y -> body` takes several parameters, which may use `~`,
  types and defaults. `x -> body` takes one. Unspaced, `x->` captures only the
  identifier before it, so `Vector.new delimiters.length+1 i->` passes a lambda
  (`Data/Text/Extensions.enso:534`). Both forms are current:
  `Errors/Common.enso:356` uses `handler=\caught->` followed by a block.
- **Reserved words.** The expression macros in `built_in.rs` work anywhere:
  `if`/`then`/`else`, `case`/`of`, `\`/`->`, `[`/`]`, `{`/`}`, backtick
  splices, `SKIP` and `FREEZE`. The statement macros work only first on a line:
  `import`, `from`, `export` and `polyglot`, with the segments `as`, `all` and
  `hiding`. Add `type`, `foreign` (statement parser) and `private` (lexer).
- **`SKIP e` and `FREEZE e`** are compiler hooks for nodes, and no library code
  uses them. `FREEZE e` compiles as `e`. `SKIP e` compiles to its subject, the
  leftmost variable operand (`SKIP x.f y` is `x`), or to `e` if there is none.
  See `TreeToIr.applySkip`.

## Annotations

An annotation is `@` directly followed by an identifier.

- **Capitalised: built-in.** The engine defines these. An unknown one inside an
  expression is a compile error (`ExpressionAnnotations.scala`).
  - `@Builtin_Type` sits on the line above a `type`, and the engine backs the
    type, as with `Any` in `Any.enso`.
  - `@Builtin_Method "Error.throw"` is a method body (`Error.enso:44`). The
    engine supplies the implementation registered under that name.
  - `@Tail_Call f args` marks a call in tail position, so the interpreter can
    run it without growing the stack: `@Tail_Call Boolean_Helpers.if_then_else
    self on_true on_false` (`Data/Boolean.enso:103`). See
    [Semantics-Tail-Call-Optimization](Semantics-Tail-Call-Optimization).
    `@Auto_Parallel` is also recognised, but no library code uses it.
- **Lowercase: argument annotations.** Each one goes on its own line above a
  method or constructor and pairs a parameter name with an expression. This is
  simplified from `Table/0.0.0-dev/src/Table.enso:645`:

  ```
  @columns (Widget_Helpers.make_column_name_multi_selector add_regex=True)
  select_columns self columns reorder=False =
      self.implementation.select_columns self.underlying columns reorder
  ```

  `Meta.get_annotation target method "columns"` reads the expression back. The
  IDE uses it to configure the argument's widget:
  `Visualization/0.0.0-dev/src/Widgets.enso` calls it, and applies the result
  to the value if it is a function. A lowercase annotation inside an expression
  is an error, as is a spaced `foo @ bar`.

## Comments

- **`#`** starts a comment that runs to the end of the line, and it may follow
  code: `main = # define main`.
- **`##`** starts a documentation comment. It must begin a line
  (`expression ## text` is an error). It runs on through every following line
  indented deeper than the `##`. It attaches to the next type, constructor,
  method, binding or case branch. The content (YAML front matter between `---`
  lines, Markdown) is not parsed here. See [Syntax-Comments](Syntax-Comments).
