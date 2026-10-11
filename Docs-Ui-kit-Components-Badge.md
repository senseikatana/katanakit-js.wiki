# Badge

`useBadge(options)` creates a `<span class="kk-badge">`; `useBadgeClass(options)`
returns the classes for SSR markup.

## Variants

<div ref="badges" class="kk-demo-row"></div>

```ts
import { useBadge } from "@katanakit/ui";

row.append(
  useBadge({ label: "Draft" }),
  useBadge({ label: "Info", variant: "info" }),
  useBadge({ label: "Paid", variant: "success" }),
  useBadge({ label: "Pending", variant: "warning" }),
  useBadge({ label: "Failed", variant: "danger" }),
);
```

## Options

| Option    | Type                                                        | Default     | Notes             |
| --------- | ----------------------------------------------------------- | ----------- | ----------------- |
| `label`   | `string`                                                    | `""`        | Badge text.        |
| `variant` | `"neutral" \| "info" \| "success" \| "warning" \| "danger"` | `"neutral"` | Semantic color.    |

::: tip Dark mode
Variants use KatanaKit palette tokens, so they invert automatically with
`data-theme="dark"` (toggle the site theme to see it).
:::
