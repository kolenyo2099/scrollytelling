# Motion, Scroll, And Sequencing

## Route Here When

- The story is driven by scroll progress.
- You need pinned sections, staged reveals, enter or exit motion, reordered cards, or page-to-page transitions.
- The task mentions springs, tweens, reduced motion, or syncing animation to route navigation.

## Derived From

- `transition:`, `in:`, `out:`, `animate:`
- `svelte/motion`
- `<svelte:window>`
- `tick`
- `onNavigate`, `afterNavigate`
- SvelteKit FAQ: view transitions API

## Motion Strategy

Use the lightest mechanism that fits the job.

- Use plain reactive state and CSS for most scroll-driven visuals.
- Use `transition:` when elements enter or leave the DOM.
- Use `animate:` only for reordering within keyed each blocks.
- Use `Spring` or `Tween` when abrupt state changes should feel continuous.
- Use view transitions for route-level continuity, not for every in-page effect.

## Scroll As State

- Bind or measure scroll position, then derive normalized progress values.
- Keep scroll math in one place and pass clean derived values into components.
- Prefer CSS `position: sticky` for pinned layouts and use Svelte state for scene progression.
- If you need to scroll on render, call `scrollTo()` in an effect; `bind:scrollY` does not scroll to its initial bound value.

## Enter, Exit, And Reorder

- Use `transition:` for reversible intro and outro motion.
- Use `in:` and `out:` when intro and outro should not reverse into each other.
- Favor CSS-backed transition functions over `tick` functions because they can run off the main thread.
- Use `animate:flip` or custom animation functions only when existing items change position.

## Smoothing And Scrubbing

- Use `Tween` for deterministic interpolation such as chapter progress bars or number counters.
- Use `Spring` when movement should feel physically eased or gesture-like.
- For scroll-linked visuals, keep raw scroll progress separate from smoothed visual progress.
- Respect `prefersReducedMotion` and reduce travel distance or disable non-essential animation.

## Measuring At The Right Time

- Use `tick` when layout must be measured after reactive updates land in the DOM.
- Use dimension bindings backed by `ResizeObserver` when the viewport or container size matters.
- Keep expensive measurement work centralized; do not scatter DOM reads across many effects.

## Route Transitions

- Use `$app/navigation` `onNavigate` with `document.startViewTransition` for page-to-page transitions.
- Keep the promise short; slow promises visibly stall navigation.
- Use `afterNavigate` if scene state should reset or resume after route changes.

## Recommended Patterns

- Scroll text drives scene index.
- Scene index derives content and classes.
- Motion layer consumes derived progress.
- Media or map layer reads only the progress it needs.
- In chart-led stories, let step activation update chapter state and keep chart logic behind a small update API.

## Avoid

- Do not use transitions for scroll-linked continuous animation; transitions are for DOM entry and exit.
- Do not use `animate:` for added or removed items; it only handles reordering.
- Do not ignore reduced motion on narrative pages; longform storytelling can become exhausting fast.
- Do not put expensive per-frame work in `tick`-based animation if CSS or a library can handle it more efficiently.

## When To Pair This Guide

- Pair with `03-media` for image and video stories.
- Pair with `04-imperative-integrations` for maps, charts, WebGL, or D3.
- Pair with `data-scrollytelling-journalism` for sticky chart chapters, narrative step rhythm, and step-driven chart scenes.
- Pair with `05-sveltekit-routing-data` for route transitions, preload behavior, or URL-driven chapters.
