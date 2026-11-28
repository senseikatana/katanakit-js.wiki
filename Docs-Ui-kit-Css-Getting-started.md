# Getting Started

This guide walks you through installing the `katanakit-js` SCSS framework and writing your first styles.

## Prerequisites

- **Node.js** >= 18
- **Dart Sass** (the `sass` npm package)

## Installation

```bash
npm install katanakit-js
```

### CDN (no install required)

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katanakit-js@latest/dist/styles.css" />
```

## Path 1: Full stylesheet

The simplest approach — import everything:

```scss
@use "katanakit-js/scss/main";
```

This emits:
- CSS reset (preflight)
- Design tokens as custom properties on `:root`
- Color utility classes (`.text-*`, `.bg-*`, `.border-*`, `.hover-*`)
- All opt-in utilities (sizing, flex, effects, layout, spacing)

## Path 2: Compose from modules

Import only what you need:

```scss
@use "katanakit-js/scss/functions" as f;
@use "katanakit-js/scss/variables" as v;
@use "katanakit-js/scss/mixins" as m;

.my-component {
  padding: v.spacing(4);
  border-radius: v.radius("lg");
  box-shadow: v.shadow("md");

  @include m.md {
    padding: v.spacing(8);
  }
}
```

## Compile

From your project root, with Dart Sass installed:

```bash
npx sass --load-path=node_modules --no-source-map --style=compressed \
  node_modules/katanakit-js/scss/main.scss dist/css/main.css
```

## Overriding tokens

Override any `!default` map before importing:

```scss
@use "katanakit-js/scss/variables" as v with (
  $spacing-scale: (
    "0": 0,
    "1": 0.5rem,
    "2": 1rem,
    "4": 2rem
  )
);
```

## Next steps

- [Tailwind CSS & presets](Docs-Ui-kit-Css-Integrations-Tailwind) — compose with Tailwind 4, FlyonUI or daisyUI
- [Design Tokens](Docs-Ui-kit-Css-Core-Tokens) — all token maps and access functions
- [Colors](Docs-Ui-kit-Css-Core-Colors) · [Dark Mode](Docs-Ui-kit-Css-Core-Dark-mode) — palettes and theming
- [Breakpoints](Docs-Ui-kit-Css-Core-Breakpoints) — responsive mixins
- [Grid](Docs-Ui-kit-Css-Mixins-Grid) · [Flexbox](Docs-Ui-kit-Css-Mixins-Flex) — layout mixins
- [Utilities](Docs-Ui-kit-Css-Utilities-Padding) — the class catalog
- [API Reference](https://senseikatana.com/docs/ui-kit/css/reference/api-reference) — every function, mixin and map
