---
title: "Long-term effects: what I learned from trying the surrogate index"
type: article
tags: [surrogate-index, auto-surrogate, surrogate-metrics, long-term-effects, holdout, winner's-curse, monetization]
source_url: https://www.growthbook.io/blog/long-term-effects-what-i-learned-from-trying-the-surrogate-index
added: 2026-12-01
---

# Long-term effects: what I learned from trying the surrogate index

Hampus Poppius (Founder, PopData) — GrowthBook Blog, Nov 30, 2026

## At a Glance
A practitioner tried the surrogate index on simulated data and on 40 real client experiments (discount-type treatments, orders as the outcome). Weekly auto-surrogates over a 3–6 month horizon worked; 12-month predictions and non-outcome surrogates (app visits) did not.

## Credibility Assessment
Medium-high. The author is a consultant who reports both failures and successes, cites the primary literature (Athey et al., Netflix, Meta KDD 2026, the 2026 industry workshop), and uses simulation to show estimator behavior. The real-data evidence is from one client and is mostly qualitative (no exact error rates). Use it as practical guidance, not as validation numbers.

## Key Contributions
- **Smooth ≠ accurate**: in 40 simulated runs with the same true effect, some year-end estimates were more than 2× the true effect and a few were negative. Each trajectory looked smooth.
- **Horizon limit**: on real experiments, confidence intervals widened roughly linearly over time. Estimates were reasonable to ~6 months and diverged after. 12-month predictions failed; 6-month predictions worked.
- **Auto-surrogates win**: several weekly auto-surrogates captured the order path better than one. Adding other signals on top added little.
- **Goodhart failure**: app visits as a surrogate overstated a push-notification effect — visits went up, orders did not.
- **Pull-forward failure**: a first-month discount can create orders that do not predict future orders. Under such treatments, even auto-surrogates break.
- **Lucas critique mitigation**: fit the model on earlier campaigns of the same treatment type (for example, earlier discounts).

## Takeaways for Practice
1. **Do not use a surrogate index for discount or bonus tests without a same-type training set.** Promotions pull purchases forward. Train only on earlier promotions of the same type, and expect failure for new incentive mechanics.
2. **Cap the horizon at 3–6 months.** Do not report a 12-month predicted effect to stakeholders from a 4-week test.
3. **Use the outcome itself as the surrogate.** Weekly redemptions predict long-run redemptions better than engagement signals (app opens, offer views), which a treatment can move without moving the outcome.
4. **Validate with experiment splitting.** With many similar experiments, compute the surrogate estimate on one half of users and compare it with the measured long-run effect on the other half (Coey & Cunningham, 2019).
5. **Use a holdback for continuous-exposure features.** If users stay exposed (a new feed, a loyalty mechanic), keep a holdback and measure directly instead of predicting.

## Action Items / Things to Read
- Article: https://www.growthbook.io/blog/long-term-effects-what-i-learned-from-trying-the-surrogate-index
- Athey, Chetty, Imbens & Kang (2026), "The Surrogate Index," Review of Economic Studies 93(4): https://doi.org/10.1093/restud/rdaf087
- Coey & Cunningham (2019), "Improving Treatment Effect Estimators Through Experiment Splitting," WWW '19: https://doi.org/10.1145/3308558.3313452
- Day et al. (2026), "Case Study: Learning Robust, Long-run Surrogate Metrics with Modeling and Instrumental Variables," KDD '26 (Meta, 500+ A/B tests): https://doi.org/10.1145/3770854.3783922
- Tran, Bibaut & Kallus (2024), "Inferring the Long-Term Causal Effects of Long-Term Treatments from Short-Term Experiments," ICML 2024: https://arxiv.org/abs/2311.08527
- Related KB entries: [netflix-surrogate-index-200-ab-tests.md](../papers/netflix-surrogate-index-200-ab-tests.md), [linkedin-surrogate-metrics-guidelines.md](../papers/linkedin-surrogate-metrics-guidelines.md), [evaluating-long-term-industry-workshop-2026.md](../papers/evaluating-long-term-industry-workshop-2026.md)

## Tags
surrogate-index, auto-surrogate, surrogate-metrics, long-term-effects, holdout, winner's-curse, monetization
