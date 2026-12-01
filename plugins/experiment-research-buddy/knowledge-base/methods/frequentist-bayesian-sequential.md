---
title: "Frequentist vs. Bayesian vs. sequential testing: when to use which"
type: method
status: foundation
tags: [frequentist-vs-bayesian, bayesian, sequential-testing, peeking, decision-theory]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Frequentist vs. Bayesian vs. Sequential Testing

**Status:** Foundation · **Verdict for an average team:** Adopt the framework that fits how your team makes decisions; do not mix rules mid-test

## In Plain English
Three ways to read the same test:
- **Frequentist (fixed horizon):** decide the sample size in advance, read once at the end, get a p-value and a confidence interval. Like a final exam: one score, at one time.
- **Sequential (frequentist with peeking allowed):** you can check at any time and stop early, and the false-positive rate stays at target. Like a game with a referee who may check the score any time under rules that stay fair.
- **Bayesian:** combine a prior belief with the data to get "the probability that B is better than A" and an expected loss. Easier to explain, but it only controls false positives if the decision rule is built to.

The framework matters less than this: **choose one decision rule before the test starts, and follow it.**

## When to Use Which
| Situation | Best fit |
|---|---|
| A fixed end date you can enforce; nobody acts on interim results | Frequentist fixed horizon |
| Stakeholders watch dashboards and want to stop early | Sequential |
| You have many past tests to build a prior from, and you want expected-loss decisions | Bayesian with an empirical prior |
| Low-stakes, easy-to-reverse changes | Any, including a simple Bayesian rule |

## Research Trail
- Johari et al., always-valid inference (mSPRT). See [peeking-problem.md](../papers/peeking-problem.md).
- 2016 — Deng et al., objective Bayesian two-sample testing with priors learned from past tests (Microsoft).
- 2026 — Schultzberg & Frånberg (Spotify), a 3-tier map of Bayesian A/B procedures by error control. See [bayesian-ab-testing-overview-spotify-2026.md](../papers/bayesian-ab-testing-overview-spotify-2026.md).
- Vendor comparisons: Eppo, "Comparing Frequentist vs. Bayesian vs. Sequential"; Statsig, "Informed Bayesian A/B Testing: Two Approaches".

## Common Mistakes
1. **Thinking Bayesian testing is immune to peeking.** A simple "stop when probability to beat control > 95%" rule inflates false positives. The Spotify overview calls this the lowest tier, with no error control.
2. **Using a made-up prior.** An informative prior should come from your own past test results (empirical Bayes), not from opinion.
3. **Reading a fixed-horizon test early and stopping on a good day.** See [peek-and-stop.md](peek-and-stop.md).
4. **Switching frameworks after seeing the data.** Choosing Bayesian because the frequentist result was not significant is p-hacking by another name.
5. **Treating "not significant" as "no effect."** Report the confidence or credible interval. A wide interval means "we don't know," not "it doesn't work."

## Takeaways for Practice
1. Write one decision rule per test before launch: framework, threshold, and end condition.
2. If your team will look at results early, use sequential testing instead of fixed-horizon tests.
3. If you use Bayesian tests, learn the prior from your past test results, and check that the stopping rule controls error.
4. Always report an interval along with the point estimate, in any framework.
5. Use the same framework for all tests in a program, so results are comparable.

## Status Changelog
- 2026-12-01: Created as foundation. Each framework is established; the open debate about which should be the *default* is tracked as a future contested file.
