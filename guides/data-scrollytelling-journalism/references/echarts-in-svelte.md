# ECharts In Svelte

Use this reference only when the chosen charting library is ECharts.

## Why ECharts Still Fits

The imported skill centered ECharts for good reasons:

- broad chart-type coverage
- strong built-in transitions
- solid tooltip and annotation support
- useful sankey, bar, line, and composition patterns for newsroom work

Those strengths still apply in Svelte. What changes is the integration model.

## Integration Model

- Create one stable host element.
- Initialize the chart after mount.
- Keep the instance local to the component.
- Update options reactively from Svelte state.
- Dispose the instance on teardown.

Do not use `DOMContentLoaded`, inline event handlers, or global chart registries as the default pattern.

## Minimal Component Pattern

```svelte
<script>
  import { onMount } from 'svelte';

  let host;
  let chart;
  export let step = 0;
  export let chapter;

  function optionFor(chapter, step) {
    return {};
  }

  onMount(async () => {
    const echarts = await import('echarts');
    chart = echarts.init(host, undefined, { renderer: 'canvas' });
    chart.setOption(optionFor(chapter, step), true);

    const ro = new ResizeObserver(() => chart?.resize());
    ro.observe(host);

    return () => {
      ro.disconnect();
      chart?.dispose();
      chart = null;
    };
  });

  $effect(() => {
    if (!chart) return;
    chart.setOption(optionFor(chapter, step), true);
  });
</script>

<div bind:this={host} class="chart"></div>
```

The key idea is unchanged from the source skill: mount once, then switch configuration by step.

## When To Replace Instead Of Merge

If the chart structure changes between steps, replace the option instead of merging it.

Examples:

- bar to stacked bar
- one series to many series
- major axis or legend changes

Using `chart.setOption(option, true)` is the simplest expression of that rule. The object form with `notMerge: true` is also fine.

## Common Option Guidance

Useful defaults carried over from the source skill:

- transparent background
- clear axis and grid contrast
- muted axis labels
- visible but restrained tooltip styling
- explicit number formatting with `toLocaleString()`
- sensible bar radius and max width

Keep a shared base option so charts feel related across chapters.

## Inputs To Feed The Chart

Expose compact inputs such as:

- `step`
- `chapterId`
- `selectedQuestion`
- `focusedSeries`
- `focusedFlow`

Avoid feeding raw records directly into the chart component.

## Modal Charts

The imported lazy-init approach is still useful:

- initialize expensive modal charts on first open
- resize after opening if the container was hidden
- keep keyboard closing behavior

If the modal stays mounted after first open, reuse the existing chart instance.
