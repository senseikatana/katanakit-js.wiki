# KatanaKit CSS

A lightweight, modular SCSS mini-framework. Design tokens, utility classes and layout mixins — zero runtime overhead.

## Why KatanaKit CSS?

KatanaKit CSS is a **pure SCSS** framework inspired by the utility-first approach of Tailwind CSS, but without a build pipeline you don't control. Everything is generated at compile time from `!default` design-token maps.

- **Design tokens** — fonts, spacing, radius, shadows, z-layers, durations and easings as SCSS maps, emitted as CSS custom properties.
- **Color system** — 6 palettes × 7 shades + special colors, with utility classes, hover variants and an automatic dark theme.
- **Layout mixins** — breakpoints (7 tiers, mobile-first), a full CSS Grid toolkit and flexbox helpers.
- **Utility classes** — spacing, sizing, flex, effects, typography and layout generated from maps.
- **`@apply`-style composition** — a tiny registry system so you can compose utilities inside your components.

## Quick install

```bash
npm install katanakit-js
```

```scss
// Full stylesheet (reset + tokens + utilities)
@use "katanakit-js/scss/main";

// Or compose your own from modules
@use "katanakit-js/scss/functions" as f;
@use "katanakit-js/scss/variables" as v;
@use "katanakit-js/scss/mixins" as m;
```

## Explore the framework

| Section         | Pages                                                                                                                                                                                |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Getting Started** | [Install and first styles](Docs-Ui-kit-Css-Getting-started)                                                                                                                         |
| **Integrations** | [Tailwind CSS & presets](Docs-Ui-kit-Css-Integrations-Tailwind)                                                                                                                      |
| **Foundations** | [Design Tokens](Docs-Ui-kit-Css-Core-Tokens) · [Colors](Docs-Ui-kit-Css-Core-Colors) · [Breakpoints](Docs-Ui-kit-Css-Core-Breakpoints) · [Dark Mode](Docs-Ui-kit-Css-Core-Dark-mode) · [@apply](Docs-Ui-kit-Css-Core-Apply) |
| **Mixins**      | [Grid](Docs-Ui-kit-Css-Mixins-Grid) · [Flexbox](Docs-Ui-kit-Css-Mixins-Flex)                                                                                                                 |
| **Utilities**   | [Spacing](Docs-Ui-kit-Css-Utilities-Padding) · [Display](Docs-Ui-kit-Css-Utilities-Display) · [Typography](Docs-Ui-kit-Css-Utilities-Typography) · [Effects](Docs-Ui-kit-Css-Utilities-Effects) · [Grid Classes](Docs-Ui-kit-Css-Utilities-Grid-classes) and 20 more |
| **Reference**   | [Functions](https://senseikatana.com/docs/ui-kit/css/reference/functions) · [API Reference](https://senseikatana.com/docs/ui-kit/css/reference/api-reference) · [Architecture](https://senseikatana.com/docs/ui-kit/css/reference/architecture)                            |
