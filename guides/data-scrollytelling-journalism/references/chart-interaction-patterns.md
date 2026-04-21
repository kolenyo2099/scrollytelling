# Chart Interaction Patterns

Use this reference when designing how a chart changes from one narrative step to the next.

## The Main Rule

Each step should change the chart in a way that supports the reader's next understanding. Do not animate for motion's sake.

## Stable Scene Contract

The source skill used a simple `section + step` router. Keep that contract even if the implementation changes:

- narrative layer emits a section or chapter id
- narrative layer emits a step index
- chart layer maps that state to visual changes

Whether the step state comes from native `IntersectionObserver`, Scrollama, or another observer utility matters less than preserving this clear interface.

## Recommended Patterns

### Progressive highlight

Keep the chart structure fixed and change emphasis:

- light up a subset of bars or lines
- dim the rest
- use when attention moves but the reader should still compare against the whole

### Progressive reveal

Keep future values visible but muted until they matter, or show data up to a specific point.

Use this for:

- timelines
- ranked sequences
- before-and-after framing

### Chart transformation

Change the chart structure when the story changes frame:

- bar to stacked bar
- bar to line
- grouped bars to one highlighted slice

This works best when the underlying data is the same and the transformed view answers a sharper question.

### Annotation and mark points

Use labels, thresholds, or reference lines when one event needs to be named:

- peak month
- policy change
- median or benchmark
- threshold crossing

### Flow focusing

For sankey or network charts, dim all links except the ones tied to the current claim. This is often more effective than redrawing the whole chart.

## Scene Rhythm

Useful defaults from the imported skill:

- 3 to 4 steps per chapter
- step trigger near the middle of the viewport, around `0.55`
- inactive steps visibly de-emphasized
- one active step at a time

Keep the chapter readable even when the reader scrolls quickly.

## Resize And Responsiveness

- Resize the chart when the container changes, not only on window resize.
- Collapse sticky scenes to regular flow on mobile when the visual becomes cramped.
- Avoid tiny hover-only affordances for important information.

## Accessibility

- The chart state should not be the only carrier of meaning.
- Step text should explain what changed.
- Important values should appear in visible text, not only tooltips.
- Reduced-motion users should still be able to read the sequence without disorienting transitions.
