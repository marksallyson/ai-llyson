---
title: "Strict isolation of all concurrent tests"
type: method
status: archived
tags: [concurrent-experiments, overlapping-experiments, layers, interaction-effects]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Strict Isolation of All Concurrent Tests

**Status:** Archived · **Verdict for an average team:** Hold (as a default)

## In Plain English
Strict isolation means no user is ever in two tests at once: tests wait in line, or each one gets its own slice of traffic. It feels safe, like giving every experiment its own lab. But it splits your traffic into small pieces, so tests take much longer, and the interactions it protects against turn out to be rare.

## Archived For / Still OK For / Replaced By
- **Archived for:** the default policy for general product tests.
- **Still OK for:** tests that change the same element or the same mechanism (two tests on the same button, two tests both pushing users to the same action), and tests where combining variants would break the product.
- **Replaced by:** overlapping (concurrent) tests on the same users, with exclusion only for known conflicts, and monitoring for interactions.

## Research Trail
- 2010 — Tang et al. (Google), overlapping experiment infrastructure: layers let many tests run on the same users. See [overlapping-experiments.md](../papers/overlapping-experiments.md).
- 2023 — Microsoft ExP, "A/B Interactions: A Call to Relax": an empirical study across four products found interaction effects to be rare. See [microsoft-ab-interactions-call-to-relax.md](../articles/microsoft-ab-interactions-call-to-relax.md).
- 2025 — Statsig, 2×2 interaction detection for concurrent tests. See [statsig-detecting-interaction-effects.md](../articles/statsig-detecting-interaction-effects.md).

## Common Mistakes
1. **Isolating "just to be safe."** Every isolation rule cuts the traffic each test gets. Count that cost.
2. **Never checking for interactions.** Overlap is the default, but check pairs of tests that touch the same surface.

## Takeaways for Practice
1. Make overlapping tests the default.
2. Keep a short list of conflict rules: same element, same mechanism, or technically incompatible. Isolate only those.
3. For pairs of tests on the same surface, check for an interaction with a 2×2 breakdown at readout.
4. Track how often you find a real interaction. If it is close to never, relax your conflict rules further.

## Status Changelog
- 2026-12-01: Created as archived. Overlapping tests have been the industry default at large programs since about 2010; empirical work since then finds interactions rare.
