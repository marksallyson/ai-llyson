---
title: "Sequential testing (always-valid inference)"
type: method
status: frontier
tags: [sequential-testing, always-valid-inference, msprt, peeking, sample-size]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Sequential Testing

**Status:** Frontier · **Verdict for an average team:** Adopt if your platform supports it; otherwise Trial

## In Plain English
A standard test is like a referee who may only check the score at the final whistle. If you check it every day and stop when it looks good, you call too many false wins. Sequential testing changes the rules so the referee can check the score at any time, and the false-win rate still stays at your target. The cost: you need somewhat more data to reach the same confidence at the planned end.

## When to Use It / When Not To
- **Use when:** stakeholders will look at results before the test ends (they almost always do), or you want the option to stop early for a clear win or a clear harm.
- **Skip when:** you can strictly enforce a fixed end date and nobody acts on interim results. A fixed-horizon test is then slightly more powerful.

## Research Trail
- 1945 — Wald, the sequential probability ratio test (SPRT). The origin.
- 2017 onward — Johari, Pekelis et al., mSPRT and "always valid" p-values for online A/B tests. See [peeking-problem.md](../papers/peeking-problem.md).
- 2026 — Schultzberg (Spotify), closed-form sample-size correction for sequential tests. See [sequential-sample-size-correction-spotify-2026.md](../papers/sequential-sample-size-correction-spotify-2026.md).
- 2026 — Group sequential designs with predictive probability of success (Amazon + Stanford). See [let-them-peek-group-sequential-2026.md](../papers/let-them-peek-group-sequential-2026.md).

## Adoption Ladder
| Rung | Status | Evidence |
|---|---|---|
| Academic paper | ✅ | Wald 1945; Johari et al. (D) |
| Industry write-up | ✅ | Spotify 2026, 713 production metrics (A) |
| Platform feature | ✅ | GrowthBook (B): https://docs.growthbook.io/statistics/sequential · Statsig (B): https://docs.statsig.com/stats-engine/sequential-testing · Optimizely Stats Engine (B): https://support.optimizely.com/hc/en-us/articles/39714777161229 |
| Standard practice | 🟡 Partly | Available on major platforms. No public data on what share of tests use it. Platforms differ in their methods (mSPRT, group sequential, confidence sequences). |

## Field Reports
- **Spotify (A):** the closed-form sizing correction saved a median 9.5% of sample size across 713 production metrics, versus the conservative "last-point" sizing heuristic. https://arxiv.org/abs/2606.18366
- **Amazon (A, per paper):** group sequential stopping reduced expected test duration by 43.1% while keeping false-positive guarantees. https://arxiv.org/abs/2610.27899 (see KB entry for details)

## Takeaways for Practice
1. Find out whether your platform's sequential option is on by default, and which method it uses.
2. Use sequential testing for any test where people will act on interim results.
3. Size sequential tests for the extra sample they need. Do not reuse a fixed-horizon sample size.
4. Write the stopping rule down before launch: what result stops the test early, for a win and for harm.
5. Do not mix the two. Reading a fixed-horizon test daily and stopping early is the archived practice in [peek-and-stop.md](peek-and-stop.md).

## Status Changelog
- 2026-12-01: Created as frontier. Widely available on platforms; usage share and method choice still vary.
