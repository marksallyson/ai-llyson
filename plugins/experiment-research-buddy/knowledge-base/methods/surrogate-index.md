---
title: "Surrogate index and surrogate metrics"
type: method
status: frontier
tags: [surrogate-index, auto-surrogate, surrogate-metrics, long-term-effects, proxy-metrics]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Surrogate Index and Surrogate Metrics

**Status:** Frontier · **Verdict for an average team:** Trial (simple auto-surrogates only)

## In Plain English
A weather forecast for your long-term metric. You cannot wait 6 months to see if a change improves retention, so you train a model on past data that predicts 6-month retention from 2 weeks of early signals. In a new test, you compare the *predicted* long-term outcome between groups. The simplest and most reliable version, the "auto-surrogate," predicts the long-term value of a metric from the early value of the same metric.

## When to Use It / When Not To
- **Use when:** the decision truly depends on a long-term outcome, you have history from many similar tests, and the new treatment is similar to what the model was trained on.
- **Skip when:** the treatment is new in kind, or it can move the early signal without moving the outcome (a push notification raises app opens but not purchases). Skip also for discounts that pull purchases forward: early purchases then do not predict later ones.

## Research Trail
- 1989 — Prentice, surrogate endpoints in clinical trials. The origin of the surrogacy criterion.
- 2019 / 2026 — Athey, Chetty, Imbens & Kang, "The Surrogate Index" (NBER working paper; Review of Economic Studies 2026).
- 2021 — Duan, Ba & Zhang (LinkedIn), how to test on a surrogate without inflating false positives. See [linkedin-surrogate-metrics-guidelines.md](../papers/linkedin-surrogate-metrics-guidelines.md).
- 2023 — Zhang, Kallus et al. (Netflix), 200-test validation. See [netflix-surrogate-index-200-ab-tests.md](../papers/netflix-surrogate-index-200-ab-tests.md).
- 2026 — 15-platform industry workshop: the auto-surrogate is often hard to beat. See [evaluating-long-term-industry-workshop-2026.md](../papers/evaluating-long-term-industry-workshop-2026.md).

## Adoption Ladder
| Rung | Status | Evidence |
|---|---|---|
| Academic paper | ✅ | Athey et al. (D) |
| Industry write-up | ✅ | Netflix 2023 (A); LinkedIn 2021 (A) |
| Platform feature | 🟡 Partial | Statsig surrogate metrics, May 2025 (B): https://statsig.com/blog/introducing-surrogate-metrics — you build the model; the platform adjusts the variance for prediction error |
| Standard practice | ❌ Not yet | No evidence of routine use outside large programs |

## Field Reports
- **Netflix (A):** a 14-day auto-surrogate agreed with the 63-day measured result about 95% of the time across 1,098 test arms from 200 tests. It never would have launched a test that was significantly negative at 63 days. https://arxiv.org/abs/2311.11922
- **LinkedIn (A):** of 203 tests, 30 were significant on an unadjusted surrogate; 2 after adding prediction-error variance; 10 after also applying CUPED. https://arxiv.org/abs/2106.01421
- **Practitioner, PopData (C):** weekly auto-surrogates worked for 3–6 month horizons; 12-month predictions, engagement surrogates, and discount tests failed. https://www.growthbook.io/blog/long-term-effects-what-i-learned-from-trying-the-surrogate-index
- **Meta (secondhand):** a KDD 2026 case study used 500+ tests on one surface, per the GrowthBook article above. Not yet read directly.

## Takeaways for Practice
1. Start with an auto-surrogate: predict the long-term value of your primary metric from its first 2 weeks.
2. Validate on decisions: back-test how often the surrogate gives the same ship decision as the long-term result.
3. Add the prediction error to the standard error when you test on a predicted metric. Otherwise your false-positive rate is above alpha.
4. Cap the prediction horizon at about 6 months, and train only on tests similar to the new one.
5. Do not use engagement signals (opens, views) as surrogates for purchases or conversions.

## Status Changelog
- 2026-12-01: Created as frontier. Strong industry validation at two large companies; one platform feature; not standard practice.
