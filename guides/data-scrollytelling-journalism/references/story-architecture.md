# Story Architecture

Use this reference when a chart-led story needs clear page structure before technical implementation.

## Recommended Page Sequence

1. Hero
2. Data chapters
3. Optional editorial placeholders for reported text, photos, quotes, or video
4. Explore section for secondary questions
5. Footer or methodology

This mirrors the imported skill's sequencing, but it should be expressed as Svelte components or route sections rather than one monolithic HTML file.

## Component Model

Map the imported page model to a small set of reusable pieces:

- `Hero`
- `ChapterHeader`
- `StickyChartScene`
- `StepCard`
- `MethodologyFooter`
- `ExploreGrid`
- `InsightModal`
- `EditorialPlaceholder`

Keep chapter content in data or props so the narrative structure stays easy to edit.

## Construction Example

Keep the page assembly explicit so the story shape stays visible in code:

This example assumes the story has already been identified and approved. If the journalist is still figuring out what the dataset actually says, route through [`../../structured-data-analysis-journalism/SKILL.md`](../../structured-data-analysis-journalism/SKILL.md) first and bring only the chosen lead forward into page construction.

```svelte
<Hero {...storyData.summary} />

{#each Object.entries(storyData.chapters) as [chapterId, chapter]}
  <ChapterHeader title={chapter.title} dek={chapter.claim} />
  <StickyChartScene chapterId={chapterId} chapter={chapter} />

  {#each storyData.editorial?.filter((block) => block.placement === `after:${chapterId}`) ?? [] as block}
    <EditorialPlaceholder {...block} />
  {/each}
{/each}

{#if storyData.explore}
  <ExploreGrid questions={storyData.explore.questions} />
  <InsightModal data={storyData.explore.modalData} />
{/if}

{#if storyData.methodology}
  <MethodologyFooter {...storyData.methodology} />
{/if}
```

This is the full page shape from the imported skill translated into Svelte terms. The two optional sections worth keeping explicit are the editorial placeholder blocks and the methodology footer.

## Hero

The imported skill's hero pattern is strong and worth keeping:

- Eyebrow for scope, geography, or date range
- Headline that states the central claim or tension
- One-sentence subhead
- Two to four summary stats
- Scroll cue only when the page is truly scroll-led

Use one stat as the dominant finding. Keep descriptions short.

## Standard Chapter Pattern

The default chapter is a two-column scene:

- Left: sticky chart
- Right: scrolling narrative steps

Good default proportions from the source skill:

- Sticky visual width: about 55%
- Narrative width: about 45%
- Step minimum height: about `80vh`
- Chapter max width: about `1200px`

This layout works well when the chart remains readable while the narrative changes around it.

## Step Structure

Each step should contain:

- A short label
- A single headline
- Two or three sentences of supporting copy

Three to four steps per chapter is usually enough. If a chapter needs more than that, the claim is probably too broad.

## Full-Width Variant

Use a full-width scene when the chart needs horizontal space or dense spatial context:

- Sankey
- Large network
- Wide timeline
- Dense geographic or flow visual

In that variant, let the chart fill the viewport and place the narrative in a narrower overlay or stacked block.

## Explore Section

Keep the imported "question chip" pattern, but treat it as secondary reporting:

- Each card asks a concrete follow-up question
- Opening the card reveals a chart or filtered view
- The insight text should answer the question directly

Do not move the core story into this section. Readers should understand the main argument without opening any modal.

## Modal Guidance

The modal pattern from the source skill is worth keeping with a Svelte implementation:

- Lazy-initialize expensive charts on first open
- Close on overlay click and `Escape`
- Restore body scroll when the modal closes
- Support keyboard focus and visible close controls

Use modals for depth, not for essential context.

## Editorial Placeholder Blocks

The placeholder idea is useful when a newsroom is still reporting or waiting on assets:

- Photo / video slot
- Reported text block
- Pull quote
- Methodology note

Make these clearly temporary in drafts. Remove placeholder styling before publishing.

## Responsive Behavior

The imported skill's mobile rule should carry over:

- Collapse the two-column scene to one column below about `768px`
- Turn sticky visuals into normal-flow blocks
- Reduce chart height from roughly `480px` to roughly `300px`
- Reduce step minimum height so mobile scrolling does not feel padded

On small screens, prioritize readability over theatrical staging.
