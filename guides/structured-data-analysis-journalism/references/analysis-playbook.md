# Analysis Playbook

Use this reference when the journalist has data but the story is not yet fully formed, or when the dataset is large enough that the analysis approach needs to be chosen deliberately.

The main job here is not to prove a theory. It is to surface defensible story candidates, explain what ground was covered, and keep the analysis proportional to the size and shape of the material.

## Core Rule

Start with the macro trend before hunting for anomalies.

If the dataset has time, your first analytical act should be to compute the overall trajectory of the main measure across the full range. Ask whether the big picture is a rise, a fall, a plateau, or a regime change. Then move to more specific signals.

## Working With Large Data

For datasets above roughly 1 million rows, do not default to loading everything into pandas.

- Use DuckDB or SQLite to profile and query in place.
- Aggregate before inspecting individual records.
- Sample strategically rather than randomly.
- Materialize small intermediate outputs instead of carrying huge tables around in memory.

### Profiling priorities

- row counts
- column types
- null rates
- distinct counts for categorical fields
- min and max dates
- obvious join keys

### Sampling strategies that actually help

- head, middle, and tail samples
- stratified samples by important category
- top and bottom values for numeric fields
- temporal slices across the date range
- targeted record pulls after an aggregate looks interesting

## Working With Medium Data

For roughly 100 thousand to 1 million rows:

- pandas is usually fine
- profile immediately after loading
- avoid repeated full-frame scans
- treat free text selectively rather than trying to model every row

## Working With Small Data

For smaller datasets, the main risk is under-analyzing them.

Do a full pass:

- descriptive statistics for every column
- cross-tabs of key categories
- duplicate detection
- correlation checks for numeric fields when relevant
- time analysis if dates exist

## Working With Document Collections

Do not skip document sources just because they are harder than CSVs.

For PDFs or mixed document collections:

1. Inventory every document explicitly.
2. Attempt extraction on all provided documents, not just a sample.
3. Log extraction quality as clean, partial, or failed.
4. Build a small structured dataset from repeated fields such as dates, names, addresses, amounts, or product names.
5. Read a strategic sample closely.
6. Search across the extracted text once you have a hypothesis.
7. Cross-reference document-derived fields with structured data when possible.

## Signal Detection Workflow

### Pass 1: Macro trends and structural shifts

Always start here.

Look for:

- long-term growth or decline
- sudden breaks or inflection points
- changing category shares
- changing geographic shares
- rank-order reversals

These are often the actual story.

### Pass 2: Point anomalies and patterned behavior

After the macro view, hunt for:

- outliers
- concentrations
- suspicious consistency
- gaps and absences
- timing irregularities
- repeated connections between entities

### Pass 3: Contextual significance

A pattern may matter because of context, not because it is a statistical outlier.

Check for:

- policy or regulatory boundaries
- rank changes that would surprise a domain expert
- geographic patterns that look wrong relative to the domain
- known sensitive areas
- expected entities or categories that are missing

## Technique Catalog

### Outlier detection

- IQR or percentile thresholds for skewed numeric data
- unusual categorical values that appear once or twice
- near-duplicate entity names that may represent the same actor

### Concentration analysis

- share of total held by the top entity
- concentration by geography
- HHI or Gini when a stronger concentration metric helps

### Threshold analysis

Look for clustering just below reporting or procurement thresholds, or unusual frequencies of round numbers.

### Temporal analysis

After the macro trend, compare:

- period over period
- before and after policy dates
- seasonal norms versus broken seasons
- rank order at the beginning versus the end of the series

### Entity resolution and network signals

Look for shared addresses, phones, officers, agents, timestamps, or other repeated identifiers that connect records across files.

## Lead Quality Test

A usable lead should answer all of these:

- What exactly is unusual?
- Compared to what baseline?
- Which records support it?
- What is the plausible journalistic significance?
- What are the boring explanations that still need to be ruled out?
- What should the reporter do next to confirm or challenge it?

If you cannot answer those questions, you do not yet have a strong lead.
