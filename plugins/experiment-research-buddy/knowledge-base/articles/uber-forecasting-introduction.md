---
title: "Forecasting at Uber: An Introduction"
type: article
tags: [forecasting, time-series, backtesting, prediction-intervals, marketplace, marketing-measurement]
source_url: https://www.uber.com/mx/en/blog/forecasting-introduction/
added: 2026-12-01
---

# Forecasting at Uber: An Introduction

Slawek Smyl & Franziska Bell — Uber Engineering Blog, September 6, 2018

## At a Glance
An overview of how Uber forecasts marketplace supply and demand, hardware capacity, and marketing effects. It compares classical, ML, and hybrid methods and sets out evaluation rules: time-ordered backtesting, naive benchmarks, and prediction intervals.

## Credibility Assessment
High for methodology. The authors led Uber's forecasting platform, and Smyl won the M4 forecasting competition. The post is a survey with no Uber-specific accuracy numbers. Not an experimentation source — it is relevant to experimentation where forecasts serve as counterfactuals or capacity inputs.

## Key Contributions
- **Use cases**: marketplace supply and demand at fine time and space granularity; hardware capacity planning; marketing channel effects net of trend and seasonality.
- **Method families**:
  - Classical: ARIMA, Holt-Winters, Theta (M3 winner; cheap and strong on Uber data)
  - ML: RNNs, quantile regression forests, gradient boosting, SVR, Gaussian processes
  - Hybrid: Holt-Winters-style smoothing + dilated LSTM (M4 winner)
- **Method choice**: depends on history length, importance of external regressors (weather, events), and interpretability. The best method is not knowable in advance, so compare several.
- **Backtesting**: train data must precede test data; no random splits. Sliding window (fixed train size) vs. expanding window (growing train size); a combination is often best. Omphalos = Uber's parallel backtesting framework.
- **Benchmark**: always beat the naive forecast (last value or same point last season).
- **Prediction intervals**: two models can have the same point forecast and very different intervals, which changes capacity decisions.

## Takeaways for Practice
1. **Never evaluate a forecast with a random train/test split.** Use expanding-window backtests for redemption or GMV forecasts.
2. **Always report the naive seasonal benchmark.** If a model does not beat "same week last year," it does not earn its complexity.
3. **Report prediction intervals with every forecast.** Stakeholders size budgets and capacity on the range, not the point.
4. **Use forecasts as counterfactuals only with the interval.** For non-randomized launches (interrupted time series, synthetic control), the forecast interval sets how big a lift must be to count as real.
5. **Start with Theta or Holt-Winters.** Classical methods are fast, interpretable, and hard to beat on weekly business series. Move to ML only when external regressors matter.

## Action Items / Things to Read
- Article: https://www.uber.com/mx/en/blog/forecasting-introduction/
- Makridakis et al., "The M4 Competition: Results, findings, conclusion and way forward," International Journal of Forecasting (2018)
- Hyndman & Athanasopoulos, *Forecasting: Principles and Practice* (free online text) — chapters on time series cross-validation and prediction intervals
- Related KB entries: [uber.md](../companies/uber.md), [shopify.md](../companies/shopify.md) (synthetic control)

## Tags
forecasting, time-series, backtesting, prediction-intervals, marketplace, marketing-measurement
