---
title: "Summing test wins to report total impact"
type: method
status: archived
tags: [winner's-curse, holdout, long-term-effects, metric-design, stakeholder-communication]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Summing Test Wins to Report Total Impact

**Status:** Archived · **Verdict for an average team:** Hold

## In Plain English
"We shipped 10 winners at +2% each, so we grew the metric 20%." This almost never matches reality. It is like adding up every player's best game and calling it the team's season total. Winners are overestimated (winner's curse), effects fade after launch (novelty), and shipped features can overlap or cancel each other.

## Archived For / Still OK For / Replaced By
- **Archived for:** reporting the total impact of a test program, or forecasting revenue from a set of wins.
- **Still OK for:** listing which tests won, as an activity log. Label it as measured lift, not realized impact.
- **Replaced by:** [Bayesian shrinkage](bayesian-shrinkage-winners-curse.md) before summing, and a long-term holdout (a group that gets none of the shipped changes) to measure real combined impact.

## Research Trail
- 2025 — Eppo (Sven Schmit), "The whole is less than the sum of its parts": four reasons summed wins overstate impact. See [eppo-rethinking-experimental-impact.md](../articles/eppo-rethinking-experimental-impact.md).
- 2025 — Etsy, a quarter-long global holdout to measure collective impact. See [etsy-collective-impact-experiments.md](../articles/etsy-collective-impact-experiments.md).
- 2026 — Datadog Experiments, two ways to measure cumulative impact: holdout vs. shrinkage. https://www.datadoghq.com/blog/two-ways-to-measure-cumulative-impact.md

## Common Mistakes
1. **Summing lifts measured on different populations.** A +5% lift on a page that 10% of users see is not +5% for the product. See [sitewide-impact-estimation-roblox-2026.md](../papers/sitewide-impact-estimation-roblox-2026.md).
2. **Counting non-significant "directional wins."**

## Takeaways for Practice
1. Stop presenting summed lifts as total impact. Say "sum of measured lifts" if you must show it, with a caveat.
2. Convert each lift to whole-product impact (lift × share of users or revenue affected) before comparing or adding.
3. Apply shrinkage to shipped wins before you add them.
4. Propose a quarterly holdout to measure real combined impact once. **(Requires platform investment)**

## Status Changelog
- 2026-12-01: Created as archived. Multiple practitioner sources document the overstatement; holdouts and shrinkage replace it.
