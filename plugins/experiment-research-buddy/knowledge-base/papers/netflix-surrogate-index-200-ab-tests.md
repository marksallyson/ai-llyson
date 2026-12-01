---
title: "Evaluating the Surrogate Index as a Decision-Making Tool Using 200 A/B Tests at Netflix"
type: paper
tags: [surrogate-index, auto-surrogate, surrogate-metrics, long-term-effects, proxy-metrics, deployment-decision, netflix, experimental-meta-analysis]
source_url: https://arxiv.org/abs/2311.11922
added: 2026-12-01
---

# Evaluating the Surrogate Index as a Decision-Making Tool Using 200 A/B Tests at Netflix

Zhang, Zhao, Dimakopoulou, Le & Kallus (Netflix) — arXiv:2311.11922, v1 Nov 2023, v2 Jan 2024

## At a Glance
Netflix back-tests a 14-day surrogate index against the 63-day measured effect on 1,098 test arms from 200 personalization A/B tests. The 14-day read agrees with the 63-day read about 95% of the time, and it never would have launched a test that was significantly negative at 63 days.

## Why It Matters
This is the largest public validation of the surrogate index as a **decision rule**, not only as an estimator. It changes the question from "is the surrogate estimate accurate?" to "does the surrogate lead to the same ship decision?" It also quantifies the trade between shorter test cycles (more experiments) and lower recall (missed winners).

## Key Contributions
- **Auto-surrogate model**: a linear model that predicts the 63-day average of a metric from the first T days of the same metric (T ≤ 63). At T = 63 it equals the direct estimator.
- **Two training approaches**: "Pre-Test" (63 days of pre-allocation data from the same users) and "Similar Test" (data from another A/B test in the same product area). The two give closely aligned reads.
- **Decision agreement**: 14-day surrogate vs. 63-day direct inference agrees ~95% of the time.
- **More non-significant reads**: ~86.5% of surrogate reads are non-significant vs. ~79% of 63-day reads. The surrogate is conservative, not reckless.
- **Launch-set performance**: on tests that are positive and significant at 63 days, the paper reports 79% and 65% (the abstract labels both as recall; the introduction calls 79% precision — this inconsistency is in the source).
- **Zero harmful launches**: no case where the surrogate launches a test that is significantly negative at 63 days.
- **Capacity math**: 2-week cycles give up to 300% more test capacity than 2-month cycles. At 65% recall, ~53% more 2-week experiments are needed to match the gains of 2-month cycles, under additivity and constant-effect-distribution assumptions.

## Takeaways for Practice
1. **Validate a surrogate on decisions, not on point estimates.** Back-test sign and significance agreement against historical long-run reads before you use a surrogate to shorten tests.
2. **Start with the auto-surrogate.** For a redemption or retention OEC, predict the 60-day value from the first 14 days of the same metric before you build a multi-signal model.
3. **Train on pre-period data when no similar tests exist.** The Pre-Test approach needs only pre-allocation data from the same users, so it works for a new surface or a new offer type.
4. **Do the capacity math for your own team.** If your experiment backlog is long, a 65% recall rate with 4× the test cycles can deliver more value than full-length tests. Compute it with your own launch rate.
5. **Do not transfer the numbers directly.** The result is from one company and one product area (personalization), with linear auto-surrogates only. Promotions and incentive tests can have pull-forward effects that break surrogacy (see the GrowthBook surrogate-index article).

## Action Items / Things to Read
- Full paper: https://arxiv.org/abs/2311.11922
- Athey, Chetty, Imbens & Kang, "The Surrogate Index" — foundational method (Review of Economic Studies 2026; NBER working paper 2019)
- Prentice (1989), "Surrogate endpoints in clinical trials: definition and operational criteria," Statistics in Medicine 8(4) — origin of the surrogacy criterion
- Related KB entries: [evaluating-long-term-industry-workshop-2026.md](evaluating-long-term-industry-workshop-2026.md), [linkedin-surrogate-metrics-guidelines.md](linkedin-surrogate-metrics-guidelines.md), [growthbook-surrogate-index-lessons.md](../articles/growthbook-surrogate-index-lessons.md)

## Tags
surrogate-index, auto-surrogate, surrogate-metrics, long-term-effects, proxy-metrics, deployment-decision, netflix, experimental-meta-analysis
