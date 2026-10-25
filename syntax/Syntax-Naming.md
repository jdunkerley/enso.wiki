# Naming

This file describes the syntax for naming language constructs in Enso, as well
as the various rules that names follow.

Names in Enso may use any characters other than whitespace and the reserved
punctuation listed in [Syntax-Reference](Syntax-Reference#names), so non-ASCII
letters are accepted. By convention, library code uses ASCII names, so that they
are easy to type without less common input methods. Furthermore, we encourage a
rigid style for naming. This is in aid of giving Enso code a uniform identity.

## Naming Constructs

Types are values in Enso, and an arbitrary name can refer to either a type or a
value. At first glance, there is no meaningful syntax-based disambiguation in
certain contexts (such as patterns) between introducing a fresh variable, or an
occurrence of one already in scope.

As we still want to have a minimal syntax for such use-cases, Enso uses the
first character of a name to tell the two apart:

- A name whose first character is upper case is in **referent** form. It names a
  type or a constructor (`Maybe`, `Some`). By convention, referent names use
  `Upper_Snake` case.
- Any other name is in **variable** form. It names a variable, function or
  method. By convention, variable names follow these rules:
  - Each 'word' in the identifier must be lower-case or a number.
  - Words in the identifier are separated using `_`.
- Numbers may not occur as the first 'word' in an identifier: a name cannot
  start with a digit.
- Mixed-format names are allowed (e.g. `HTTP`, `foO`, `AWS_Profile`, or
  `SQLite`).
- All names are case-sensitive.

Name resolution obeys the following rules:

- Contexts where it is _ambiguous_ as to whether a name is fresh or should refer
  to an identifier in scope are known as _pattern contexts_.
- In a [pattern context](#pattern-contexts), an identifier in referent form will
  _always_ refer to a name in scope, whereas an identifier in variable form is
  interpreted as the creation of a fresh identifier.
- This behaviour _only_ occurs in pattern contexts. In all other contexts, both
  conventions refer to that name already in scope.
- An operator name placed first on the left of `=` defines that operator, as in
  `+ self that = ...`. In an infix position (`a + b`) it refers to the operator
  already in scope.
- Literals (e.g. `1` and `"Hello"`) in a pattern match against that value.

Identifiers are introduced by:

- Naming them in a binding (assignments and function arguments).
- Using them in a pattern matching context (free variables).

### External Identifiers

As Enso has the ability to interface with many other programming languages in a
highly-integrated fashion, it needs to be able to use naming styles from other
languages natively. To do this, we have the concept of a _third_ kind of
identifier, called the 'external' identifier.

An external identifier is one that doesn't match either the variable or referent
conventions described above, for example `someJavaName`. It is not an
_exclusive_ category, however. Common styles of naming functions in Python, for
example, will usually lex as variable identifiers.

## Pattern Contexts

A pattern context is a span in the code where variable identifiers (as described
above) can be used to introduce new identifiers into the scope containing the
pattern context. The following spans are pattern contexts:

- The left-hand-side of the assignment operator (`=`).
- The left-hand-side of the arrow operator (`->`), in lambdas and in `case`
  branches.

The following behaviours occur within a pattern context:

- Variable names are matched against corresponding portions of the expression
  and are introduced into scope.
- Type and constructor names require that the matched value is of a given
  structure (a type or an atom), and allow for matching its fields recursively.
- Any literals (e.g. numbers) match values equal to them.
- In any place where a variable identifier may be introduced in a pattern
  context, an `_` (known as an ignore) may be substituted. This does _not_ bind
  a new name, and hence cannot be used later.

In a type expression on the right of `:`, a variable-form name is a type
variable, and the runtime does not check it (see
[Types-in-Practice](Types-in-Practice#what-does-not-exist)).

## Operator Naming

Operator names are those built solely from operator symbols (e.g. `+` or `<*>`).
Operator symbols are defined as characters in the following set.

```
! $ % & * + , - . / : ; < = > ? @ \ ^ | ~
```

Please note that not every sequence that can be created from the above is a
_valid_ operator name, as some collide with built-in language constructs: `.`
and `=` only form runs of themselves (`..`, `==`), and `:`, `,` and `\` are
always single characters. `#` is not an operator character, as it starts a
comment. [Syntax-Reference](Syntax-Reference#operators-and-precedence) lists
the operators with special meaning and how precedence is chosen.

### Modifier Operators

Barring specially defined operators (`=`, `==`, `!=`, `>=` and `<=`), any
operator that ends with an equals sign `=` is called a _modifier_ operator. The
lexer marks such operators, but nothing in the parser or the compiler uses the
mark yet, so they behave like any other operator.

## Reserved Names

Very few names are reserved at the level of the lexer or parser. They are as
follows:

- `private`: The lexer's only keyword. It marks a module, constructor or method
  as project-private.
- `type`: This reserved name is used to define new types, at the start of a
  statement.
- `foreign`: This reserved name defines a function in another language, at the
  start of a definition.
- `import`, `from`, `export` and `polyglot`, with `as`, `all` and `hiding`:
  These form import and export statements, only at the start of a line.
- `if ... then ... else` and `case ... of`: These are the conditional and case
  expressions that are fundamental to the operation of control flow in the
  language.
- `SKIP` and `FREEZE`: These are compiler hooks for evaluating nodes, which no
  library code uses.
- `->`: This is the 'function' type, and represents a mapping from the type of
  its first operand to the type of its second operand. It also separates lambda
  parameters from the body.
- `:`: This is the type attribution operator. It ascribes the type described by
  its right operand to its left operand.
- `=`: This is the assignment operator, and assigns the value of its right
  operand to the name on its left.
- `.`: This is the method and field access operator.

`self` (the value a method is called on) and `Self` (its type) are plain
identifiers to the parser; the compiler gives them their meaning. `in` is not
reserved.

The keyword constructs (`import`, `if`, `case` and so on) are implemented as
built-in macros in the parser, and `type` and `foreign` by its statement parser.
They are always in scope and cannot be overridden, hidden, or redefined. There
are no user-defined macros.
