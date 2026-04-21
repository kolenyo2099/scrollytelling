# SvelteKit Routing, Data, And State

## Route Here When

- The task involves `+page`, `+layout`, `load`, APIs, CMS content, route params, query params, or navigation.
- The story spans multiple routes or needs route-aware transitions.
- You need to choose between SSR, CSR, and prerendering.

## Derived From

- `load`
- Page options: `prerender`, `ssr`, `csr`
- `$app/navigation`
- `$app/state`
- Link options
- Shallow routing
- Snapshots
- Accessibility and performance sections

## Rendering Model

Start with normal SvelteKit defaults unless you have a hard reason not to.

- Use SSR by default for editorial and story pages.
- Use prerender for fully static narratives where every user should get the same initial HTML.
- Use `ssr = false` only when a page truly cannot render on the server.
- Use `csr = false` only for pages that work without JavaScript; this is rare for scrollytelling.

## Loading Data

- Use server `load` when you need databases, private secrets, or filesystem access.
- Use universal `load` when the client can fetch the data directly and no secrets are involved.
- Remember that layout and page `load` functions run concurrently unless you intentionally chain them with `await parent()`.
- Use SvelteKit's provided `fetch`, not browser `fetch`, inside `load`.

## URL And Page State

- Put shareable or reload-safe state in the URL.
- Put disposable navigation state in snapshots or shallow-routing page state.
- Read current route information from `$app/state` `page`.
- When using `$app/state`, derive from `page` with runes. Legacy `$:` syntax will not stay updated.

## Navigation Behavior

- Use `goto` for programmatic navigation.
- Use `invalidate` or `invalidateAll` when route data must refresh.
- Use `preloadData` or `data-sveltekit-preload-data` to make likely next steps feel instant.
- Use `data-sveltekit-noscroll` and `data-sveltekit-keepfocus` sparingly; both can conflict with user expectations.

## State Preservation

- SvelteKit preserves layout and page component instances across navigation when possible.
- Compute values from `data` reactively, because top-level script code does not rerun on every navigation.
- If a route change should fully reset a scene, wrap it in `{#key page.url.pathname}` or reset it in `afterNavigate`.

## Shallow Routing

- Use `pushState` or `replaceState` when the story needs history entries without full navigation.
- This is useful for lightboxes, detail overlays, or chapter drawers that should close on browser back.
- `page.state` is client-side and ephemeral; it is empty during SSR and on a fresh page load before navigation.

## Scrollytelling Patterns

- Single longform page with static content: prerender is often a strong default.
- Longform page with CMS content and heavy assets: SSR or prerender plus client-side hydration is the normal path.
- Multi-chapter narrative with route transitions: use normal routing, preload likely next chapters, and coordinate motion with `onNavigate`.
- Story filters or chapter selectors that must survive reload: store them in search params.

## Avoid

- Do not turn the whole app into an SPA to work around one browser-only library.
- Do not put database access in `.svelte` files.
- Do not assume `load` reruns unless its tracked inputs changed or you invalidated it.
- Do not rely on layout `load` for auth or freshness-sensitive logic unless you understand rerun behavior.

## When To Pair This Guide

- Pair with `02-motion-scroll` for route transitions and chapter progress behavior.
- Pair with `03-media` for image-heavy and video-heavy pages.
- Pair with `06-polish` before shipping.
