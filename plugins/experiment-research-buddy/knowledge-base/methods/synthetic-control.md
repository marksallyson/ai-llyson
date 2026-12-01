---
title: "Synthetic control and quasi-experiments (SCM, geo tests, difference-in-differences)"
type: method
status: frontier
tags: [synthetic-control, quasi-experimental, difference-in-differences, causal-inference, marketing-measurement]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Synthetic Control and Quasi-Experiments

**Status:** Frontier · **Verdict for an average team:** Trial

## In Plain English
When you cannot randomize (a city-wide launch, a TV campaign, a price change for one partner), you still need a "what would have happened without it." Synthetic control builds that comparison by blending untreated units, for example 40% Denver + 35% Austin + 25% Portland, so the blend matched the treated city closely *before* the change. After the change, the gap between the real city and its blend is the estimated effect. Difference-in-differences (DiD) is the simpler cousin: compare the change over time in the treated group with the change in an untreated group.

## When to Use It / When Not To
- **Use when:** treatment must apply to a whole region, market, or partner; you have a long, stable pre-period; and you have many untreated units to blend.
- **Skip when:** you *can* randomize users (a randomized test is always stronger), the pre-period is short or noisy, or something else changed in the treated unit at the same time.

## Research Trail
- 2003 / 2010 — Abadie & Gardeazabal; Abadie, Diamond & Hainmueller. Origin of the synthetic control method.
- Meta GeoLift: open-source R package for geo-level synthetic control. https://facebookincubator.github.io/GeoLift/docs/GettingStarted/Walkthrough
- Shopify and Uber write-ups on non-randomized interventions. See [shopify.md](../companies/shopify.md), [uber.md](../companies/uber.md).

## Adoption Ladder
| Rung | Status | Evidence |
|---|---|---|
| Academic paper | ✅ | Abadie et al. 2003, 2010 (D) |
| Industry write-up | ✅ | Shopify, Uber (C; see KB company entries) |
| Platform feature | ✅ | Statsig GeoTests use synthetic control (B): https://docs.statsig.com/experiments-plus/geotests/methodology · Eppo GeoLift uses Bayesian synthetic control (B): https://docs.geteppo.com/geolift · Meta GeoLift, open source (B) |
| Standard practice | 🟡 In marketing measurement | Common for geo and marketing lift tests; less common for product-feature launches |

## Field Reports
- **Statsig (B):** trains a model on control geos' pre-period data to predict treatment geos; the effect is observed minus predicted.
- **Eppo (B):** Bayesian synthetic control for regional campaigns or pricing changes where A/B tests are not feasible.
- No public evidence found yet of a product team publishing how often SCM results agreed with a later randomized test. That comparison is the evidence this method most needs.

## Takeaways for Practice
1. Use a randomized test first. Use synthetic control only when randomization is impossible, and write down why.
2. Plot the treated unit against its synthetic blend for the full pre-period. If they do not track closely, do not trust the result.
3. Run a placebo check: apply the method to untreated units or fake launch dates. Real effects should be larger than placebo "effects."
4. For a simpler first step, use difference-in-differences with a plotted pre-trend check.
5. Use a platform or open-source package (GeoLift) instead of hand-building the estimator.

## Status Changelog
- 2026-12-01: Created as frontier. Standard in marketing measurement and shipped on platforms; validation against randomized tests is thin in public.
