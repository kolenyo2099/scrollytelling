# Data Shaping

Use this reference when moving from approved findings to chart-ready presentation data.

## Presentation Data Rules

- Pre-aggregate everything needed for the published story.
- Do not compute investigative findings from raw records in the UI layer.
- Keep enough detail for every chapter and every step transition.
- Preserve a note about provenance so published numbers can be traced back to the approved analysis output.
- Prefer explicit fields over overloaded arrays that need interpretation at render time.

## Suggested Story Data Shape

The imported skill used one large `DATA` object. Keep that idea, but organize it for Svelte components instead of one script block.

```js
const storyData = {
  summary: { ... },
  chapters: {
    scale: { steps: [...], series: [...] },
    timeline: { steps: [...], series: [...] },
    flows: { steps: [...], nodes: [...], links: [...] }
  },
  editorial: [
    { type: 'reportedText', placement: 'after:timeline', content: { ... } },
    { type: 'pullQuote', placement: 'before:flows', content: { ... } }
  ],
  explore: {
    questions: [...],
    modalData: { ... }
  },
  methodology: {
    sources: [...],
    notes: [...],
    lastUpdated: 'YYYY-MM-DD'
  }
};
```

If the page is route-driven, this object can come from `load`. If the story is local-only, it can live in a plain module.

## Data Contract Per Chapter

Each chapter should have:

- `title`: the chapter heading used in navigation or scene framing
- `claim`: the editorial point
- `steps`: the step copy and labels
- `chartData`: the data series needed by the chart
- `stepState`: any highlight or focus instructions keyed by step
- `provenance`: a note or pointer back to the approved analysis output

This keeps the narrative contract explicit.

## Optional Supporting Sections

If the story uses the full imported page structure, keep these sections explicit in data too:

- `editorial`: placeholder or finished non-chart blocks, with a clear `placement` field so they can sit between chapters without hard-coded layout logic
- `methodology`: source notes, caveats, update date, and any reporting or data-processing disclosures needed at the footer

These should stay outside chapter `chartData` so the visualization contract remains focused.

## Chapter Planning Template

Before coding, write a table like this:

| Chapter | Claim | Chart type | Step change | Source |
|---|---|---|---|---|
| Scale | What is big or small? | Bar | Reveal | `finding_1_records.csv` |
| Change over time | What shifted? | Bar or line | Highlight | `summary_statistics.csv` |
| Flows | Where does it go? | Sankey | Focus | `finding_3_records.csv` |

If a chapter has no clear step change, it may not need to be a scroll scene.

## Build Checklist

1. Start from 3 to 5 findings.
2. Turn each finding into one chapter.
3. Create the summary metrics for the hero.
4. Prepare the chapter-sized data structures.
5. Add any editorial placeholders or supporting reported blocks.
6. Add secondary questions for the explore section only after the main story works.
7. Add the methodology footer data before handoff or publishing.
8. Test whether each step still makes sense without a tooltip.

## Chart Type Recipes

### Horizontal bar

Best for ranked categories. Reverse the order so the largest item sits at the top.

### Vertical bar

Best for time bins or discrete sequential categories.

### Stacked bar

Best for composition over time or across groups. Use only when the stack helps the claim more than separate panels would.

### Sankey

Best for flows between categories. Use only when the number of nodes stays legible.

### Line plus bar

Best for two related measures on different scales. Make the secondary axis explicit.

### Donut or pie

Best for a single simple composition question. Keep the slice count low.

## Writing Guidance For Narrative Steps

- Labels should be short and informative.
- Headlines should sound like subheads, not chart captions.
- Step copy should stay to two or three sentences.
- Use highlighted phrases sparingly.
- Section headers should usually state the finding, not the topic.
- Modal insight text should answer the question immediately, then add context.

The imported skill's strongest editorial move is that every step connects the number back to human meaning. Keep that.
