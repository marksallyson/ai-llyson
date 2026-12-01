---
title: "Online Experimentation with Surrogate Metrics: Guidelines and a Case Study"
type: paper
tags: [surrogate-metrics, proxy-metrics, false-positive, type-i-error, variance-reduction, cuped, two-sided-markets, marketplace, delayed-conversion]
source_url: https://arxiv.org/abs/2106.01421
added: 2026-12-01
---

# Online Experimentation with Surrogate Metrics: Guidelines and a Case Study

Duan, Ba & Zhang (LinkedIn) — arXiv:2106.01421, June 2021

## At a Glance
A t-test on a predicted (surrogate) metric ignores the prediction error, so it inflates false positives. LinkedIn adds the surrogate's prediction error variance to the test, gives five guidelines to select surrogates, and validates a "predicted confirmed hire" (PCH) metric on 203 job-marketplace experiments.

## Why It Matters
Most teams that use a proxy metric test it as if it were the true outcome. This paper shows that this is incorrect and gives a simple fix. It is the practical complement to the surrogate-index literature: the surrogate index tells you how to build the predictor; this paper tells you how to test on it correctly.

## Key Contributions
- **Variance adjustment**: model the true outcome as Y = S + ε, with S = f(X) the surrogate and ε i.i.d. error with variance σ². Then Var(μ_Y) = Var(μ_S) + (2/n)σ², and the adjusted statistic is t ≈ μ_S / sqrt(Var(μ_S) + (2/n)σ²). Estimate σ² on validation data as the mean squared difference between surrogate and true outcome.
- **Why it matters numerically**: in their analytical example, a surrogate p-value of 0.05 at prediction R² = 0.85 corresponds to a true-outcome p-value of 0.07.
- **Five surrogate selection guidelines**:
  1. Predictive power — unbiased and highly correlated with the true north
  2. Short-term movability and measurability
  3. Customization to the treatment mechanism (for example, a mobile-only metric for a mobile feature)
  4. Interpretability — opaque ML metrics get less trust
  5. Management overhead — plan for retraining, backfills, and bias from training on live experiment data
- **Case study (PCH)**: closed-form model of each job application's probability to become a confirmed hire. PCH lag is a few days; confirmed hire needs about 6 months. Bucket-level calibration slope = 1.0157.
- **Results on 203 experiments (Q1 2019)**: 30 significant on unadjusted PCH → 2 after adjustment → 10 after adjustment plus CUPED (30–50% variance reduction). PCH and CH t-statistics: R² = 0.69. Direction agreed for all validated experiments.

## Takeaways for Practice
1. **Never test a predicted metric as if it were observed.** If your OEC is a modeled value (predicted LTV, predicted 60-day redemptions), add the model's residual variance to the standard error. Otherwise your false-positive rate is above alpha.
2. **Pair surrogate metrics with CUPED.** The adjustment costs power (30 → 2 significant tests). CUPED recovered most of it (2 → 10). Use pre-period redemption or engagement as the covariate.
3. **Customize the surrogate to the feature.** A surrogate for an onboarding test and a surrogate for an offer-ranking test should not be the same model. Match the signals to the mechanism.
4. **Prefer a simple, interpretable surrogate.** A closed-form score that stakeholders understand gets adopted. A black-box score gets challenged in every readout.
5. **Two-sided marketplace fit.** The case study is a two-sided marketplace (job seekers and employers), which is a close analog for a platform that connects shoppers with brand-funded offers.

## Action Items / Things to Read
- Full paper (PDF): https://arxiv.org/pdf/2106.01421
- Sections 4.1 and 4.3 for the variance adjustment; Section 3.2 for the guidelines; Section 5 for the case study
- Deng et al. (2013) CUPED — see [cuped-paper.md](cuped-paper.md)
- Related KB entries: [netflix-surrogate-index-200-ab-tests.md](netflix-surrogate-index-200-ab-tests.md), [growthbook-surrogate-index-lessons.md](../articles/growthbook-surrogate-index-lessons.md)

## Tags
surrogate-metrics, proxy-metrics, false-positive, type-i-error, variance-reduction, cuped, two-sided-markets, marketplace, delayed-conversion
