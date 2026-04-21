# Svelte Core For Interactive Pages

## Route Here When

- The task is mainly about component structure, local state, reactive calculations, control flow, snippets, events, or bindings.
- The page is interactive, but not primarily about routing, maps, or asset pipelines.
- You need to decide how to model story state before you touch animation or data loading.

## Derived From

- `.svelte files`
- `$state`, `$derived`, `$effect`, `$props`, `$bindable`
- Basic markup, `{#if}`, `{#each}`, `{#key}`, `{#await}`, `{#snippet}`, `{@render}`
- `bind:`
- `<svelte:window>`, `<svelte:document>`, `<svelte:body>`, `<svelte:head>`
- Context
- Lifecycle hooks

## Default Mental Model

Treat the story as reactive state, not as imperative DOM code.

- Use `$state` for mutable story state such as active step, hovered item, selected chapter, scrub progress, or UI mode.
- Use `$derived` for values that can be computed from other state such as normalized progress, current caption, visible annotation set, or section classes.
- Use `$effect` only for true side effects: measuring DOM, talking to third-party libraries, drawing to canvas, or syncing to browser APIs.

## Core Patterns

### 1. Story State

- Keep the smallest possible source of truth.
- Derive presentation state instead of duplicating it.
- Prefer one top-level state object per story or scene, then pass smaller pieces down as props.

### 2. Scene Switching

- Use `{#if}` and `{#each}` for normal story branching.
- Use `{#key}` when a scene must fully reset and remount after a value changes.
- Use `{#await}` only when a component genuinely renders loading, success, and failure states.

### 3. Reusable Story Fragments

- Use snippets when multiple story steps share the same markup pattern.
- Use `{@render}` to render a passed snippet or a local snippet.
- This is a good fit for repeated figure, annotation, or callout structures.

### 4. DOM Access

- Use `bind:this` for direct node access.
- Read the bound node only after mount, inside an effect or handler.
- Use dimension bindings like `bind:clientWidth` and `bind:clientHeight` when a visual needs responsive measurements.

### 5. Window And Document State

- Use `<svelte:window>` for top-level window listeners and bindings like `scrollY`.
- Use `<svelte:document>` for document-only events like `visibilitychange`.
- Use `<svelte:body>` for body-level events when needed.
- Prefer these over manual listener setup in `onMount` when the target is `window`, `document`, or `body`.

### 6. Cross-Component State

- Use props first.
- Use context when multiple nested components need shared story state or services.
- In Svelte 5, prefer passing reactive state through functions or context rather than falling back to stores by habit.

## Scrollytelling-Specific Advice

- Model scroll position, active section, and viewport measurements as state.
- Keep text narrative components dumb; pass them the already-derived state they need.
- Keep a clear separation between narrative state and rendering side effects.
- If a chapter should reset on entry, key the chapter component by chapter id or pathname.

## Avoid

- Do not use `$effect` to compute values that belong in `$derived`.
- Do not expect `onMount` or top-level script code to rerun when page data changes.
- Do not reach for global stores first; most story state belongs to a route, layout, or component tree.
- Do not assume component remounts on navigation. SvelteKit often preserves component instances.

## When To Leave This Guide

- If the task becomes about scroll orchestration or motion timing, switch to `02-motion-scroll`.
- If the task becomes about media assets, switch to `03-media`.
- If the task becomes about data loading or routing, switch to `05-sveltekit-routing-data`.
