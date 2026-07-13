# Component Library

A Vue 3 component library and interactive playground built with [Histoire](https://histoire.dev). Each component is built from Figma designs with all variants and properties mapped 1:1.

---

## Stack

| Tool | Purpose |
|------|---------|
| Vue 3 + TypeScript | Component framework |
| Vite | Build tool |
| Histoire | Component playground (like Storybook, Vue-native) |
| SCSS | Scoped component styles |
| pnpm | Package manager |

---

## Quick Start

```bash
pnpm install
pnpm story:dev     # Open playground at http://localhost:6006
```

---

## Commands

| Command | Description |
|---------|-------------|
| `pnpm story:dev` | Start Histoire dev server (localhost:6006) |
| `pnpm story:build` | Build static playground into `.histoire/dist/` |
| `pnpm story:preview` | Preview the built static site locally |
| `pnpm dev` | Start the basic Vite app (localhost:5173) |
| `pnpm build` | Build the Vite app |

---

## Sharing / Deployment

Histoire produces a **fully static site** at `.histoire/dist/` after `pnpm story:build`. Deploy that folder to any static host:

### Vercel (recommended)

1. Push this repo to GitHub
2. Import the repo at [vercel.com](https://vercel.com)
3. Set:
   - **Build command:** `pnpm story:build`
   - **Output directory:** `.histoire/dist`
4. Deploy — Vercel auto-redeploys on every push to `main`

### Netlify

1. Connect repo at [netlify.com](https://netlify.com)
2. Build command: `pnpm story:build`
3. Publish directory: `.histoire/dist`

### Surge (instant one-off share)

```bash
pnpm story:build
npx surge .histoire/dist
```

Outputs a public URL immediately. No account needed for first use.

---

## Project Structure

```
test-components/
├── src/
│   ├── components/              # All UI components live here
│   │   └── checkbox/
│   │       ├── Checkbox.vue         # Component implementation
│   │       └── Checkbox.story.vue   # Histoire stories (all variants)
│   ├── tokens/
│   │   └── tokens.scss          # Design tokens as CSS custom properties
│   ├── histoire.setup.ts        # Global Histoire setup (imports tokens)
│   ├── App.vue                  # Basic Vite app entry (for pnpm dev)
│   └── main.ts                  # Vite app entry point
├── histoire.config.ts           # Histoire configuration
├── vite.config.ts               # Vite + Histoire plugin config
├── tsconfig.json
└── package.json
```

---

## Design Tokens

All design values from Figma live in `src/tokens/tokens.scss` as CSS custom properties. They are imported globally via `src/histoire.setup.ts`.

```scss
/* src/tokens/tokens.scss */
:root {
  --color-input-border-rest: #cbd5e1;
  --color-input-checked-bg: #0284c7;
  /* ... */
}
```

Components reference tokens via `var(--token-name)`. To update a color across all components, change it once in `tokens.scss`.

---

## Adding a New Component

### 1. Create the component folder

```
src/components/my-component/
├── MyComponent.vue
└── MyComponent.story.vue
```

### 2. Implement the component (`MyComponent.vue`)

```vue
<script setup lang="ts">
// Export types so stories and consumers can import them
export type MyVariant = 'primary' | 'secondary'

const props = withDefaults(defineProps<{
  variant?: MyVariant
  label?: string
}>(), {
  variant: 'primary',
  label: 'Button',
})
</script>

<template>
  <button class="my-component" :class="`my-component--${variant}`">
    {{ label }}
  </button>
</template>

<style lang="scss" scoped>
@use '../../tokens/tokens.scss';

.my-component {
  /* use tokens */
  color: var(--color-input-text-value-rest);
}
</style>
```

### 3. Write the Histoire story (`MyComponent.story.vue`)

```vue
<script setup lang="ts">
import { reactive } from 'vue'
import MyComponent from './MyComponent.vue'
import type { MyVariant } from './MyComponent.vue'

const state = reactive({
  variant: 'primary' as MyVariant,
  label: 'Button',
})
</script>

<template>
  <Story title="Category/MyComponent">
    <Variant title="Playground">
      <template #controls>
        <HstSelect v-model="state.variant" title="variant"
          :options="[
            { label: 'primary', value: 'primary' },
            { label: 'secondary', value: 'secondary' },
          ]"
        />
        <HstText v-model="state.label" title="label" />
      </template>

      <div style="padding: 32px;">
        <MyComponent :variant="state.variant" :label="state.label" />
      </div>
    </Variant>

    <Variant title="All Variants">
      <div style="display: flex; gap: 16px; padding: 32px;">
        <MyComponent variant="primary" label="Primary" />
        <MyComponent variant="secondary" label="Secondary" />
      </div>
    </Variant>
  </Story>
</template>
```

Histoire auto-discovers any `*.story.vue` file — no registration needed.

---

## Modifying an Existing Component

### Changing a prop
1. Update the `defineProps` type in `ComponentName.vue`
2. Update the `withDefaults` defaults if needed
3. Update the story controls in `ComponentName.story.vue` to expose the new prop

### Changing a visual (color, spacing, etc.)
- If the value is a design token → update `src/tokens/tokens.scss`
- If it's component-specific → update the `<style>` block in the `.vue` file

### Syncing with Figma
When Figma designs are updated:
1. Use the Figma MCP / Claude to pull new design context for the changed node
2. Compare SVG structure, colors, and layout against current implementation
3. Update the computed visual logic and SVG paths in the component

---

## Component Conventions

### File naming
- Component files: `PascalCase.vue` (e.g. `Checkbox.vue`)
- Story files: `PascalCase.story.vue` alongside the component
- Folder: `kebab-case/` matching the component name

### Props
- Export prop types from the component file so stories and consumers can import them
- Use `withDefaults` to define all defaults in one place
- Prop names match Figma property names exactly (makes Figma → code mapping clear)
- Interactive states (`hover`, `focus`) are handled by CSS natively; the `state` prop forces a visual state for demo/screenshot purposes

### Styling
- Always use `<style lang="scss" scoped>` — no global styles in components
- Import tokens at the top: `@use '../../tokens/tokens.scss';`
- Use CSS custom properties from tokens, never hardcode colors or spacing
- BEM naming: `.component__element--modifier`

### SVG icons / shapes
- Complex SVG shapes (from Figma) are rendered inline as `<svg>` in the template
- Visual variants (fill, opacity, paths) are driven by computed properties, not multiple static copies
- Do not use `<img src="...">` for Figma asset URLs — they expire in 7 days

### v-model
- Components that have a value use `v-model` via `modelValue` prop + `update:modelValue` emit
- Controlled only: no internal state management — the parent always owns the value

### Story structure (Histoire)
Each story should include:
1. **Playground** variant — all props exposed via controls panel
2. **All States/Variants** — static grid showing every combination
3. Additional variants for specific features (slots, sizes, etc.)

---

## Available Histoire Controls

| Control | Usage | When to use |
|---------|-------|-------------|
| `HstSelect` | Dropdown for string unions | `variant`, `size`, `state` props |
| `HstCheckbox` | Toggle for booleans | `showCaption`, `disabled` etc. |
| `HstText` | Text input | `label`, `placeholder` props |
| `HstNumber` | Number input | `count`, `max` props |
| `HstSlider` | Range slider | Numeric ranges |

---

## Components

| Component | Figma node | Props |
|-----------|-----------|-------|
| `Checkbox` | [590-247](https://www.figma.com/design/EJqVqwloKQ8dtXhwyg9pnv/Components?node-id=590-247) | `modelValue`, `state`, `label`, `showLabel`, `showCaption`, `showInfoTip`, `showLeadingSlot`, `showTrailingSlot` |
