# Vue Style Guide

The IDE's GUI (`app/gui`) is Vue 3 throughout. Prettier
([`.prettierrc.yaml`](https://github.com/jdunkerley/enso/blob/develop/.prettierrc.yaml))
and ESLint
([`eslint.config.mjs`](https://github.com/jdunkerley/enso/blob/develop/eslint.config.mjs))
are the authority on layout and most rules. This page covers what they leave
open, and the conventions the code follows. For TypeScript in general, see
[TypeScript Style Guide](Style-Guide-Typescript); for where the GUI's parts sit,
see [IDE Architecture](IDE-Architecture#inside-the-gui).

```bash
corepack pnpm format                              # prettier, whole repo
corepack pnpm --filter enso-gui lint              # eslint --max-warnings=0
corepack pnpm --filter enso-gui typecheck         # vue-tsc, both tsconfigs
corepack pnpm --filter enso-gui test:unit         # vitest
corepack pnpm --filter enso-gui test:integration  # playwright
```

`lint` fails on a warning as it would on an error.

## Formatting traps

- `.vue` files skip `prettier-plugin-organize-imports`: on Linux it corrupts
  SFCs silently (#19). Nothing sorts or prunes an SFC's imports for you. Keep
  them in the plugin's order by hand: sorted by path, so `#/…`, `$/…`, `@/…`,
  then packages, then relative paths (as in
  [`DriveView.vue`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/dashboard/layouts/DriveView.vue)).
  ESLint's `@typescript-eslint/no-unused-vars` catches leftovers.
- `prettier-plugin-tailwindcss` sorts the `class` attributes in templates.

## Single-file components

- **`<script setup lang="ts">`**, always (all but a handful of the GUI's SFCs).
  A plain `<script lang="ts">` block is added only for module-level exports
  beside it, as in
  [`SvgIcon.vue`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/project-view/components/SvgIcon.vue).
- **Block order is script, template, style.** `vue/block-order` only requires
  style last; script first is the convention.
- **Start the script with a `@file` comment** saying what the component is. Lint
  requires it only in the dashboard's `.ts` files, but the components keep it
  too.
- **File names are PascalCase** (`AssetVersionList.vue`) and so are the tags in
  templates (`<VisualTooltip>`). Every `.vue` file in `src/` follows this.
  `vue/multi-word-component-names` is off only for the shared primitives in
  `src/components/*/` (`Button`, `Text`, `Dialog`): they are always imported,
  never registered globally.
- **Attributes and events are camelCase in templates:** `:isDisabled`,
  `@update:modelValue`. `vue/attribute-hyphenation` and
  `vue/v-on-event-hyphenation` are both set to `never`.
- `v-html` needs an `eslint-disable` comment for `vue/no-v-html`, with a reason.

## Props, emits and models

Declare everything by type, never by runtime object, as
[`VersionTag.vue`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/versions/VersionTag.vue)
does:

```ts
const { tooltip, class: className } = defineProps<{
  /** The tooltip's text; the `tooltip` slot gives other content. */
  tooltip?: string | undefined
  class?: string | undefined
}>()
```

- **Optional props are `?: T | undefined`.** `vue/require-default-prop` is off:
  the type already says the prop may be absent.
- **Defaults:** destructure with a default (`alt = ''`, in
  [`Icon.vue`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/components/Icon/Icon.vue)),
  or use `withDefaults`. `vue/no-required-prop-with-default` flags a prop that
  is both required and defaulted.
- **Boolean props need an explicit `undefined` default** when "not set" differs
  from `false`. Vue casts an absent `boolean` (or `string | false`) prop to
  `false`. See the `withDefaults` block in `Button.vue`.
- **Prop names follow the primitives' spelling:** `isDisabled`, `isLoading`,
  `testId`, `class` and `*Class`.
- **Emits are typed tuples:** `defineEmits<{ change: [selected: boolean] }>()`.
  Every `defineEmits` in `src/` uses this form.
- **An action whose result matters is a prop, not an event.** `Button` takes
  `onPress` as a prop, so it can show a loader while a returned promise is
  pending. `@press="…"` still binds it.
- **`defineModel` for two-way state:**
  `defineModel<boolean>('open', { default: false })` (as in
  [`Dialog.vue`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/components/Dialog/Dialog.vue)),
  or `{ required: true }`. Callers write `v-model:open`.

## Where a component goes

| Alias | Folder              | Put here                                        |
| ----- | ------------------- | ----------------------------------------------- |
| `$/`  | `src/`              | Anything shared; primitives in `src/components` |
| `@/`  | `src/project-view/` | Code that needs an open project                 |
| `#/`  | `src/dashboard/`    | The drive and settings only                     |

- When in doubt, it is shared: put it under `src/`.
- **Nothing outside `src/dashboard/` may import `#/…`**, except the entries of
  `DASHBOARD_IMPORT_ALLOWLIST` in `eslint.config.mjs`. `no-restricted-imports`
  enforces it. Never add to the list: move the code to `src/` instead.
- A shared primitive gets its own folder: the SFCs, a `variants.ts` with its
  styles, and `__tests__/`. See
  [`src/components/CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/components/CLAUDE.md).
- Components under `project-view/components/visualizations/` are compiled as
  custom elements (`vite.config.ts`). They run in a shadow DOM, so global
  Tailwind classes do not reach them.

## State

There is no Pinia, whatever `src/project-view/stores/README.md` says.

- **Context stores:** `createContextStore` (`@/providers`, in
  [`project-view/providers/index.ts`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/project-view/providers/index.ts))
  wraps a factory and returns a provide/inject pair. Each providing component
  gets its own instance.

  ```ts
  export const [provideButtonGroup, injectButtonGroup] = createContextStore(
    'ButtonGroup',
    (shared: MaybeRefOrGetter<ButtonGroupSharedProps>) => shared,
  )
  ```

  `inject…(true)` returns `undefined` when nothing provides the store, instead
  of throwing.

- **App-wide singletons** that non-component code must reach use
  `createGlobalState` from `@vueuse/core`: the toasts (`$/providers/toasts`),
  the modal stack (`$/providers/modals`), the text store. Toasts and modals are
  not components you mount: call `useToast()` or `useModals().open(...)`.
- **Backend data** goes through vue-query, over the options defined once in
  `src/utils/backendQuery.ts`. Do not call `useQuery` with a literal key.
- Import `proxyRefs` from `$/utils/reactivity`, not from `vue`
  (`no-restricted-imports`).

## Styling

Two styles live side by side. Follow the one around you.

- **Shared components and the dashboard use Tailwind.** Build class lists with
  `tv` from `$/utils/style/tailwindVariants`, in the primitive's `variants.ts`
  or at the top of the script (as in `VersionTag.vue`). State variants
  (`selected:`, `pressed:`, `placement-*:`) match the `data-*` attributes the
  primitives set; they are defined in `STATE_VARIANTS` in
  [`tailwind.config.ts`](https://github.com/jdunkerley/enso/blob/develop/app/gui/tailwind.config.ts),
  whose order decides which state wins.
- **The project view uses `<style scoped>`** (129 of its 160 SFCs), with plain
  CSS and its custom properties.
- **Colours and fonts are tokens.** The project view's are in
  [`project-view/assets/base.css`](https://github.com/jdunkerley/enso/blob/develop/app/gui/src/project-view/assets/base.css)
  (`--color-text`, `--font-mono`, `--node-base-height`, …). The dashboard's are
  in `src/dashboard/tailwind.css`. `tailwind.config.ts` maps them to Tailwind
  colours (`text-primary`, `bg-background`, `text-danger`). Do not hard-code a
  colour that a token already names.

## Icons

- The only icon names are the `<symbol id>`s in
  `src/project-view/assets/icons.svg`, typed as `Icon` in the generated
  `@/util/iconMetadata/iconName`. An unknown name renders a "missing" glyph, so
  grep for it first.
- Use `$/components/Icon/Icon.vue` (`icon`, `size`, `color`, and `alt`; without
  `alt` it is decorative), or `SvgIcon` in the project view.
- To add one, draw it to the [Icons Style Guide](Style-Guide-Icons), add the
  `<symbol>`, and run `corepack pnpm --filter enso-gui run generate-icons`.

## Text

- Put user-visible strings in
  [`app/common/src/text/english.json`](https://github.com/jdunkerley/enso/blob/develop/app/common/src/text/english.json).
  Group keys with a dotted prefix (`assetVersions.removeTag`).
- In a component: `const { getText } = useText()` (`$/providers/text`), then
  `getText('key')`. `TextId` is typed from the JSON, so a missing key fails
  `typecheck`.
- Placeholders are `$0`, `$1`, …. A key that takes any must also be listed with
  its argument types in `PlaceholderOverrides` in
  [`app/common/src/text.ts`](https://github.com/jdunkerley/enso/blob/develop/app/common/src/text.ts).
- Playwright reads the compiled text, so after adding a key run
  `corepack pnpm --filter enso-common run compile`.

## Accessibility

No ESLint rule checks accessibility. Instead:

- Build on the primitives, which use Reka UI for focus, keyboard, dismissal and
  ARIA. Give an icon-only `Button` an `aria-label`; it becomes the tooltip.
- Form inputs carry `aria-invalid` and `aria-describedby` from `useField`.
- `integration-test/dashboard/accessibility.spec.ts` runs axe-core (WCAG 2.0 to
  2.2, A and AA) against a checked-in baseline, and fails on any new violation.

## Testing a component

- **Unit tests (Vitest, jsdom)** sit in a `__tests__/` folder beside the code,
  named `<Name>.test.ts`. Mount through `mountWithProviders` from
  `$/utils/testing/mountWithProviders`; the primitives use the lighter helper in
  `src/components/__tests__/`. Drive them with `@testing-library/user-event`,
  and test roles, keyboard, focus and Escape, not only what renders.
- **Integration tests (Playwright)** are in
  [`app/gui/integration-test/`](https://github.com/jdunkerley/enso/tree/develop/app/gui/integration-test),
  split into `dashboard/` and `project-view/`. Every Playwright call must be
  awaited (`@typescript-eslint/no-floating-promises`). Locate by role,
  accessible name, text or `data-testid`, never by styling class. Take
  screenshots with `expectScreenshot` from `screenshot.ts`, which compares only
  on Linux. Its
  [`CLAUDE.md`](https://github.com/jdunkerley/enso/blob/develop/app/gui/integration-test/CLAUDE.md)
  has the rest.
