---
title: "Bayesian shrinkage for the winner's curse"
type: method
status: frontier
tags: [winner's-curse, empirical-bayes, shrinkage, deployment-decision, experimental-meta-analysis]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Bayesian Shrinkage for the Winner's Curse

**Status:** Frontier · **Verdict for an average team:** Trial

## In Plain English
The winner's curse is like a job interview where only the candidates who had a lucky day get hired: on average, the hires look better on paper than they perform. Tests you ship are selected *because* they looked good, so their measured lift is too high on average. Shrinkage corrects this. It pulls each estimate toward the typical effect size from your past tests, and noisy estimates get pulled the most.

## When to Use It / When Not To
- **Use when:** you report the impact of shipped tests, forecast revenue from test results, or add up wins for a quarterly review. You need a history of past tests (tens, ideally hundreds) to learn "typical."
- **Skip when:** you have very few past tests, or your tests are so different from each other that one "typical" effect does not make sense.

## Research Trail
- Efron (2010s), empirical Bayes; the statistical root.
- 2019 — Coey & Cunningham, experiment splitting to correct treatment-effect estimates (WWW 2019).
- 2022 — Etsy, empirical-Bayes discounting of shipped lifts. See [etsy-winners-curse-mitigation.md](../articles/etsy-winners-curse-mitigation.md).
- 2026 — Kohavi, Vermeer et al., 8 replications show how much underpowered wins are exaggerated. See [trustworthy-ab-patterns-winners-curse-kdd2026.md](../papers/trustworthy-ab-patterns-winners-curse-kdd2026.md).
- 2026 — Abadie et al., empirical-Bayes decision rules on 4,800+ tests. See [abadie-value-of-evidence-2026.md](../articles/abadie-value-of-evidence-2026.md).

## Adoption Ladder
| Rung | Status | Evidence |
|---|---|---|
| Academic paper | ✅ | Efron; Coey & Cunningham 2019 (D) |
| Industry write-up | ✅ | Etsy 2022 (C) |
| Platform feature | ✅ | Datadog Experiments "Cumulative Impact" applies empirical-Bayes shrinkage, Aug 2026 (B): https://www.datadoghq.com/blog/two-ways-to-measure-cumulative-impact.md |
| Standard practice | ❌ Not yet | Most teams still report raw lifts of shipped tests |

## Field Reports
- **Etsy (C):** applies shrinkage fitted on historical lifts to discount reported wins, with more discount for less precise tests. https://www.etsy.com/codeascraft/mitigating-the-winners-curse-in-online-experiments
- **Datadog Experiments (B):** fits a model across existing experiments, shrinks each estimate, then sums winners. It assumes exchangeable experiments, a stable effect distribution, and no interactions.
- **Kohavi, Vermeer et al. (A, replications):** only 2 of 8 high-powered replications of popular UX patterns were significant in the expected direction. See KB entry.

## Takeaways for Practice
1. Stop reporting the raw lift of a shipped test as its expected impact. Label it "measured lift" and add a discounted estimate.
2. Build a table of every past test's effect and standard error. This table is the input to any shrinkage method.
3. Fit a simple normal prior to that table and compute shrunk estimates. A notebook is enough to start.
4. Expect the biggest discounts on low-power tests with large measured lifts.
5. Check shrunk estimates against a holdout once, to see if they are closer to reality. **(Requires platform investment)** for an ongoing holdout.

## Status Changelog
- 2026-12-01: Created as frontier. One platform feature and one public company write-up; not standard practice.
