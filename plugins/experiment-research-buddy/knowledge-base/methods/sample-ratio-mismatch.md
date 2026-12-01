---
title: "Sample ratio mismatch (SRM) checks"
type: method
status: foundation
tags: [srm, data-quality, validity, feature-flags]
added: 2026-12-01
last_reviewed: 2026-12-01
---

# Sample Ratio Mismatch (SRM) Checks

**Status:** Foundation · **Verdict for an average team:** Adopt (required on every test)

## In Plain English
A smoke detector for your test. If you planned a 50/50 split but got 51.5/48.5 with millions of users, something is broken: users are being dropped, logged twice, or assigned unevenly. When that happens, the groups are no longer comparable, and every metric in the test can be wrong, even in direction. An SRM check is a chi-square test of the observed counts against the planned split.

## When to Use It / When Not To
- **Use when:** always, on every test, before you look at any metric.
- **Skip when:** never. For tests with very small samples, the check has little power, so a pass means less.

## Research Trail
- 2019 — Fabijan, Vermeer et al., "Diagnosing Sample Ratio Mismatch in Online Controlled Experiments" (KDD). The standard reference and diagnostic checklist. See [srm-paper.md](../papers/srm-paper.md).
- 2020 — Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments*, chapter on trustworthiness checks. See [trustworthy-online-controlled-experiments.md](../papers/trustworthy-online-controlled-experiments.md).

## Common Mistakes
1. **Looking at metrics first.** Check SRM first. If it fails, do not report the metrics, even if they look good.
2. **Using p < 0.05 as the alarm.** Most programs use a stricter threshold, often p < 0.001 or p < 0.01, because the check runs on every test and false alarms add up.
3. **Checking only overall counts.** Also check by platform, app version, browser, and day. SRM often appears in one segment only.
4. **Ignoring triggered analysis.** If you analyze only users who reached a page, the trigger itself can cause SRM when treatment changes who reaches that page.
5. **"Fixing" SRM by reweighting.** Find the cause instead. Common causes: a flag that evaluates after some users already logged the event; bots filtered differently by variant; a redirect that loses users in one variant; logging that depends on the variant.

## Takeaways for Practice
1. Run an SRM check on every test, every day it runs, before anyone reads metric results.
2. Set an alarm threshold of p < 0.001 and block the readout when it fires.
3. Break the check down by platform and app version to find where the mismatch comes from.
4. Keep a short log of SRM causes you have found. Most teams hit the same few causes again.

## Status Changelog
- 2026-12-01: Created as foundation. Standard practice in the reference literature and at mature programs.
