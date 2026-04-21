---
name: data-scrollytelling-journalism
description: Design and build chart-led scrollytelling stories in Svelte or SvelteKit for journalism. Use when a story's primary visuals are charts, maps, or other data graphics that react to scroll steps; when a page needs sticky chart chapters, progressive graph reveals, exploratory modal deep-dives, or data-first narrative structure. Best used after the data has been cleaned, analyzed, and the key findings are approved.
---

# Data Scrollytelling For Journalism

Use this skill when the story is carried mainly by charts or other data graphics, not by photos or prose alone. The job is to turn approved findings into a readable sequence of chapters, each with a clear claim, a clear visual, and a controlled interaction pattern.

## Where It Fits

- Use the preprocessing skill in [`guides/structured-data-preprocessing-journalism/`](../structured-data-preprocessing-journalism/SKILL.md) before this when the data is still messy.
- Use [`guides/structured-data-analysis-journalism/SKILL.md`](../structured-data-analysis-journalism/SKILL.md) before this when the findings are not yet established.
- Pair with [`guides/02-motion-scroll.md`](../02-motion-scroll.md) for step activation, sticky scenes, and scroll rhythm.
- Pair with [`guides/04-imperative-integrations.md`](../04-imperative-integrations.md) for ECharts, D3, maps, or any other imperative visualization library.
- Pair with [`guides/05-sveltekit-routing-data.md`](../05-sveltekit-routing-data.md) when chapter data comes from `load`, a CMS, or route state.
- Pair with [`guides/06-polish.md`](../06-polish.md) before shipping.

## Core Rules

1. Story before chart. Do not build interactions before the editorial angle and findings are approved.
2. One analytical claim per chapter. If a section is making two claims, split it.
3. Pre-aggregate presentation data. Chart components should not be doing investigative analysis at render time.
4. Svelte owns narrative state. The chart library owns rendering.
5. Step changes should clarify the claim. Avoid decorative state changes that do not increase understanding.
6. Keep provenance. A published number should still trace back to the approved analysis output.
7. Mobile and reduced motion are part of the main design, not cleanup work.

## Workflow

### 1. Lock The Editorial Shape

- Distill the story into 3 to 5 findings.
- Write a short chapter plan before coding: chapter title, claim, chart type, interaction change, supporting dataset.
- If a chart does not advance the claim, cut it.

Read [`references/story-architecture.md`](references/story-architecture.md) when turning findings into page sections.

### 2. Shape Data For Presentation

- Build chapter-sized datasets from approved analysis outputs.
- Keep data granular enough for each narrative step, but not raw.
- Separate newsroom analysis artifacts from UI-facing chart data.
- Preserve a provenance note or link back to the analysis output for each published metric.

Read [`references/data-shaping.md`](references/data-shaping.md) before designing chart props or serialized page data.

### 3. Choose The Interaction Pattern

- Use progressive highlight when the chart stays structurally the same and attention shifts.
- Use progressive reveal when later values should remain visible but de-emphasized.
- Use chart transformation when the reader needs a new framing of the same data.
- Use annotation or mark points when one event needs a label, threshold, or reference line.
- Use explore modals or follow-up cards for secondary questions, not primary claims.

Read [`references/chart-interaction-patterns.md`](references/chart-interaction-patterns.md) when designing step-to-step chart changes.

### 4. Implement In Svelte

- Keep section or step state in Svelte.
- Feed compact inputs into the visualization layer such as `chapterId`, `step`, `selectedSeries`, or `focusFlow`.
- Mount the chart once, update it reactively, and dispose it cleanly.
- Prefer sticky layout plus observer-driven state over scroll-hijacking.

If you choose ECharts, read [`references/echarts-in-svelte.md`](references/echarts-in-svelte.md).

### 5. Review The Piece

- Test scroll rhythm on desktop and mobile.
- Check that each active step changes only what needs to change.
- Verify keyboard and screen-reader behavior for modals and controls.
- Check reduced-motion behavior.
- Confirm that every major number still matches the approved analysis output.

## What To Keep From The Source Skill

- The chapter model: sticky visual plus narrative steps.
- The graph interaction vocabulary: highlight, reveal, transform, annotate, focus.
- The emphasis on pre-aggregated presentation data.
- The explore section and modal pattern for secondary questions.
- The strong editorial framing for step labels, headlines, and insight copy.

## What To Translate Instead Of Copying Literally

- Do not keep the single-file HTML requirement. This repo is a Svelte guidance system.
- Do not keep the CDN-only dependency rule. Use normal package management unless the user explicitly needs a standalone file.
- Do not keep `DOMContentLoaded`, inline `onclick`, or global DOM queries as the default implementation pattern.
- Do not force the dark theme. Reuse the visual system only when it matches the publication.

## Reference Map

- [`references/story-architecture.md`](references/story-architecture.md): chapter structure, hero, sticky scenes, explore section, modals, editorial placeholders, responsive layout
- [`references/visual-language.md`](references/visual-language.md): reusable palette, typography, spacing, and presentation tokens from the imported skill
- [`references/data-shaping.md`](references/data-shaping.md): presentation data contracts, chart selection, build checklist, and writing guidance
- [`references/chart-interaction-patterns.md`](references/chart-interaction-patterns.md): step-to-step interaction techniques and scene orchestration
- [`references/echarts-in-svelte.md`](references/echarts-in-svelte.md): ECharts-specific integration notes for Svelte and SvelteKit
