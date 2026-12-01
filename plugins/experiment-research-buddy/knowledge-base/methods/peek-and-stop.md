---
title: "Peek and stop when significant (on a fixed-horizon test)"
type: method
status: archived
tags: [peeking, type-i-error, sequential-testing, false-positive]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Peek and Stop When Significant

**Status:** Archived · **Verdict for an average team:** Hold (do not use)

## In Plain English
Checking a standard test every day and stopping the first time p < 0.05 is like flipping a coin until you get three heads in a row and calling the coin unfair. Each look is another chance for noise to cross the line, so the real false-positive rate is far above 5%.

## Archived For / Still OK For / Replaced By
- **Archived for:** any test analyzed with a fixed-horizon (standard) p-value or confidence interval.
- **Still OK for:** looking at interim results for **harm** (guardrail breaches, crashes, broken logging) and stopping for safety. Stopping for harm is not the problem; declaring a win early is.
- **Replaced by:** a fixed end date that you enforce, or [sequential testing](sequential-testing.md), which is built for looking early.

## Research Trail
- 2010 — Evan Miller, "How Not To Run an A/B Test," the canonical explanation. See [how-not-to-run-an-ab-test.md](../articles/how-not-to-run-an-ab-test.md).
- Johari et al., formal treatment and the always-valid alternative. See [peeking-problem.md](../papers/peeking-problem.md).

## Common Mistakes
1. **"I only looked; I didn't stop."** Looking is fine only if it changes nothing. If a good interim number makes the team ship sooner, that is stopping.
2. **Extending a test that is "almost significant."** This is the same error in the other direction.

## Takeaways for Practice
1. Set the end date before launch and put it in the test plan.
2. Show interim dashboards with a clear "not final" label, or hide p-values until the end date.
3. Allow early stopping only for harm, and define harm thresholds in advance.
4. If stakeholders need early answers, switch the program to sequential testing.

## Status Changelog
- 2026-12-01: Created as archived. Widely documented as invalid for fixed-horizon tests; sequential methods replace it where early decisions are needed.
