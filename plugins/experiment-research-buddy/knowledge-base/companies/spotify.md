---
title: Spotify
type: company
tags: [always-valid-inference, bayesian, long-term-effects, metric-design, organizational-maturity, personalization, platform, sequential-testing, warehouse-native]
source_url: https://confidence.spotify.com
added: 2026-06-04
---

# Spotify

## At a Glance
Spotify built and eventually spun out their internal experimentation platform as Confidence (confidence.spotify.com). Their "learning framework" reframes experiments not as pass/fail decisions but as opportunities to understand the space — particularly important for teams that run experiments expecting null results as much as positive ones.

## Why They Matter
Spotify's organizational contribution — the idea that "learning" from a null result is as valuable as a positive result — is culturally important for DS teams that face pressure to ship winning features every sprint. Their technical contribution, the Confidence platform (now available externally), is relevant for any team evaluating warehouse-native experimentation tools. Their separation of the personalization stack from the experimentation stack is also a useful architectural pattern.

## Key Contributions
- **Confidence platform**: warehouse-native experimentation platform; supports sequential testing, Bayesian decision rules, and custom metric computation; spun out from Spotify as a standalone product
- **"The Spotify Learning Framework"**: internal philosophy that experiments are not just "did it win?" but "what did we learn?" — includes negative results reporting
- **Separated personalization and experimentation stacks**: the recommendation algorithm and the experiment assignment system are decoupled; this prevents personalization from biasing experiment assignment
- **Sequential testing at scale**: Spotify implemented always-valid inference (sequential probability ratio tests) to allow early stopping without inflating Type I error
- **"Engineering Experimentation at Spotify"** series: detailed engineering blog posts on platform architecture
- **Bayesian decision rules for long-tail experiments**: for experiments where frequentist power is unachievable, Spotify uses Bayesian methods with informative priors

## Takeaways for Practice
1. **If your platform's personalization algorithm influences which users see which offers, it must be decoupled from experiment assignment.** If the personalization model routes "high-value users" to treatment, the treatment and control groups are not comparable — you're measuring the interaction of personalization × treatment, not treatment alone.
2. **Sequential testing (always-valid inference) is the right solution to the peeking problem.** Spotify's implementation allows analysts to check results mid-experiment without inflating Type I error. If stakeholders check dashboards before experiments end, sequential testing is the fix.
3. **Adopt a "learning from null results" norm.** For every experiment that shows no significant effect, document what you learned about user behavior, not just that the feature didn't work. This makes null results valuable artifacts rather than failures.
4. **Evaluate Confidence as an off-the-shelf platform** if your team is considering warehouse-native experimentation tooling. It's built on real production experience, not a vendor's best guess.
5. **Bayesian methods are appropriate when sample sizes are too small for frequentist power** — common in offer-level experiments with a small brand partner. Define your prior based on historical conversion rates for similar offer types.

## Action Items / Things to Read
- confidence.spotify.com — platform documentation and blog
- "Spotify's New Experimentation Platform" — Spotify Engineering Blog
- "The Spotify Learning Framework" — search Spotify R&D blog
- Johari et al. (2017) "Peeking at A/B Tests: Why It Matters, and What to Do About It" — foundational sequential testing paper; Spotify's implementation is based on this
- Deng et al. (2016) "Continuous Monitoring of A/B Tests without Pain: Optional Stopping in Bayesian Testing" — complementary approach

## Tags
always-valid-inference, bayesian, long-term-effects, metric-design, organizational-maturity, personalization, platform, sequential-testing, warehouse-native

---

## Recent: 2026-05-18 — Better Experiments with LLM Evals — A Funnel, Not a Fork

**Source:** Spotify Engineering Blog, May 18, 2026 · https://engineering.atspotify.com/2026/5/better-experiments-with-llm-evals-a-funnel-not-a-fork  
**Authors:** Matilda Ankargren, Mårten Schultzberg

**What they argue:** LLM-based evaluations (automated judges that score relevance, coherence, tone, and intent alignment at scale) should sit *upstream* of A/B tests, not replace them. The right relationship is a funnel: use LLM evals to validate that a change does what you intended before you commit to an A/B test; use the A/B test to validate that the change drives business outcomes. Spotify reports that only ~12% of their A/B tests result in a shipped positive feature, while ~64% produce valid learning (a regression caught, a hypothesis ruled out). LLM evals can raise the quality bar on what enters the test queue.

**Why it's interesting:** Most teams treat evals and experiments as alternatives — "we'll use evals for LLM features, experiments for everything else." Spotify's framing correctly identifies the flaw: evals can tell you if the model does what you intended; only an experiment can tell you if what you intended actually moves the metric. The 12% ship rate stat is a useful benchmark — if your platform's ship rate is significantly higher, either the team is running underpowered tests, or the experiment bar is too low.

**Relevance for a promotions/cashback platform:** Your platform increasingly tests AI-generated offer copy, personalized messaging, and recommendation algorithms. LLM evals as a pre-experiment filter — scoring copy quality or offer relevance before committing a variant to a multi-week A/B test — could significantly improve test queue quality and reduce wasted experiment capacity.

**Tags added:** llm-evals, ai-products, experiment-quality, pre-experiment-screening

---

## Recent: 2026-08-13 — Bayesian Inference Procedures for A/B Testing: An Overview

**Source:** arXiv:2608.12949, August 13, 2026 · https://arxiv.org/abs/2608.12949  
**Authors:** Mårten Schultzberg and Mattias Frånberg (Spotify Confidence team)

**What they argue:** "Bayesian A/B testing" is not a single method — it's a family of configurations with fundamentally different statistical guarantees. The paper organizes these into a three-tier hierarchy: Tier 1 (posterior coherence, no error control), Tier 2 (Bayes factor stopping, bounded false positive rate), and Tier 3 (empirical Bayes with FDR control). The critical finding: many commercial experimentation platforms default to Tier 1, which provides no protection against repeated peeking — despite being marketed as a Bayesian alternative to frequentist testing.

**Why it's notable:** The authors prove that Bayes factor stopping (Tier 2) is near-optimal for virtually any reasonable cost function used in A/B testing — including those proposed in the academic literature. This is the first paper to provide a systematic overview and clear vocabulary for the Bayesian A/B testing landscape, giving DS teams the framework to ask vendors the right questions.

**Relevance for a promotions/cashback platform:** If your team evaluates warehouse-native experimentation platforms (Confidence, Eppo/Datadog Experiments, or others), this paper is required reading before making a choice. Ask specifically: which tier does your Bayesian implementation operate at? A Tier 1 platform with daily result checks still inflates your false positive rate.

**Full entry:** `papers/bayesian-ab-testing-overview-spotify-2026.md`

**Tags added:** bayesian, false-positive, tier-framework, platform-evaluation

---

## Recent: 2026-08-24 — A Closed-Form Sample Size Correction for Always-Valid Inference

**Source:** arXiv:2606.18366, June 2026 · https://arxiv.org/abs/2606.18366  
**Author:** Mårten Schultzberg (Spotify Confidence team)

**What they built:** Sequential A/B tests that allow mid-experiment peeking are typically oversized because platforms use a conservative "last-point" heuristic — they plan as if you'll only look at the end, then add an ad hoc buffer. Schultzberg derives a closed-form correction factor k*(α, β, t₀) that precisely accounts for optional stopping, requiring no simulation and running instantly at scale.

**Why it's notable:** The correction is validated across three boundary families (mSPRT, GAVI, Brownian motion) and tested on 713 real metrics from Spotify's production platform, saving a median 9.5% of sample budget. The 8–20% savings range means teams using sequential testing are currently committing more traffic than they need to. This is the most practical sequential-testing contribution since the original mSPRT paper.

**Relevance for a promotions/cashback platform:** If your team runs sequential tests on offer redemption experiments, applying k* reduces how many users must be exposed to an unproven variant before reaching a decision — directly lowering the cost of offer-level A/B testing on small brands with limited traffic allocation.

**Full entry:** `papers/sequential-sample-size-correction-spotify-2026.md`

**Tags added:** sequential-testing, sample-size, always-valid-inference

---

## Recent: 2026-08-17 — When Can LLMs Replace Humans in A/B Tests?

**Source:** Spotify Engineering Blog, August 2026 · https://engineering.atspotify.com/2026/8/when-can-llms-replace-humans-in-a-b-tests  
**Authors:** Sebastian Ankargren, Joel Persson, Mårten Schultzberg (Spotify)

**What they argue:** Teams increasingly want to replace human participants in A/B tests with LLM-simulated responses — running experiments on LLM outputs rather than real users, to get faster and cheaper signal. Spotify's researchers formalize when this is and isn't valid, building directly on the surrogacy framework in arXiv:2606.17165 (already in KB). The core claim: using LLM outcomes as a proxy for human outcomes in an A/B test is *identification by assumption, not by design* — you can make it valid, but only if you explicitly test and satisfy the surrogacy conditions.

**Why it's notable:** This is Spotify's engineering team translating a dense statistical paper into practitioner guidance. They argue that "calibrated LLM outcomes" — where the LLM's predictions are post-hoc adjusted to match the marginal distribution of human outcomes — recover the human average treatment effect under surrogacy and comparability conditions weaker than full distributional equivalence. The engineering contribution is the practical workflow: test surrogacy on a historical validation set before using LLM outcomes to evaluate new features. Without that validation step, the A/B test on LLM outputs is not a valid substitute for a human experiment.

**Relevance for a promotions/cashback platform:** Your platform likely evaluates LLM-generated offer copy, personalized messaging, or AI-assisted recommendation features. Using an LLM to simulate user responses to a new offer design — before incurring the traffic cost of a real test — is attractive. This post explains exactly what statistical check must be run on historical data before that simulation is trustworthy. Combine with `s-rct-agent-simulation-2026.md` (Amazon/COLM 2026) and `llm-ab-testing-surrogacy-2026.md` (the foundational paper) for a complete view.

**Tags added:** llm-evals, surrogate-metrics, agentic-experimentation, experiment-quality

---

## Recent: 2026-09-08 — Why Spotify Is Not Using Bayesian A/B Testing

**Source:** Spotify Engineering Blog, September 8, 2026 · https://engineering.atspotify.com/2026/9/why-spotify-is-not-using-bayesian-a-b-testing  
**Authors:** Mattias Frånberg (Senior Data Scientist) and Mårten Schultzberg (Senior Manager, Staff Data Scientist)

**What they argue:** This is the practitioner-facing companion to their August 2026 arXiv paper (already in KB). Bayesian A/B testing is a family of configurations, not a single method — each with different stopping rules, priors, likelihoods, and statistical guarantees. Many popular claims about Bayes solving frequentist problems (peeking, multiple metrics, winner's curse) only hold under specific, demanding configurations that commercial platforms rarely offer by default. Under flat priors, Bayesian and frequentist inference are often numerically identical. A flat-prior posterior-probability threshold — the default in most commercial platforms — reproduces the same false positive rate as frequentist peeking. Spotify's conclusion: supporting a second inference framework adds organizational complexity and interpretation risk without a proportional benefit over their existing well-tuned frequentist setup.

**Why it's notable:** Spotify is the most credible voice for Bayesian methods in industry experimentation (they co-authored the formal taxonomy paper and built the Confidence platform around it) — which makes their decision not to adopt Bayesian testing especially pointed. This isn't a frequentist researcher dismissing Bayes; it's a team that deeply understands Bayesian inference saying the organizational cost exceeds the benefit for most practitioners. The key diagnostic question this post gives you: "Which tier does your platform's Bayesian implementation operate at?" Tier 1 (posterior probability only, no peeking protection) is useless; Tier 2 (Bayes factor stopping) is near-optimal but rare in the wild. Most platforms ship Tier 1 and don't say so.

**Relevance for a promotions/cashback platform:** When your platform evaluates experimentation platforms — Amplitude+Statsig, GrowthBook, or others that advertise Bayesian testing — this post is the right framework for asking the pointed question. Bayesian by default does not mean safe-to-peek. Ask specifically: does the platform's Bayesian mode provide Type I error control when you look at results mid-experiment, or does it reproduce the peeking false positive inflation under a Bayesian label?

**Tags added:** bayesian, false-positive, platform-evaluation, tier-framework, frequentist-vs-bayesian

---

## Recent: 2026-10-08 — Introducing Spotify Technology: Proven at Spotify, Now Yours

**Source:** Spotify Engineering Blog, October 8, 2026 · https://engineering.atspotify.com/2026/10/introducing-spotify-technology-proven-at-spotify-now-yours

**What happened:** Spotify launched a new commercial brand — **Spotify Technology** — to unify the internal tools it has been selling externally for the past few years: Confidence (experimentation platform, commercially available since 2023), Portal by Spotify (their Backstage-based developer portal, since 2024), and Xirp (a reliability engineering tool released earlier in 2026). The framing: "proven at Spotify, now yours" — tools that survived production at Spotify's scale are packaged as enterprise products for other R&D organizations.

**Why it matters:** This is a strategic signal, not just a branding change. Spotify is making a serious commercial bet on Confidence as a standalone enterprise product — not a side project. For teams evaluating experimentation platforms, this means: (1) Confidence has a dedicated commercial team and roadmap rather than being an ad hoc spin-off; (2) support, documentation, and SLAs should improve as the product matures; (3) the competitive landscape for warehouse-native experimentation is now Amplitude+Statsig (enterprise analytics pivot), Confidence by Spotify (engineering-culture-first, commercial), Eppo-now-Datadog (dev-tools integration), and GrowthBook (open-source). Each has a distinct origin story and strategic incentive, which should shape how a team evaluates long-term vendor alignment.

**Relevance for a promotions/cashback platform:** Your platform's experimentation platform evaluation should include Confidence as a serious option alongside Amplitude+Statsig. Confidence's core differentiator — the "learning framework" that treats null results as valuable outputs, not failures — is culturally useful for a DS team trying to grow experiment volume without overpromising to stakeholders. The "Spotify Technology" branding signals a stable commercial entity, not a tool that might be wound down. Worth requesting a current pricing/feature brief from the Confidence team.

**Tags added:** platform-update, warehouse-native, platform-evaluation, organizational-maturity

---

## Recent: 2026-11-30 — When Can You Ship on Offline Evals Alone?

**Source:** Spotify Engineering Blog, November 2026 · https://engineering.atspotify.com/2026/11/when-can-you-ship-on-offline-evals-alone

**What they argue:** Shipping on offline eval scores alone — without an A/B test — is statistically valid only under conditions that must be verified, not assumed. The post builds a formal decision framework with three outcomes: **ship** (offline evidence is strong enough), **kill** (the signal is clearly negative), or **run an A/B test** (uncertainty is too high to decide from offline data alone). The key inputs are (1) the offline-online correlation for the metric-eval pair in question, and (2) measurement noise in both the offline score and the online metric. Crucially: a naive estimate of offline-online correlation of 24% can in fact reflect a true correlation of 60% once measurement error is properly accounted for — teams that compute correlation from noisy historical data and conclude "offline evals don't predict online impact" may be throwing away valid signal.

**Why it's notable:** This is the most rigorous treatment of the eval-to-experiment handoff question since the Spotify surrogacy paper (arXiv:2606.17165). It gives DS teams a concrete workflow rather than a philosophical argument. Two pitfalls the authors flag explicitly: (1) mixing different experiment *types* (e.g., pooling copy quality evals with ranking experiments) produces a misleading pooled correlation estimate that underweights the true signal in each category; (2) LLM-as-judge scores that exhibit arm-specific bias corrupt both the measured offline effect and the estimated offline-online relationship. Related: Spotify's May 2026 funnel post showed offline evals alone missed several regression types — this November post provides the formal framework for knowing *when* they're sufficient.

**Relevance for a promotions/cashback platform:** Your platform is likely testing AI-generated offer headlines, personalized push copy, and ML-based offer ranking simultaneously. For each AI feature type, this framework asks: do you have enough historical paired data (offline score + online outcome from past experiments) to estimate the offline-online correlation? If yes, use this framework to set a threshold that determines when offline evidence alone is sufficient to ship a change. If no, every AI feature still needs a live A/B test before launch. Building that paired historical dataset — logging both eval scores and online outcomes for every AI experiment that runs — is the prerequisite work, and it needs to start before your platform has enough agentic features to validate the framework.

**Tags added:** llm-evals, surrogate-metrics, offline-evaluation, agentic-experimentation, experiment-quality
