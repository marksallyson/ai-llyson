---
title: "Interleaving (for ranking and recommendation tests)"
type: method
status: frontier
tags: [interleaving, ranking, personalization, sample-size]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Interleaving

**Status:** Frontier · **Verdict for an average team:** Assess (Adopt if you own a ranking system)

## In Plain English
A blind taste test. Instead of giving half your users ranker A and half ranker B, you mix both rankers' results into one list for each user and see which ranker's items get picked. Each user compares the two directly, so the noise from user-to-user differences mostly disappears. That is why interleaving needs a small fraction of the traffic of an A/B test.

## When to Use It / When Not To
- **Use when:** you compare two ranking or recommendation algorithms (search results, a feed, a list of offers), and you need a fast "which ranker do users prefer?" answer.
- **Skip when:** you need business impact (revenue, retention) or long-term effects, the change is not a ranking, or the new ranker is slower (interleaving hides latency costs).

## Research Trail
- 2002 — Joachims, interleaved evaluation for search engines.
- 2012 — Chapelle et al., large-scale validation of interleaved search evaluation.
- 2025 — Zhang, Deng et al. (Airbnb), interleaving and counterfactual evaluation for search ranking. https://arxiv.org/abs/2508.00751
- 2026 — GrowthBook 5.2 ships interleaving as an experiment type. See [growthbook-5-2-interleaving-hitl.md](../articles/growthbook-5-2-interleaving-hitl.md).

## Adoption Ladder
| Rung | Status | Evidence |
|---|---|---|
| Academic paper | ✅ | Joachims 2002; Chapelle et al. 2012 (D) |
| Industry write-up | ✅ | DoorDash (A); Airbnb 2025 (A) |
| Platform feature | 🟡 Partial | GrowthBook 5.2, Nov 2026 (B): https://www.growthbook.io/blog/growthbook-version-5-2 |
| Standard practice | 🟡 At large ranking teams | Reported at Netflix, Airbnb, Amazon, Etsy, Thumbtack, Wikimedia (per DoorDash's survey, secondhand) |

## Field Reports
- **DoorDash (A):** plain interleaving averaged about 67x the sensitivity of an A/B test across five experiments; removing diluted exposures raised the average to about 384x, using under 5% of traffic. DoorDash still runs an A/B test in parallel until about a dozen tests show the two agree. https://careers.doordash.com/blog/doordash-experimentation-with-interleaving-designs
- **Airbnb (A):** interleaving and counterfactual methods raised sensitivity by up to 100x versus A/B testing. https://arxiv.org/abs/2508.00751
- **Industry survey (secondhand, via DoorDash):** reported gains of about 100x at Netflix, 60x at Amazon, and 10x–50x at Etsy.

## Takeaways for Practice
1. Use interleaving only to rank candidate algorithms. Confirm the winner with an A/B test on business metrics.
2. Run interleaving and A/B in parallel for your first tests, and track how often they agree.
3. Check latency separately. Interleaving cannot see that a ranker is slower.
4. Expect smaller gains on click metrics than on conversion metrics (DoorDash saw about half the boost for click-through rate).
5. Build interleaving only if you run many ranking tests. **(Requires platform investment)** unless your platform ships it.

## Status Changelog
- 2026-12-01: Created as frontier. Strong results at large ranking teams; first open-source platform support in Nov 2026.
