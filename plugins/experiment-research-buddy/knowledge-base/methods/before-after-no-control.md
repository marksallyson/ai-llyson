---
title: "Before/after comparison with no control group"
type: method
status: archived
tags: [quasi-experimental, causal-inference, difference-in-differences, synthetic-control]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Before/After Comparison With No Control

**Status:** Archived · **Verdict for an average team:** Hold (as evidence of impact)

## In Plain English
"We launched in March and the metric went up 8% compared with February." Many things changed between February and March besides your launch: season, marketing, a competitor, a holiday, other launches. A before/after number blends all of them together, like crediting your new running shoes for a faster time on a day with a tailwind.

## Archived For / Still OK For / Replaced By
- **Archived for:** claiming that a launch caused a change.
- **Still OK for:** monitoring (spotting that something changed), and generating a hypothesis to test properly.
- **Replaced by:** a randomized test where possible; otherwise [difference-in-differences or synthetic control](synthetic-control.md), which compare against units that did not change.

## Research Trail
- Standard causal-inference teaching; see [quasi-experimental methods in experiment-design](../../skills/experiment-design/references/quasi-experimental.md).
- Industry use of the replacements: [shopify.md](../companies/shopify.md), [lyft.md](../companies/lyft.md).

## Common Mistakes
1. **Comparing year-over-year and calling it controlled.** Last year is a different world, too.
2. **Choosing the "before" window after seeing the data.** Small changes in the window can flip the result.

## Takeaways for Practice
1. Do not report a before/after change as impact. Call it "change after launch."
2. For any launch that cannot be randomized, find untreated comparison units (regions, segments, platforms) before launch.
3. Use difference-in-differences with a plotted pre-trend as the minimum standard.
4. Push for a small holdout on major launches, so you have a real control.

## Status Changelog
- 2026-12-01: Created as archived. Replaced by randomized tests and quasi-experimental methods for causal claims.
