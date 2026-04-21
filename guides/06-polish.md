# Production Polish: Performance, Accessibility, And QA

## Route Here When

- The feature basically works and now needs to be fast, resilient, and accessible.
- The page is media-heavy, animation-heavy, or script-heavy.
- You need a review checklist for a scrollytelling page before shipping.

## Derived From

- SvelteKit performance docs
- SvelteKit images docs
- Accessibility docs
- `prefersReducedMotion`
- Link options
- Testing docs

## Performance Priorities

- Optimize assets before micro-optimizing component code.
- Heavy images and video are usually the first bottleneck on story pages.
- Use dynamic import for code that is only needed in a later chapter or interaction branch.
- Minimize third-party scripts; they compete with your story code for main-thread time.
- Prefer CSS or browser-native animation paths over JavaScript frame loops when possible.

## Motion Safety

- Respect `prefersReducedMotion`.
- Reduce travel distance, parallax depth, and auto-playing transitions for motion-sensitive users.
- Make sure essential content still works when motion is reduced or disabled.

## Navigation And Accessibility

- Give every route a unique `<title>` using `<svelte:head>`.
- Be careful with `data-sveltekit-keepfocus`; it should only be used when retaining focus is clearly correct.
- Be careful with `data-sveltekit-noscroll`; unexpected scroll retention can confuse users.
- Ensure story steps are understandable without relying only on motion cues.

## Media Hygiene

- Reserve space for images and video to avoid layout shift.
- Use responsive image sizes for large visuals.
- Lazy-load below-the-fold media when it does not block the story.
- Strip unnecessary audio tracks from muted videos and compress source files aggressively.

## Integration Hygiene

- Audit teardown paths for observers, map instances, render loops, and event listeners.
- Confirm browser-only libraries do not break SSR.
- Resize imperative visualizations when their container changes.

## QA Checklist

- Test reduced-motion mode.
- Test narrow mobile layouts and touch scrolling.
- Test slow-network loading behavior for images and video.
- Test route transitions with browser back and forward.
- Test with JavaScript disabled if any part of the page claims to be static or prerender-safe.
- Test keyboard navigation and focus order through the story.

## Practical Exit Criteria

- First screen renders with stable layout.
- Story remains understandable if motion is toned down.
- Route changes preserve or reset state intentionally, not accidentally.
- Media loading strategy matches the narrative priority of each asset.
- Third-party libraries clean up after themselves.
