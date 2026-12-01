---
title: "CUPED and CUPAC (variance reduction with pre-experiment data)"
type: method
status: frontier
tags: [cuped, cupac, variance-reduction, ml-covariate, sample-size]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# CUPED and CUPAC

**Status:** Frontier (close to Foundation) · **Verdict for an average team:** Adopt

## In Plain English
Noise-canceling headphones for your test results. Users differ a lot before the test even starts, and that difference is noise. CUPED uses each user's pre-test behavior (for example, last month's value of the same metric) to subtract out that noise. The test then detects smaller effects with the same traffic. CUPAC does the same thing with a machine-learning prediction instead of one pre-test metric.

## When to Use It / When Not To
- **Use when:** most users in the test have pre-test history, and the metric is stable over time per user (spend, sessions, conversions).
- **Skip when:** most users are new (no pre-test data), or the pre-test metric barely correlates with the outcome. Variance reduction is about ρ² (the squared correlation), so ρ = 0.3 gives only about 9%.

## Research Trail
- 2013 — Deng, Xu, Kohavi & Walker, "Improving the Sensitivity of Online Controlled Experiments by Utilizing Pre-Experiment Data" (KDD). The origin. See [cuped-paper.md](../papers/cuped-paper.md).
- 2020 — DoorDash, CUPAC: an ML prediction as the covariate. See [doordash-experiment-capacity.md](../articles/doordash-experiment-capacity.md).
- 2026 — AI-assisted variance reduction (KDD 2026): any AI prediction can serve as a covariate with a "do no harm" guarantee. See [ai-assisted-variance-reduction-kdd2026.md](../papers/ai-assisted-variance-reduction-kdd2026.md).
- 2026 — Post-stratification + CUPED for heavy-tailed revenue metrics. See [heavy-tailed-monetization-variance-poststrat-2026.md](../papers/heavy-tailed-monetization-variance-poststrat-2026.md).

## Adoption Ladder
| Rung | Status | Evidence |
|---|---|---|
| Academic paper | ✅ | Deng et al., KDD 2013 (D) |
| Industry write-up | ✅ | Microsoft (origin), DoorDash 2020 (C) |
| Platform feature | ✅ | Statsig docs (B): https://docs.statsig.com/stats-engine/methodologies/cuped · Datadog Experiments, formerly Eppo (B): https://docs.datadoghq.com/experiments/statistics/cuped/ |
| Standard practice | 🟡 Nearly | Documented as a default-available feature on major commercial platforms. CUPAC and AI covariates are still frontier. |

## Field Reports
- **DoorDash (C):** lists CUPED/CUPAC variance reduction as one of four levers in scaling its logistics experiment capacity. https://doordash.engineering/2020/09/09/the-4-principles-doordash-used-to-increase-its-logistics-experiment-capacity-by-1000/
- **Statsig (B):** ships CUPED as a built-in stats-engine method. https://docs.statsig.com/stats-engine/variance_reduction
- No public evidence yet of how often teams *turn CUPAC on* outside the companies that built it.

## Takeaways for Practice
1. Turn on CUPED for every test with returning users, using the pre-period value of the primary metric as the covariate.
2. Check the pre-period correlation before you count on it. If ρ is below about 0.3, expect under 10% variance reduction.
3. Use the same pre-period window length for every test, so results are comparable across tests.
4. Report the variance reduction you got, so stakeholders understand why the test ended sooner.
5. Try an ML covariate (CUPAC) only after plain CUPED is standard on your team. **(Requires platform investment)**

## Status Changelog
- 2026-12-01: Created as frontier. CUPED itself is close to foundation (documented on major platforms); CUPAC and AI covariates keep the method in frontier for now.
