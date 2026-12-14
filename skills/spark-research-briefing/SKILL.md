---
name: spark-research-briefing
description: Research breaking tech/AI news, model releases, earnings, or benchmark screenshots and build a publication-grade 1440px 6-band visual research briefing in Spark optimized for long-image export or 4-slice Twitter carousel sharing. Use when the user shares news, announcements, or benchmark charts and asks to create a Spark 研报, 精品研报, 推特长文替代版式, 深度对比看板, or reusable visual briefing in @Spark.
---
# Spark Research Briefing

Turn breaking AI/tech news, model releases, or benchmark screenshots into a clean, non-clipping, publication-grade 1440px visual research briefing in Spark, ready for direct long-image export or 4-image Twitter carousel slicing.

## When to Use

- The user shares a tech/AI announcement, model release, or benchmark screenshot and wants a visual research report (研报) in Spark.
- The user asks to build a Twitter-ready infographic or long-post replacement layout using Spark nodes and blocks.
- The user wants a structured competitor comparison combining benchmarks, pricing, technical takeaways, routing decisions, and an actionable checklist.

## Step 1: Gather and Verify Comparative Data

1. Extract all claims, metrics, model names, and footnotes from the user's prompt and any attached screenshots.
2. Search the web to fill missing comparative dimensions across the featured subject and its main competitors:

   - Architecture, parameter scale, and active parameters
   - Context window and max output tokens
   - API pricing (input, cache hit, output per 1M tokens) and cost multipliers relative to the featured model (`1x`, `2.5x`, etc.)
   - Release history / iteration milestones and official documentation URLs
   - Evaluation caveats, test harnesses, or capability boundaries

3. Normalize units across all competitors so tables are directly scannable.

## Step 2: Build the 1440px 6-Band Editorial Grid

Use a fixed `1440px` editorial grid so the canvas exports cleanly as a single vertical long image or 4 crisp Twitter slices without wasted whitespace.

### Grid Constants

- Total frame width: `1440px`
- Horizontal padding inside frames: `32px` (usable content width: `1376px`)
- Column gutter: `24px`
- Vertical gap between frames: `36px`
- Top offset for first child inside any frame: `frame.y + 96` (clears the frame title and subtitle)
- Bottom padding inside any frame: `32px`

### Standard Column Widths

- Full-width (1 col): `width: 1376`, `x: 32`
- Equal 2-col (50/50): `width: 676`, `x: 32` and `x: 732`
- Asymmetric 2-col (60/40): `width: 824` (`x: 32`) and `width: 528` (`x: 880`)
- 4-col KPI strip: `width: 326`, `x: 32, 382, 732, 1082`

### Semantic Tone Mapping

- `tone: 0`: Hero, footer, and official bookmarks (neutral authority)
- `tone: 1`: Technical architecture, deep-dive analysis, timeline
- `tone: 2`: Quantitative benchmarks and performance highlights
- `tone: 3`: Pricing, cost efficiency, and actionable checklists
- `tone: 4`: Business conclusions, causal graph outcomes, and risk warnings

### The 6 Standard Bands

Wrap each band in a `frame` block (`width: 1440`, `x: 0`):

1. **Band 0 - Hero & Executive Thesis**: Full-width `callout` (`variant: "insight"`, short verdict badge in `metric` + 2-3 sentence thesis) above a 4-column `callout` (`variant: "metric"`) KPI strip.
2. **Band 1 - Quantitative Matrix**: Two stacked full-width `table` blocks. Table 1 covers benchmarks (include prior-version delta and mark `#1` winners with `★`). Table 2 covers architecture, context, API pricing, and cost multipliers.
3. **Band 2 - Key Findings & Routing**: Left 50% `markdown` block (3-4 concise numbered takeaways) paired with right 50% `diagram` (`language: "mermaid"`) showing a practical decision or routing tree.
4. **Band 3 - Value Transmission Graph (Spark Native Nodes)**: A 3-column horizontal node chain (`6-9` native nodes) showing `Tech Foundation -> Capability Leap -> Business Outcome` connected by `hierarchy` and `association` edges.
5. **Band 4 - Roadmap & Playbook**: Left 50% `timeline` (3-4 milestones) paired with right 50% `checklist` (4-5 immediate action items for developers or teams).
6. **Band 5 - Methodology & Sources**: Left 60% `callout` (`variant: "warning"`) disclosing evaluation frameworks and limitations, paired with right 40% `bookmark` linking to the primary official documentation.

## Step 3: Apply Anti-Clipping Safe Height Formulas

Spark cards render a top action toolbar (~48px), a variant pill bar on callouts (~40px), and internal padding. Tight height estimates cause text truncation and internal scrollbars that break image exports. Always compute heights using these minimum safe formulas:

- **`frame`**: `height = (max_child_bottom - frame.y) + 32`, with first child at `frame.y + 96`.
- **`callout` (no metric)**: `max(240, 128 + body_lines * 28)`.
- **`callout` (with metric, full-width)**: `max(240, 180 + body_lines * 28)`.
- **`callout` (with metric, 4-col narrow KPI)**: `280` (keep body concise, under 30 Chinese chars).
- **`table`**: `140 + data_rows * 52` (keep columns <= 8 and avoid multi-line wrapping per cell).
- **`markdown`**: `96 + headings * 40 + body_lines * 28 + 40`.
- **`diagram` (Mermaid)**: Match the paired `markdown` height (typically `560-640`).
- **`timeline`**: `100 + milestones * 88`.
- **`checklist`**: `160 + items * 60`.
- **`bookmark`**: `max(220, 140 + summary_lines * 28)` (match adjacent warning callout height).
- **Band 3 native nodes**: Place columns at `x: 48`, `x: 500`, `x: 960` (spacing >= `440px`), vertical row spacing >= `96px`, and keep each node text <= 18 Chinese chars.

## Step 4: Enforce Mermaid Anti-Overlap Rules

Spark's Mermaid renderer displays literal `\n` as raw text and squeezes wide top-down trees into flat, illegible strips with colliding edge labels. Follow these rules on every Mermaid block:

1. **Match flow direction to container shape**: Whenever a node fans out to 3 or more branches inside a half-width (`676px`) or square card, use `flowchart LR` so branches stack vertically. Only use `flowchart TD` for <= 2 branches per level or full-width (`1376px`) cards.
2. **Use `<br/>` instead of `\n`**: Never write `\n` inside node text.
3. **Quote all labels**: Wrap every node label and edge label in double quotes so characters like `#`, `/`, `·`, or `¥` never break parsing.
4. **Cap label length**: Max 12 Chinese chars (or 20 ASCII chars) per line, max 2 lines per node, and max 8 Chinese chars per edge label.

Example safe Mermaid block:

```mermaid
flowchart LR
    A["任务输入"] --> B{"场景路由"}
    B -->|"高频编码 / CUA"| C["模型 A<br/>SWE #1 · 低成本"]
    B -->|"前沿科研 / 数学"| D["模型 B<br/>科研 & 数学 #1"]
    B -->|"复杂长程任务"| E["模型 C<br/>终端工程 #1"]
```

## Step 5: Write Atomically to Spark

1. Calculate every `y` coordinate top-down and verify `next_frame.y = prev_frame.y + prev_frame.height + 36` so zero frames or blocks overlap.
2. List all `frame` blocks first in the `blocks` array so they render behind their child cards.
3. Use `import_canvas` (`mode: "create"` for a new briefing, or `mode: "overwrite"` when revising an existing briefing) to write all frames, blocks, nodes, edges, and `viewport: { x: 40, y: 20, zoom: 0.65 }` in a single atomic transaction.
4. Do not call `layout_canvas` after importing, as auto-layout will move Band 3 nodes out of their frame.

## Step 6: Deliver Executive Summary and Twitter Slicing Guide

In your final response, provide a concise summary of the comparative findings and remind the user of the 4-image Twitter slicing map:

- **Image 1 (Hook)**: Band 0 (Hero thesis + 4 KPIs)
- **Image 2 (Hard Data)**: Band 1 (Benchmark table + Pricing table)
- **Image 3 (Depth & Logic)**: Band 2 + Band 3 (Takeaways + Routing tree + Causal node chain)
- **Image 4 (Action & Trust)**: Band 4 + Band 5 (Roadmap + Checklist + Caveats & Sources)

## Gotchas

- **Truncated text on export**: If any card has dense copy, increase its height by `40-60px` and shift all lower frames down by the same delta rather than shrinking font or cramming text.
- **Z-order occlusion**: Putting a `frame` after its child blocks in `blocks` can cover child interactions; always put all `frame` entries at the start of `blocks`.
- **Running `layout_canvas`**: Never run `layout_canvas` on this template; Band 3 node coordinates are manually anchored inside `frame_graph`.
- **Overlong copy**: Twitter readers scan in seconds. Keep KPI notes, table cells, and Mermaid labels punchy and numeric.
