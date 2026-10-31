# Services

Every service in KatanaKit follows the same architecture: a small public API
over a **pure core**, with the runtime I/O isolated behind it and SSR guards
where the browser or Node/Bun is touched. Two public shapes exist, and both are
re-exported as `use*` helpers from the package root:

- **Singleton facade classes** — every `src/core/services/` module is one:
  `FormatterService`, `UnitConverterService`, `CurrencyConverterService`,
  `LoggerService`, `DatesService`, `FetchApiManager`, … expose `use*` methods
  and a `getInstance()` accessor (plus `create()` where dependencies are
  injected). [Service architecture](Docs-Explanation-Service-architecture) explains
  the pattern vocabulary and the `use*` vs `on*` naming rule.
- **Function modules with strategies** — the infrastructure modules (DOM,
  storage, theme, viewport, observer and friends) ship standalone `use*`
  functions; behavior is swapped through strategy objects (for example,
  `LocalStorageStrategy`, `SessionStorageStrategy` and `MemoryStorageStrategy`
  behind the storage API).

```ts
// Class-based facade
import { FetchApiManager } from "katanakit-js";

const api = FetchApiManager.getInstance();
api.useGetApi("pokeapi", "pokemonById", { params: { id: 25 } });

// Function module — same contract, no instance
import { useGetApi } from "katanakit-js";

useGetApi("pokeapi", "pokemonById", { params: { id: 25 } });
```

The [API Reference](https://senseikatana.com/en/docs/api/) is generated from the source; the pages below are
the hand-written reference companion: an overview paragraph, a quick example
and one section per method with runnable examples.

## Core

| Service                                        | Description                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------ |
| [HTTP Client](Docs-Guides-Services-Http-client)     | Register APIs, build URLs and call every HTTP method with Safe Results.  |
| [Logger](Docs-Guides-Services-Logger)               | Log at every level with a small, replaceable logger and table output.    |
| [Storage](Docs-Guides-Services-Storage)             | Typed local and session storage with an SSR-safe in-memory fallback.     |
| [DOM](Docs-Guides-Services-Dom)                     | SSR-safe DOM queries, element creation, attributes, classes and scroll.  |
| [Reactive](Docs-Guides-Services-Reactive)           | Signals, effects, memos and toggles for reactive state.                  |
| [Formatter](Docs-Guides-Services-Formatter)         | Locale-aware number, currency and date formatting.                       |
| [Converter](Docs-Guides-Services-Converter)         | Unit conversions for temperature, distance and weight.                   |
| [Currency Conversion](Docs-Guides-Currency)         | Convert amounts against ECB reference rates, with pluggable providers.  |
| [Error Helpers](Docs-Guides-Services-Error-helpers) | Attempt, JSON parsing, normalize and serialize for unknown throws.       |
| [Generator](Docs-Guides-Services-Generator)         | IDs, slugs, tokens and other generated values with zero dependencies.    |
| [Dates](Docs-Guides-Services-Dates)                 | Temporal-based date math: now, add or subtract days, boundaries.         |
| [Geometry](Docs-Guides-Services-Geometry)           | Area, perimeter and volume helpers with formatted output.                |
| [Timing](Docs-Guides-Services-Timing)               | Delays, intervals, debounce, throttle and retry helpers.                 |
| [Viewport](Docs-Guides-Services-Viewport)           | Viewport size, scroll position, media queries and prefers-* state.       |
| [Observer](Docs-Guides-Services-Observer)           | Create and manage Intersection, Resize and Mutation observers.           |
| [Worker](Docs-Guides-Services-Worker)               | Spawn workers, run functions off-thread and manage worker pools.         |

## Platform

| Service                                        | Description                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------ |
| [Theme](Docs-Guides-Services-Theme)                 | Dark and light mode with persistence, system preference and DOM sync.    |
| [Astro Adapter](Docs-Guides-Services-Astro-adapter) | Typed static paths and service access from Astro pages and endpoints.    |
| [RSS](Docs-Guides-Services-Rss)                     | Build RSS endpoints and parse feeds for content channels and embeds.     |
| [SEO](Docs-Guides-Services-Seo)                     | Generate HTML head and Open Graph tags from a single flat config.        |

## Integrations

| Service                                        | Description                                                       |
| ---------------------------------------------- | ----------------------------------------------------------------- |
| [Nuxt Adapter](Docs-Guides-Services-Nuxt-adapter)   | Nuxt composables and server-plugin helpers for the HTTP client.   |
| [Vue Adapter](Docs-Guides-Services-Vue-adapter)     | Vue reactivity wrappers around the HTTP client and query cache.   |
| [Express Server](Docs-Guides-Services-Express-server) | Start an Express server with the toolkit defaults and API config. |
