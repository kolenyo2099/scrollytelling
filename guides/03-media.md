# Media, Images, Video, Canvas, And SVG

## Route Here When

- The task is centered on images, video, audio, canvas, or SVG.
- You need responsive media, video state bindings, image optimization, or canvas drawing.
- The page is visually driven and asset performance matters.

## Derived From

- `bind:` for `<img>`, `<video>`, `<audio>`, dimensions, and `bind:this`
- `$effect` canvas examples
- Attachments with `<canvas>`
- SvelteKit images and performance docs

## Images

- Use `@sveltejs/enhanced-img` for static image assets that are available at build time.
- Use a CDN-based approach for CMS-driven or otherwise dynamic images.
- Provide `alt` text, and keep width and height stable to avoid layout shift.
- Specify `sizes` for large editorial images so smaller devices fetch smaller variants.
- For critical images, prefer `fetchpriority="high"` and avoid lazy loading.

## Video And Audio

- Use media bindings when playback state must be part of the story state.
- `currentTime`, `paused`, `duration`, and media dimensions are directly bindable on audio and video.
- For scroll-scrubbed media, map story progress to media state carefully and clamp values.
- Optimize videos aggressively; longform story pages often fail because the video pipeline is too heavy, not because the Svelte code is wrong.

## Canvas

- Get the element with `bind:this` or an attachment.
- Initialize long-lived canvas setup once.
- Use effects for redraws when reactive inputs change.
- Use dimension bindings or `ResizeObserver`-backed measurements to keep the canvas responsive.
- Prefer one drawing effect that reads a compact state object over many effects touching the same canvas.

## SVG

- For ordinary SVG scenes, use normal Svelte markup and reactive attributes.
- If the tag name itself is dynamic, use `<svelte:element>` with the SVG namespace.
- SVG works especially well for annotation layers, path reveals, and label overlays because it stays declarative.

## Responsive Visuals

- Use container measurements rather than hard-coded viewport assumptions.
- Intrinsic media dimensions and element dimension bindings are useful inputs for layout math.
- Remember that CSS transforms do not trigger `ResizeObserver`; measure the underlying box, not the transformed appearance.

## Media For Scrollytelling

- Images: best for chaptered reveals, fades, swaps, and parallax-like layouts.
- Video: best when the scene needs continuous time-based motion.
- Canvas: best when every frame depends on state and the DOM would be too expensive.
- SVG: best when you need semantic vector shapes, annotations, and labelable layers.

## Avoid

- Do not let images or video determine layout only after they load.
- Do not redraw canvas from multiple competing effects.
- Do not use build-time image tooling for assets that only exist at runtime.
- Do not ignore mobile sizes; scrollytelling pages often break first on image weight and aspect ratio handling.

## When To Pair This Guide

- Pair with `02-motion-scroll` for scroll-scrubbed scenes and staged reveals.
- Pair with `04-imperative-integrations` when canvas, WebGL, or a third-party renderer owns the drawing loop.
- Pair with `06-polish` for asset budgets, lazy loading, and accessibility review.
