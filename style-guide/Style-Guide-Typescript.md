# TypeScript Style Guide

The TypeScript packages are listed in `pnpm-workspace.yaml`; its `catalog:` pins
the TypeScript version. Use `corepack pnpm`, never bare `npm` or `pnpm`. For Vue
components, see also the [Vue Style Guide](Style-Guide-Vue).

## The tools decide

Layout is Prettier's
([`.prettierrc.yaml`](https://github.com/jdunkerley/enso/blob/develop/.prettierrc.yaml)):
no semicolons, single quotes, trailing commas, 100 columns. ESLint
([`eslint.config.mjs`](https://github.com/jdunkerley/enso/blob/develop/eslint.config.mjs))
covers much of the rest. Do not hand-format against them.

```bash
corepack pnpm format          # prettier --write, whole repo
corepack pnpm ci:prettier     # what CI checks
corepack pnpm ci:lint         # eslint in every package
corepack pnpm ci:typecheck    # tsc / vue-tsc in every package
```

Every package's `lint` runs with `--max-warnings=0`, so a warning fails it. A
pre-commit hook runs Prettier on staged files (`lint-staged`).

Most rules apply everywhere. A stricter set (the `naming-convention` rule, the
`no-restricted-syntax` list, `no-magic-numbers` and more) applies only to
`app/gui/src/dashboard/**/*.ts`. The rules below say which is which. Follow the
stricter ones in new code anywhere: the rest of the code mostly does.

## Naming

- `camelCase` for variables, functions, methods and properties (`camelcase`,
  everywhere).
- `PascalCase` for types, classes, interfaces and Vue components.
- `CONSTANT_CASE` for top-level constants that are not functions:
  `BUTTON_STYLES`, `BASELINE_DIR`. Lint enforces it in the dashboard.
- Prefix an unused variable or parameter with `_`
  (`@typescript-eslint/no-unused-vars`, everywhere).
- Context stores are a pair, `provideX` and `useX` (or `injectX`).
- Do not prefix a module import with `enso` (dashboard lint).

## Imports

- Named imports are the norm. `prettier-plugin-organize-imports` sorts them and
  drops unused ones in `.ts` files. It skips `.vue` files, where you keep the
  order yourself.
- Import types with a top-level `import type { A } from 'mod'`. An inline
  `import { type A }` leaves a side-effect import behind under
  `verbatimModuleSyntax` (`@typescript-eslint/no-import-type-side-effects`,
  everywhere). That once loaded AG Grid Enterprise by accident.
- Use the `node:` prefix for Node built-ins (`node:path`).
- Import JSON with `with { type: 'json' }`, into a `CONSTANT_CASE` name.
- In the dashboard, default imports are only allowed from modules listed in
  `DEFAULT_IMPORT_ONLY_MODULES`, and namespace imports never from those.
- In the GUI, use the `$/`, `@/` and `#/` aliases. Outside `src/dashboard/`,
  `#/` is limited to `DASHBOARD_IMPORT_ALLOWLIST` (`no-restricted-imports`).
- Do not import `proxyRefs` from `vue`; use the typed one in
  `$/utils/reactivity`.

## Types

- **Avoid `any`.** `@typescript-eslint/no-explicit-any` is off for now, so
  nothing stops you; prefer `unknown` and narrow it.
- **Avoid casts.** Use a type annotation, a type guard or an assertion function.
  The dashboard bans `as T` (except `as const`) and a cast through `unknown`,
  `any` or `never`.
- **Never `as unknown as T` on a third-party API.** Where a structural type
  names the slice of a library's API that we use, cast with a single `as T`, so
  the compiler still checks the shape against the real type. A double cast on AG
  Grid's `GridApi` hid the removal of `api.getValue` in v33.
- **Brand values that must not mix.** Do not alias a primitive
  (`type Id = string`, banned in the dashboard). Use `newtype` from
  `enso-common/src/utilities/data/newtype`, or a branded intersection as in
  [`toast.ts`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/project-view/util/toast.ts).
- Prefer `interface` to `type` for object shapes, and mark interface properties
  `readonly` (dashboard lint).
- Make a switch over a union exhaustive. Lint checks it in the dashboard
  (`switch-exhaustiveness-check`); elsewhere end with `assertNever(x)`.
- Write optional fields as `x?: T | undefined`. `exactOptionalPropertyTypes` is
  on (root `tsconfig.json`), so `x?: T` refuses an explicit `undefined`.

## Error handling

- **Expected, recoverable failures return a `Result`** from
  [`enso-common/src/utilities/data/result`](https://github.com/jdunkerley/enso/blob/develop/app/common/src/utilities/data/result.ts):
  `Ok(value)` or `Err(error)`. Callers test `result.ok`. Add context with
  `withContext`, and log with `logIfError`.
- **Bugs throw.** Use `assert`, `assertDefined` and `assertNever` from
  `ydoc-shared/util/assert` (re-exported as `@/util/assert`).
- **Tell the user through a toast**, not the console alone: in the GUI,
  `useToast.error()` from `@/util/toast`, whose `reportError` logs a
  `ResultError` and shows it.
- **Do not leave promises floating.** Await them, or handle their rejection. The
  dashboard and the Playwright tests enforce this
  (`@typescript-eslint/no-floating-promises`).
- Do not commit `console.debug` or `console.trace` (`no-restricted-properties`;
  the dashboard bans all of `console`).

## Doc comments

ESLint applies `eslint-plugin-jsdoc`'s `recommended-typescript` set to every
TypeScript file:

- **Exported functions, classes and methods need a JSDoc comment**
  (`jsdoc/require-jsdoc`, `publicOnly`). The dashboard also requires one on
  every interface, type alias and enum, exported or not.
- **No types in JSDoc** (`jsdoc/no-types`). TypeScript has them.
- `@param` and `@returns` are optional (`jsdoc/require-param` and
  `jsdoc/require-returns` are off). Add them only when they say something the
  signature does not.
- **Start each file with `/** @file … */`.** Lint requires it in the dashboard
  (`jsdoc/require-file-overview`), except in `index.ts`; most files elsewhere
  have one too. Keep it to a line or two, and put the detail on the main export.
- Say what the thing _is_, not how it is used or how it is implemented. Do not
  repeat what the name says. Do not describe history ("no longer…"), except as a
  warning not to repeat a mistake.

```ts
/** Button props a group can set for all of its buttons. A button's own props win. */
export interface ButtonGroupSharedProps {
  readonly variant?: ButtonVariants['variant'] | undefined
  readonly isDisabled?: boolean | undefined
}
```

## Other comments

- **Source notes** hold a longer explanation once, where several places need it.
  Write the note as `Note [Some Title]`, and point at it with
  `// Note [Some Title]`. See
  [`secretsKey.ts`](https://github.com/jdunkerley/enso/blob/develop/app/electron-client/src/secretsKey.ts).
- `TODO:` comments say what is missing and why; link the issue if there is one.
- Commented-out code needs a reason, or should be deleted.

## Tests

Unit tests use Vitest, named `<name>.test.ts`, in a folder beside the code:
`__tests__/` almost everywhere, `__test__/` in `app/common`. The GUI's
Playwright suite is in `app/gui/integration-test/`. The
[Vue Style Guide](Style-Guide-Vue#testing-a-component) has the details.
