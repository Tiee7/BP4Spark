# spark-research-briefing Usage Guide

**English** | [中文](README.zh-CN.md)

Turn breaking AI/tech news, model releases, earnings reports, or benchmark screenshots into a **publication-grade 1440px 6-band visual research briefing in Spark**, ready for direct vertical long-image export or 4-image Twitter/X carousel sharing.

## When to Use

- You have a new model announcement, benchmark screenshot, or technical blog post and want a structured competitor briefing in `@Spark`.
- You want a high-density, non-clipping visual alternative to a long Twitter/X thread with normalized tables and a routing decision tree.
- You want benchmarks, API pricing, architecture specs, takeaways, and an actionable team checklist consolidated in one reusable Spark canvas.

## Installation

### Option 1: Agent Skills CLI

```bash
npx skills add Tiee7/bp4spark --skill spark-research-briefing
```

### Option 2: Manual Import

Import [`SKILL.md`](SKILL.md) directly through your client's Skills Manager.

## Prerequisites

- **Spark MCP** connected in your client so the agent can read and write `@Spark` canvases.
- Web search enabled if you want the agent to automatically look up missing competitor specs, API pricing, and official documentation links.

## How to Use

Invoke the skill in chat along with a news link, announcement text, or benchmark screenshot:

### Example Prompts

1. **From a benchmark screenshot**
   > Use `spark-research-briefing` to verify the numbers in this benchmark screenshot, fill in context windows and API pricing for the competing models, and build a visual briefing in `@Spark`.

2. **From a model or product release**
   > Run `@spark-research-briefing` on the newly announced XX model, compare it against its main rivals, and create a Twitter-ready research board in Spark.

3. **Updating an existing briefing canvas**
   > Use `spark-research-briefing` to refresh the pricing table and routing tree on the active Spark briefing canvas (overwrite the existing canvas).

## Output Structure (1440px 6-Band Editorial Grid)

The skill normalizes competitor units and writes all 6 semantic bands atomically using anti-clipping safe height formulas:

| Band | Section | Components | Semantic Tone (`tone`) |
| --- | --- | --- | --- |
| **Band 0** | Hero & Executive Thesis | Full-width insight callout + 4-column KPI strip | `0` (Neutral authority) |
| **Band 1** | Quantitative Matrix | Benchmark table (with prior-version delta & `★` winners) + Architecture/Context/Pricing table | `2` / `3` (Performance / Cost) |
| **Band 2** | Key Findings & Routing | Left 50% numbered takeaways (`markdown`) + Right 50% routing tree (`mermaid`) | `1` (Technical deep dive) |
| **Band 3** | Value Transmission Graph | 3-column Spark native node chain (`Tech -> Capability -> Business`) | `1` -> `2` -> `4` |
| **Band 4** | Roadmap & Playbook | Left 50% milestones (`timeline`) + Right 50% action items (`checklist`) | `1` / `3` |
| **Band 5** | Methodology & Sources | Left 60% caveats & harness limits (`warning`) + Right 40% official docs (`bookmark`) | `4` / `0` |

## Export & 4-Slice Twitter Carousel Map

Export the canvas as a single vertical long image, or slice it into 4 Twitter/X carousel images:

- **Image 1 (Hook)**: Band 0 (Hero thesis + 4 KPIs)
- **Image 2 (Hard Data)**: Band 1 (Benchmark table + Pricing table)
- **Image 3 (Depth & Logic)**: Band 2 + Band 3 (Takeaways + Routing tree + Causal node chain)
- **Image 4 (Action & Trust)**: Band 4 + Band 5 (Roadmap + Checklist + Caveats & Sources)

## Tips & Troubleshooting

- **Do not run `layout_canvas`**: Band 3 native nodes are manually anchored inside their frame; auto-layout will move them out of alignment.
- **Prevent text clipping on manual edits**: If you add extra copy to a card and an internal scrollbar appears, increase that card's and its parent `frame`'s height by `40–60px` and shift lower frames down by the same delta.
- **Mermaid readability**: Half-width (`676px`) cards with 3+ branches use `flowchart LR`, `<br/>` for line breaks (never literal `\n`), and quoted labels for special characters.
