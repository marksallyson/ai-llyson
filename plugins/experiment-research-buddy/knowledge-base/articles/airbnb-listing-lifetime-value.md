---
title: "How Airbnb Measures Listing Lifetime Value"
type: article
tags: [marketplace, two-sided-markets, incrementality, cannibalization, ltv, ml-integration, metric-design]
source_url: https://airbnb.tech/ai-ml/how-airbnb-measures-listing-lifetime-value/
added: 2026-12-01
---

# How Airbnb Measures Listing Lifetime Value

Sanchez-Martinez, O'Donnell, Yuan & Zhu — Airbnb Tech Blog, April 1, 2025

## At a Glance
Airbnb defines three listing LTV measures — baseline, incremental (net of cannibalization), and marketing-induced incremental — and estimates them with an ML forecast of 365-day bookings plus a supply/demand production function. The main idea: on a two-sided marketplace, a listing's bookings overstate what it adds to the platform.

## Credibility Assessment
Medium-high. The authors are Airbnb data scientists and the framework is in production. But the incrementality estimate is a model-based proxy, not an experiment, and the post gives only hypothetical example numbers (no accuracy metrics, no validation against a randomized test).

## Key Contributions
- **Three LTV definitions**:
  - **Baseline LTV**: expected bookings over the next 365 days, discounted to present value.
  - **Incremental LTV**: baseline minus bookings cannibalized from other listings.
  - **Marketing-induced incremental LTV**: extra value from an internal initiative (for example, host tips), minus what would have happened organically.
- **Baseline model**: ML forecast on features snapshotted at estimation time (availability, price, location, host tenure); label = bookings 365 days later; LightGBM chosen for high-cardinality features.
- **Daily updates**: forecasts are updated as bookings accrue. Example: a 20% underprediction at day 0 became a 5% overprediction at month 6 once realized bookings were included.
- **Incrementality via production function**: model bookings O = f(Supply, Demand) on historical data in segments with little demand overlap. New supply in high-demand, low-supply segments is highly incremental; in supply-rich segments it mostly cannibalizes.
- **Drift handling (COVID)**: shorter training windows, finer geography, border-closure features.
- **Stated limit**: incrementality is never directly observed.

## Takeaways for Practice
1. **Separate gross value from incremental value for every supply-side unit.** On a promotions marketplace, a new brand offer's redemptions are not all incremental — some shift from other offers. Report incremental value, not raw redemptions, when you value new supply.
2. **Expect cannibalization to vary by segment.** Like Airbnb's supply-rich vs. demand-rich segments, a new offer in a crowded category likely cannibalizes more than one in a thin category. Segment the incrementality estimate by category density.
3. **Validate the model-based proxy with an experiment where you can.** The production function is not a causal test. Where randomization is possible (geo or category-level holdouts of new supply), use it to calibrate the proxy.
4. **Update forecasts with realized outcomes.** A day-0 LTV prediction can be 20% wrong. Re-score campaign value as actuals come in before you report ROI.
5. **Use the marketing-induced LTV split for campaign evaluation.** Value a host- or brand-facing campaign by its lift over the organic counterfactual, not by the total value of the units it touched.

## Action Items / Things to Read
- Article: https://airbnb.tech/ai-ml/how-airbnb-measures-listing-lifetime-value/
- Earlier Airbnb LTV tooling post: Robert Chang, "Using Machine Learning to Predict Value of Homes On Airbnb": https://medium.com/airbnb-engineering/9272d3d4739d
- LightGBM docs: http://lightgbm.readthedocs.io/
- Related KB entries: [airbnb.md](../companies/airbnb.md), [uber.md](../companies/uber.md) (marketplace interference), [lyft.md](../companies/lyft.md) (two-sided market interference)

## Tags
marketplace, two-sided-markets, incrementality, cannibalization, ltv, ml-integration, metric-design
