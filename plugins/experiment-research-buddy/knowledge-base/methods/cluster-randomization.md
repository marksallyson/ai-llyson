---
title: "Cluster randomization (for interference between users)"
type: method
status: frontier
tags: [cluster-randomization, interference, network-effects, sutva, social-graph]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Cluster Randomization

**Status:** Frontier · **Verdict for an average team:** Assess (Adopt if users interact)

## In Plain English
A standard test assumes each user is an island: what you show one user does not change another user's behavior. When users share, refer, message, or compete for the same supply, that is false, and the control group gets "contaminated" by the treatment. Cluster randomization assigns whole groups (a company account, a household, a friend network, a city) to the same variant, so the contamination stays inside each group.

## When to Use It / When Not To
- **Use when:** the feature has sharing, referrals, team accounts, messaging, or shared inventory, so one user's treatment can reach another user.
- **Skip when:** users truly act alone. Cluster tests have much less power than user-level tests, because the unit of analysis becomes the cluster.

## Research Trail
- 2013 — Ugander, Karrer, Backstrom & Kleinberg, graph cluster randomization (KDD). Foundational method.
- 2018 — Deng, Knoblich & Lu, the delta method for ratio metrics, which is the math for analyzing clustered tests (cited by GrowthBook docs).
- 2019 — Saint-Jacques, Varshney, Simpson & Xu (LinkedIn), ego-clusters to measure network effects. https://arxiv.org/abs/1903.08755
- 2026 — Tiwari & Basu, a randomization test for whether your interference model is correct. See [network-interference-specification-testing-2026.md](../papers/network-interference-specification-testing-2026.md).

## Adoption Ladder
| Rung | Status | Evidence |
|---|---|---|
| Academic paper | ✅ | Ugander et al. 2013 (D) |
| Industry write-up | ✅ | LinkedIn ego-clusters 2019 (C: says the method runs "dozens of times a year"; no effect sizes in the abstract) |
| Platform feature | ✅ | GrowthBook cluster experiments (B): https://docs.growthbook.io/experimentation-analysis/cluster-experiments |
| Standard practice | ❌ Not yet | Common for B2B accounts (randomize by organization); rare for social graphs outside large social platforms |

## Field Reports
- **LinkedIn (C):** ego-cluster design lets LinkedIn run network-effect experiments regularly with more power than plain cluster randomization. https://arxiv.org/abs/1903.08755
- **GrowthBook (B):** supports cluster assignment with per-user metrics rolled up to the cluster; warns when a variant has fewer than 20 clusters or one cluster holds 20%+ of users.

## Takeaways for Practice
1. For every test, ask: "Can a treated user change what a control user does?" Write the answer in the test plan.
2. Randomize by account or organization for B2B or team features. This is the easiest and most common form.
3. Analyze at the cluster level (delta method or cluster sums). User-level standard errors will be too small.
4. Run a power check with the cluster count, not the user count. Fewer than about 20 clusters per arm is a red flag.
5. For social-graph clustering, use a platform feature or published method. **(Requires platform investment)**

## Status Changelog
- 2026-12-01: Created as frontier. Account-level clustering is common; graph clustering is limited to large social platforms.
