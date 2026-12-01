---
title: "Switchback testing (time-based randomization for marketplaces)"
type: method
status: frontier
tags: [switchback, marketplace, interference, two-sided-markets, sutva]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Switchback Testing

**Status:** Frontier · **Verdict for an average team:** Assess (Adopt for marketplaces with shared supply)

## In Plain English
In a marketplace, treated and control users compete for the same drivers, inventory, or budget. Treating half the users changes what the other half can get, so a user-split test is biased. A switchback test flips a whole region between treatment and control over time: Denver gets the new algorithm from 2–3pm, the old one from 3–4pm, and so on. Everyone in a region at a given time sees the same thing, so they cannot contaminate each other.

## When to Use It / When Not To
- **Use when:** the change affects shared supply (delivery dispatch, pricing, a shared budget or inventory), and effects show up quickly.
- **Skip when:** the effect carries over across time blocks (a user who saw treatment at 2pm behaves differently at 3pm), effects take days to appear, or you have few regions and little traffic per block.

## Research Trail
- 2018 — DoorDash, switchback tests under network effects (engineering blog; republished 2020). https://predictiveanalyticsworld.com/machinelearningtimes/switchback-tests-and-randomized-experimentation-under-network-effects-at-doordash/11831
- 2023 — Bojinov, Simchi-Levi & Zhao, design and analysis of switchback experiments (Management Science), including how to handle carryover.
- See [uber.md](../companies/uber.md) and [doordash.md](../companies/doordash.md) for marketplace context.

## Adoption Ladder
| Rung | Status | Evidence |
|---|---|---|
| Academic paper | ✅ | Bojinov et al. 2023 (D) |
| Industry write-up | ✅ | DoorDash 2018 (C); Uber (C, KB entry) |
| Platform feature | ✅ | Statsig switchback tests (B): https://docs.statsig.com/experiments-plus/switchback-tests · Eppo switchbacks (B): https://docs.geteppo.com/experiment-analysis/switchbacks/ |
| Standard practice | 🟡 At delivery and ride-hailing marketplaces | Not used outside marketplaces with shared real-time supply |

## Field Reports
- **DoorDash (C):** switches treatment and control by region over time because user-split tests fail under network effects; analysis needs adjustments versus a standard A/B test.
- No public numbers found yet comparing switchback and user-split estimates for the same change. That comparison is the evidence this method most needs.

## Takeaways for Practice
1. Ask before every marketplace test: "Do treated and control users compete for the same supply or budget?" If yes, a user-split test is biased.
2. Choose block length so effects appear within a block but do not carry into the next one. Test a few lengths on historical data.
3. Randomize the order of blocks. Do not alternate on a fixed schedule that lines up with daily patterns.
4. Analyze at the block level, not the user level.
5. Use a platform's switchback feature for the analysis instead of hand-building it.

## Status Changelog
- 2026-12-01: Created as frontier. Established at real-time marketplaces and shipped on two platforms; not relevant to most non-marketplace products.
