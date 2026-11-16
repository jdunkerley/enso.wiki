# Enso Doc Comment Style Guide

How to write the documentation comment of a standard library function, so that
it reads well in the IDE and on the user documentation site. The code style of
Enso source is in [Style-Guide-Enso](Style-Guide-Enso); this page covers only
the doc comments.

`Date`
([source](https://github.com/jdunkerley/enso/blob/develop/distribution/lib/Standard/Base/0.0.0-dev/src/Data/Time/Date.enso))
is the pilot: it follows the style completely, and the other types are brought
to it one at a time. Use it as the finished example.

## Why

Three readers share one doc comment, and the style is shaped around them:

- **The help panel.** It draws the function as a node: the name and one pill per
  argument. A tooltip on each pill shows the argument's type, default, widget
  and description, and the node can expand into one row per argument. The type
  and default come from the signature and the widget from the annotations, so
  the doc comment supplies only the descriptions. That is why `## Arguments`
  gives meaning and never repeats the type or the default: the doc cannot then
  contradict the code.
- **The Copy button.** Each example in the panel has a Copy button that puts it
  on the clipboard as connected, named nodes. Pasting it into the graph gives a
  working graph, not one node holding a block of text. That is why an example is
  one node per line, with no imports and no `example_*` names.
- **The docs site.** It builds its pages and its node pictures from the same
  code as the panel, so the two say the same thing.

## The style

````
## ---
   group: DateTime
   icon: time
   ---
   Counts the working days from this date (inclusive) up to `end` (exclusive).

   ## Arguments
   - `end`: The last day of the range. Not counted unless `include_end_date` is on.
   - `holidays`: Dates to skip. Weekends are already skipped.
   - `include_end_date`: Count `end` too, as Excel's `NETWORKDAYS` does.

   ## Examples
   ### Working days in January 2020
   ```
   start = Date.new 2020 1 1
   end = Date.new 2020 2 1
   days = start.work_days_until end
   # → 23
   ```

   ## Remarks
   ### Including the end date
   ...
````

### Summary

The first paragraph is one sentence. The panel shows it right under the node.

### Arguments

`## Arguments` has one bullet per argument except `self`, in the form
`` `name`: description ``. The text gives meaning only. Never write the type or
the default: the node shows them from the code.

### Examples

Each example is a `###` title and one fenced block.

- The code is flush with the fence, with no extra indent.
- Each line is one node, written as `name = expression`. A bare expression is
  allowed and gets an automatic name.
- No imports. `Standard.Base` is imported in every project, and pasting adds the
  other imports it detects. No `example_*` names.
- A method's example starts by constructing its `self` value as a node.
- An optional last line `# → value` states the result. It is shown in the panel
  and never pasted.
- The first example is the common case.

### Remarks

`## Remarks` is optional, with `###` subsections. The panel collapses it. Put
caveats and the long explanations here, so the summary and the examples stay
short.

### Signatures and widgets

The node and the widgets are built from the signature, so it must be right:

- Every argument has a type ascription, and the return type is correct.
- Every argument has a usable widget, or a remark says why it cannot have one.
  An argument that really takes anything (typed `Any`) needs a `###` subsection
  in `## Remarks` that names it and says why.

## Checking a module

The check runs over the catalogues that the docs site is built from. For every
documented function of an opted-in module it reports an argument with no type
(or `Any` without that remark), an argument with no description, a bullet in
`## Arguments` that names no argument, a function with no example, and an
example that has an import, an `example_*` binding, a result line that is not
last, or does not parse. The code is
[`style.ts`](https://github.com/jdunkerley/enso/blob/develop/docs-site/generator/src/style.ts)
and its tests are `style.test.ts` beside it.

The check covers only the modules in `STYLE_CHECKED_MODULES` in `style.ts`,
because most of the library is not yet in the style. To opt a module in, convert
all of its functions, then add its module name to the list:

```text
export const STYLE_CHECKED_MODULES: readonly string[] = ['Standard.Base.Data.Time.Date']
```

From then on a violation fails the generator, and so the docs site build.

To run it, generate the site's reference from a distribution; the violations are
printed and the run exits 1 if there are any (`STYLE_GATE` in `style.ts` turns
the failure on). See
[`docs-site/CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/docs-site/CLAUDE.md)
for how to get a distribution.

```bash
corepack pnpm --filter docs-site run generate -- --lib <dist>/lib
corepack pnpm --filter docs-site run test:unit    # the check's own tests
```
