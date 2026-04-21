# Maps And Imperative Library Integrations

## Route Here When

- The task uses Mapbox, Leaflet, D3, Three, WebGL, charting libraries, or any package that directly manipulates the DOM.
- The library needs `window`, `document`, a canvas context, or a mounted element.
- The page has a map or custom renderer that must react to Svelte state.

## Derived From

- `{@attach ...}`
- `use:`
- `bind:this`
- `$effect`
- `onMount`
- SvelteKit FAQ: client-side libraries accessing `document` or `window`

## Important Scope Note

The source docs do not contain a dedicated map guide. This guide is an applied reading of Svelte's generic DOM-integration, attachment, and client-only-library patterns for map and visualization work.

## Preferred Integration Model

Prefer attachments in modern Svelte when you control the integration.

- Attachments are reactive and composable.
- Actions run once and do not automatically rerun when their argument changes.
- If a third-party library already ships an action, use it. Otherwise, attachments are usually the better default in Svelte 5.

## Mounting A Library

- Create the element with standard Svelte markup.
- Capture the element with an attachment or `bind:this`.
- Perform one-time setup only after the element exists.
- Return cleanup so the map, chart, observer, or renderer is disposed correctly.

## Updating Without Recreating

- Keep expensive setup separate from cheap updates.
- Inside the attachment, use a child `$effect` for reactive updates that should mutate the existing instance.
- This is the key pattern for maps, tooltips, charts, and WebGL scenes.

## Browser-Only Code

- If the package touches `window` or `document` on import, guard it with a `browser` check or import it inside `onMount`.
- If the package is side-effect free, a static import may still be fine because the server build can tree-shake it out.
- Do not disable SSR for an entire app just because one visualization is client-only; isolate the client-only part instead.

## Maps And Charts

- Give the library a stable host element.
- Feed it compact reactive inputs such as bounds, selected feature id, filters, chapter id, or normalized progress.
- Resize explicitly when the container changes size; many libraries need an update or invalidate call.
- Keep geodata loading and transformation outside the rendering attachment when possible.

## Scroll-Driven Imperative Scenes

- Let Svelte own narrative state and scroll progress.
- Let the library own rendering details.
- Translate story progress into a small update API: `setChapter`, `setProgress`, `focusFeature`, `resize`, `destroy`.
- If the scroll story uses a map, this guide is usually primary and `02-motion-scroll` is secondary.
- For chart-led scrollytelling, pair this with `data-scrollytelling-journalism` and drive the visualization with `chapter + step` rather than ad hoc DOM handlers.

## Avoid

- Do not recreate the library instance every time reactive state changes.
- Do not import browser-only packages at module scope unless you know they are side-effect free.
- Do not mix Svelte DOM animation and library-controlled DOM animation on the same element tree without a clear boundary.
- Do not hide memory leaks in longform pages; teardown matters because these pages stay open for a long time.

## When To Pair This Guide

- Pair with `02-motion-scroll` for scroll-linked updates.
- Pair with `03-media` for canvas-heavy or mixed-media scenes.
- Pair with `05-sveltekit-routing-data` if map state or selected features live in the URL or route data.
- Pair with `data-scrollytelling-journalism` when the page structure and editorial logic are centered on step-driven charts.
