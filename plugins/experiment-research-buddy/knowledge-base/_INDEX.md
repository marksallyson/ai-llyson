# Experiment Lab Knowledge Base — Master Index

Last updated: 2026-12-07 (1 new paper: cuped-five-questions-2026; 1 updated company: booking-com)

---

## Methods

One file per method, tracked across its lifecycle: **frontier** (research, partial adoption) → **foundation** (standard practice) → **archived** (no longer recommended for a stated use). **Contested** = experts disagree. Adoption claims carry evidence grades: A = published production results, B = shipped platform feature, C = company says it uses it, D = academic only. Template: [_METHOD_TEMPLATE.md](methods/_METHOD_TEMPLATE.md).

| File | Method | Status | Verdict for an average team |
|------|--------|--------|------------------------------|
| [cuped-cupac.md](methods/cuped-cupac.md) | CUPED / CUPAC | Frontier (near foundation) | Adopt |
| [sequential-testing.md](methods/sequential-testing.md) | Sequential testing | Frontier | Adopt if platform supports it |
| [surrogate-index.md](methods/surrogate-index.md) | Surrogate index / surrogate metrics | Frontier | Trial (auto-surrogates) |
| [cluster-randomization.md](methods/cluster-randomization.md) | Cluster randomization | Frontier | Assess (Adopt if users interact) |
| [bayesian-shrinkage-winners-curse.md](methods/bayesian-shrinkage-winners-curse.md) | Bayesian shrinkage for the winner's curse | Frontier | Trial |
| [synthetic-control.md](methods/synthetic-control.md) | Synthetic control / quasi-experiments | Frontier | Trial |
| [interleaving.md](methods/interleaving.md) | Interleaving | Frontier | Assess (Adopt for ranking teams) |
| [switchback-testing.md](methods/switchback-testing.md) | Switchback testing | Frontier | Assess (Adopt for shared-supply marketplaces) |
| [sample-ratio-mismatch.md](methods/sample-ratio-mismatch.md) | Sample ratio mismatch (SRM) checks | Foundation | Adopt (every test) |
| [frequentist-bayesian-sequential.md](methods/frequentist-bayesian-sequential.md) | Frequentist vs. Bayesian vs. sequential | Foundation | Pick one rule per test |
| [peek-and-stop.md](methods/peek-and-stop.md) | Peek and stop when significant | Archived | Hold |
| [strict-test-isolation.md](methods/strict-test-isolation.md) | Strict isolation of all concurrent tests | Archived | Hold (as default) |
| [summing-test-wins.md](methods/summing-test-wins.md) | Summing test wins to report total impact | Archived | Hold |
| [before-after-no-control.md](methods/before-after-no-control.md) | Before/after with no control group | Archived | Hold (as impact evidence) |

---

## Companies

| File | Company | One-Line Description |
|------|---------|----------------------|
| [microsoft-exp.md](companies/microsoft-exp.md) | Microsoft ExP Team | Runs 20k+ experiments/year; invented CUPED; most published internal experimentation team in history |
| [google.md](companies/google.md) | Google | Pioneered overlapping/layered experiment infrastructure; 2010 KDD paper is foundational reading |
| [linkedin.md](companies/linkedin.md) | LinkedIn | Built XLNT (~400 experiments/day); landmark work on interference in social networks under Ya Xu |
| [netflix.md](companies/netflix.md) | Netflix | XP platform + causal inference at scale; known for modular inference models and personalization experiments |
| [booking-com.md](companies/booking-com.md) | Booking.com | 25k+ experiments/year; Lukas Vermeer built the culture and democratized access to non-technical teams |
| [airbnb.md](companies/airbnb.md) | Airbnb | Built experimentation culture from scratch; ML × experiment integration; Kohavi joined as VP |
| [meta.md](companies/meta.md) | Meta | Massive-scale network effects research; surrogate metrics; interference in social graphs · 📡 [Analytics at Meta (Medium)](https://medium.com/@AnalyticsAtMeta) |
| [uber.md](companies/uber.md) | Uber | Marketplace interference; switchback testing; synthetic control; staged rollouts |
| [lyft.md](companies/lyft.md) | Lyft | Two-sided market interference paper; long-term holdout experiments; quasi-experimental methods |
| [doordash.md](companies/doordash.md) | DoorDash | Invented CUPAC (CUPED + ML); Dash-AB stats engine; interleaving for ranking experiments |
| [spotify.md](companies/spotify.md) | Spotify | Built and open-sourced Confidence platform; "learning framework" beyond win/lose |
| [duolingo.md](companies/duolingo.md) | Duolingo | Aggressive testing culture; rapid iteration; consumer learning product context |
| [twitter-x.md](companies/twitter-x.md) | Twitter/X | Duck Duck Goose A/B platform; mobile A/B infra; early 2015 large-scale technical overview |
| [pinterest.md](companies/pinterest.md) | Pinterest | Interleaving for ranking; delayed conversion measurement; metric frameworks |
| [etsy.md](companies/etsy.md) | Etsy | Democratization case study for mid-size e-commerce; early strong engineering culture |
| [shopify.md](companies/shopify.md) | Shopify | Synthetic controls for merchant-level interventions; quasi-experimental methods write-up |
| [statsig.md](companies/statsig.md) | Statsig | Warehouse-native experimentation platform; founded by ex-Facebook VP; strong practitioner blog |

---

## Individuals

| File | Person | One-Line Description |
|------|--------|----------------------|
| [ron-kohavi.md](individuals/ron-kohavi.md) | Ron Kohavi | Most cited practitioner in the field; co-authored *Trustworthy Online Controlled Experiments*; 55k+ Scholar citations |
| [diane-tang.md](individuals/diane-tang.md) | Diane Tang | Google Research; co-authored foundational overlapping experiments paper (2010 KDD) and the book |
| [ya-xu.md](individuals/ya-xu.md) | Ya Xu | Built LinkedIn's XLNT platform; landmark work on causal inference in social networks; co-authored the book |
| [alex-deng.md](individuals/alex-deng.md) | Alex Deng | Co-invented CUPED (2013); technically precise papers on variance reduction and intuition busters |
| [aleksander-fabijan.md](individuals/aleksander-fabijan.md) | Aleksander Fabijan | Created the Experimentation Growth Model (Crawl/Walk/Run/Fly); best source on scaling org maturity |
| [lukas-vermeer.md](individuals/lukas-vermeer.md) | Lukas Vermeer | Built Booking.com's culture; prolific speaker; advises companies on democratizing experimentation |
| [chetan-sharma.md](individuals/chetan-sharma.md) | Chetan Sharma | Co-founder of Eppo (acquired by Datadog 2025); rigorous Substack on warehouse-native and sequential testing |
| [evan-miller.md](individuals/evan-miller.md) | Evan Miller | Wrote canonical "How Not To Run an A/B Test"; built most-used sample size calculator at evanmiller.org |
| [rommil-santiago.md](individuals/rommil-santiago.md) | Rommil Santiago | Founder of Experiment Nation (11k+ members); authored *Prove It or Lose It* (2025) |
| [martin-tingley.md](individuals/martin-tingley.md) | Martin Tingley + Netflix team | Netflix causal inference collective; published on GLM-based variance reduction and modular experiment infra |

---

## Papers

| File | Title | One-Line Description |
|------|-------|----------------------|
| [trustworthy-online-controlled-experiments.md](papers/trustworthy-online-controlled-experiments.md) | Trustworthy Online Controlled Experiments (Kohavi, Tang, Xu 2020) | The definitive practitioner textbook; covers OEC, SRM, pitfalls, organizational maturity |
| [cuped-paper.md](papers/cuped-paper.md) | Improving Sensitivity Using Pre-Experiment Data — CUPED (Deng et al., KDD 2013) | Invented CUPED; the canonical variance reduction technique now used industry-wide |
| [overlapping-experiments.md](papers/overlapping-experiments.md) | Overlapping Experiment Infrastructure (Tang et al., KDD 2010) | Google's layered experiment system; foundational for concurrent experiment design |
| [peeking-problem.md](papers/peeking-problem.md) | Peeking Problem / mSPRT (Johari et al.) | Formalizes the peeking problem and introduces always-valid inference via mSPRT |
| [srm-paper.md](papers/srm-paper.md) | SRM — Sample Ratio Mismatch detection and diagnostics | Systematic treatment of SRM as a validity check; diagnostic checklist |
| [objective-bayesian-ab-testing-deng.md](papers/objective-bayesian-ab-testing-deng.md) | Objective Bayesian Two Sample Hypothesis Testing (Deng et al., 2016) | Microsoft/Bing's empirical Bayes framework — prior learned from thousands of historical experiments |
| [empirical-bayes-multistage-testing.md](papers/empirical-bayes-multistage-testing.md) | Empirical Bayes Multistage Testing for Large-Scale Experiments (arXiv 2022) | Sequential + empirical Bayes hybrid (AMSET) with FDR control and adaptive stopping |
| [mmm-calibration-bayesian-priors.md](papers/mmm-calibration-bayesian-priors.md) | Media Mix Model Calibration With Bayesian Priors (Google Research, 2024) | Reparameterizes MMMs so ROAS is an explicit parameter — enables direct calibration from A/B experiment results |
| [heavy-tailed-monetization-variance-poststrat-2026.md](papers/heavy-tailed-monetization-variance-poststrat-2026.md) | Variance Reduction for Heavy-Tailed Monetization Metrics via Post-Stratification (SIGIR 2026) | Post-stratification + CUPED hybrid for heavy-tailed revenue metrics; 45% traffic reduction achieved at ShareChat |
| [ai-assisted-variance-reduction-kdd2026.md](papers/ai-assisted-variance-reduction-kdd2026.md) | AI-Assisted Variance Reduction in Randomized Experiments (KDD 2026) | Any AI prediction can be used as a CUPED covariate with a "do no harm" guarantee; validated on email marketing and platform experiments |
| [multi-experiment-analysis-linkedin-2026.md](papers/multi-experiment-analysis-linkedin-2026.md) | Multi-Experiment Analysis (Hosseini, LinkedIn, arXiv 2026) | Joint estimation across overlapping experiments producing corrected individual effects, combined launch effects, and conditional effects — no factorial pre-design needed; deployed at LinkedIn |
| [llm-ab-testing-surrogacy-2026.md](papers/llm-ab-testing-surrogacy-2026.md) | Statistical Foundations of LLM-based A/B Testing: A Surrogacy Framework for Human Causal Inference (arXiv 2606.17165, June 2026) | LLM outputs recover only 39% of human treatment effects raw; calibration closes the gap; "A/B testing on LLMs is correct only by assumption, not by design" — formalizes when LLM-based evaluation is valid |
| [mid-estimator-algorithm-comparison-kdd2026.md](papers/mid-estimator-algorithm-comparison-kdd2026.md) | A More Accurate Algorithm Comparison through A/B Testing using Offline Evaluation Methods — MID Estimator (Konishi et al., KDD 2026) | Introduces a "middle algorithm" that induces positive correlation between two A/B arms, cutting sample requirements ~50% for algorithm comparison experiments; bridges offline evaluation and live A/B testing |
| [policy-overlap-variance-reduction-jeunen-2026.md](papers/policy-overlap-variance-reduction-jeunen-2026.md) | Accelerating A/B-Tests with Counterfactual Estimation: Reducing Variance through Policy Overlap (Jeunen, arXiv July 2026) | When treatment and control policies agree on an action the outcome is pure noise — Δ-OPE exploits this structural overlap to reduce variance without changing the randomization assumption; especially relevant for ranking and recommender system experiments |
| [training-logs-model-comparison-icml2026.md](papers/training-logs-model-comparison-icml2026.md) | Can Training Logs Make Model Comparisons More Precise? (Huang, ICML Workshop 2026) | Early training log statistics serve as arm-specific CUPED covariates to reduce variance when comparing stochastically trained ML models; targeted covariate selection required — broad search backfires |
| [evaluating-long-term-industry-workshop-2026.md](papers/evaluating-long-term-industry-workshop-2026.md) | Evaluating for the Long Term: Learnings from Industry (26 co-authors from 15 platforms, arXiv 2608.08043, August 2026) | Cross-industry workshop consensus: sign reversals from short- to long-run effects are rare; autosurrogate (same metric, earlier) often hard to beat; experimentally-learned surrogates preferred; novelty effects concentrate in pricing and content quality |
| [bayesian-ab-testing-overview-spotify-2026.md](papers/bayesian-ab-testing-overview-spotify-2026.md) | Bayesian Inference Procedures for A/B Testing: An Overview (Schultzberg & Frånberg, Spotify, arXiv 2608.12949, August 2026) | Maps Bayesian A/B testing into 3-tier hierarchy (no error control → Bayes factor stopping → empirical Bayes); many commercial platforms default to Tier 1 with no peeking protection; Bayes factor stopping near-optimal for most cost functions |
| [sequential-sample-size-correction-spotify-2026.md](papers/sequential-sample-size-correction-spotify-2026.md) | A Closed-Form Sample Size Correction for Always-Valid Inference with Optional Stopping (Schultzberg, Spotify, arXiv 2606.18366, June 2026) | Closed-form k* factor replaces conservative "last-point" heuristic for sequential test sizing; saves 8–20% sample budget; validated on 713 production metrics at Spotify with median 9.5% saving |
| [s-rct-agent-simulation-2026.md](papers/s-rct-agent-simulation-2026.md) | Can AI Agents Simulate A/B Test Outcomes? A Validation Framework for Agentic Experimentation (Hut & Masoero, Amazon Science, arXiv 2608.02345, COLM 2026) | S-RCT framework formalizes AI-agent simulation of A/B tests; off-the-shelf LLM achieves sign overlap 0.70 on 67 historical marketing tests but overshoots effect magnitudes; calibration required before simulation can gate launch decisions |
| [network-interference-specification-testing-2026.md](papers/network-interference-specification-testing-2026.md) | Randomization Tests for Model Specification in Causal Inference under Network Interference (Tiwari & Basu, arXiv 2608.22890, August 2026) | First practical randomization test to check whether an exposure mapping model is correctly specified under network interference; asymptotically valid; fills the key diagnostic gap in interference-aware experimental analysis |
| [trustworthy-ab-patterns-winners-curse-kdd2026.md](papers/trustworthy-ab-patterns-winners-curse-kdd2026.md) | Trustworthy A/B Patterns and the Winner's Curse: Lessons from Eight Large-Scale Replications (Kohavi, Vermeer et al., KDD 2026) | 8 high-powered replications of popular UX patterns; only 2/8 significant in expected direction; exaggeration factors at 20/50/80% power are 130%/40%/13%; empirically grounds the winner's curse for practitioners |
| [persona-conditioned-agents-ab-simulation-emnlp2026.md](papers/persona-conditioned-agents-ab-simulation-emnlp2026.md) | Data-Driven Persona-Conditioned Agents for A/B Test Simulation (Benomar et al., Amazon, EMNLP 2026) | LLM agents grounded in real user behavioral data pre-screen A/B tests; 0.75–0.90 directional accuracy on 40-test benchmark — a filter, not a replacement for live experiments |
| [future-large-scale-experiments-nature-2026.md](papers/future-large-scale-experiments-nature-2026.md) | The Future of Large-Scale Experiments and Their Challenges in the Digital Era (Holtz, Deng, Tingley, Schmit et al., Nature Human Behaviour 2026) | 28-author Perspective mapping six open challenges: governance, privacy/ethics, long-term effects, time-adaptive studies, HTE, and GenAI |
| [robust-ab-decisions-farrell-2026.md](papers/robust-ab-decisions-farrell-2026.md) | Robust A/B Decisions (Farrell, Korganbekova & Misra, arXiv:2609.07633, September 2026) | Distributionally robust deployment rule replaces t-test threshold; 25% regret reduction on 552 advertising experiments; treats deployment uncertainty, not just experimental uncertainty |
| [testing-trends-online-experiments-google-2026.md](papers/testing-trends-online-experiments-google-2026.md) | Testing for Trends in Online Experiments (Haulk, Richardson & Soriano, Google, arXiv:2609.01973, September 2026) | Regression + jackknife method for detecting novelty/primacy time trends in A/B experiments; no cookie-cookie-day design required; practical slope test for every post-experiment analysis |
| [design-driven-inference-online-experiments-2026.md](papers/design-driven-inference-online-experiments-2026.md) | Design-Driven Inference for Online Experiments: Jointly Optimal Evidence Collection, Testing, and Estimation (Yu, Zhao & Zhu, arXiv:2610.07831, October 2026) | Jointly optimizing experimental allocation and evidence rule; block-orthogonal designs for multifactor A/B tests; universal MLE optimality from same allocation |
| [let-them-peek-group-sequential-2026.md](papers/let-them-peek-group-sequential-2026.md) | Let Them Peek: Group Sequential Designs for A/B Testing (Perini et al., Amazon Science + Stanford, arXiv:2610.27899, October 2026) | Group sequential stopping via predictive probability of success; 43.1% reduction in expected experiment duration; 76% effective platform capacity gain; false positive guarantees maintained |
| [from-more-to-better-cider-2026.md](papers/from-more-to-better-cider-2026.md) | From More to Better: Causal Inference and Digital Experimentation in the Age of AI (CIDER Roundtable, arXiv:2611.16335, November 2026) | 21-author CIDER perspective — Kohavi, Tang, Ya Xu + 18 others; maps three shifts for DS teams in the AI era: portfolio learning, evidence triangulation, and AI-product evaluation frameworks |
| [sitewide-impact-estimation-roblox-2026.md](papers/sitewide-impact-estimation-roblox-2026.md) | Making Experiment Results Comparable through Sitewide Impact Estimation (Zhang et al., Roblox, arXiv:2611.18411, November 2026) | Surface-level lift has only 0.20 Spearman rank correlation with sitewide impact across 139 Roblox experiments; coverage-factor method converts lift to sitewide impact for cross-surface prioritization |
| [ai-assisted-ab-experimentation-pitfalls-code-2026.md](papers/ai-assisted-ab-experimentation-pitfalls-code-2026.md) | Learnings and Pitfalls from AI-Assisted A/B Experimentation at Scale (Daley, Gorbachev et al., CODE@MIT 2026, arXiv:2611.04515) | Production deployment of an AI experimentation agent; three surprises: withholding context improved answers, usage was retrieval-heavy, agent eagerness creates p-hacking risk |
| [netflix-surrogate-index-200-ab-tests.md](papers/netflix-surrogate-index-200-ab-tests.md) | Evaluating the Surrogate Index as a Decision-Making Tool Using 200 A/B Tests at Netflix (Zhang, Kallus et al., arXiv:2311.11922, 2023) | 14-day auto-surrogate agrees with 63-day read ~95% of the time on 1,098 arms; never launched a significantly negative test; 2-week cycles can beat 2-month cycles on throughput |
| [linkedin-surrogate-metrics-guidelines.md](papers/linkedin-surrogate-metrics-guidelines.md) | Online Experimentation with Surrogate Metrics: Guidelines and a Case Study (Duan, Ba & Zhang, LinkedIn, arXiv:2106.01421, 2021) | Add surrogate prediction-error variance to the t-test or false positives inflate; 5 surrogate selection guidelines; PCH case study on 203 experiments (30 → 2 → 10 significant with adjustment + CUPED) |
| [cuped-five-questions-2026.md](papers/cuped-five-questions-2026.md) | Ensuring Trustworthy Online A/B Testing: Addressing Five Key Questions on CUPED (Zhang et al., arXiv:2606.18750, June 2026) | Corrects multi-arm and two-stage sampling CUPED variance estimators; confirms regression-based CUPED is robust to model misspecification; five practical questions on applying CUPED correctly |

---

## Articles

| File | Title | One-Line Description |
|------|-------|----------------------|
| [how-not-to-run-an-ab-test.md](articles/how-not-to-run-an-ab-test.md) | How Not To Run an A/B Test (Evan Miller) | Canonical peeking problem post; explains what peeking does to Type I error |
| [surprising-ab-test-results.md](articles/surprising-ab-test-results.md) | Surprising A/B Test Results (Kohavi et al.) | Catalog of experiments that contradicted expert intuition; why mandatory pre-registration matters |
| [doordash-experiment-capacity.md](articles/doordash-experiment-capacity.md) | DoorDash Experiment Capacity (DoorDash Engineering) | How CUPAC increased DoorDash's effective experiment capacity via ML-based variance reduction |
| [goodui.md](articles/goodui.md) | GoodUI | 650+ crowdsourced A/B test patterns from major companies — useful for hypothesis generation, not statistical evidence; no sample sizes or significance data |
| [abtest-design.md](articles/abtest-design.md) | abtest.design | 50 mobile/SaaS A/B test case studies (Duolingo, Uber, Pinterest) — wins-only, no statistical rigor, many implausibly large effect sizes; use only for paywall/onboarding hypothesis generation |
| [statsig-informed-bayesian-ab-testing.md](articles/statsig-informed-bayesian-ab-testing.md) | Informed Bayesian A/B Testing: Two Approaches (Statsig) | Risks of informed priors; empirical Bayes as the only defensible approach; Microsoft Bing as model |
| [eppo-frequentist-vs-bayesian-vs-sequential.md](articles/eppo-frequentist-vs-bayesian-vs-sequential.md) | Comparing Frequentist vs. Bayesian vs. Sequential (Eppo) | Structured tradeoff comparison; Spotify + Booking.com named as sequential adopters; Google reversed from Bayesian |
| [spotify-risk-aware-multi-metric.md](articles/spotify-risk-aware-multi-metric.md) | Risk-Aware Decisions in A/B Tests with Multiple Metrics (Spotify, 2024) | Four-category metric framework; beta corrections for guardrails; fully frequentist |
| [microsoft-ab-interactions-call-to-relax.md](articles/microsoft-ab-interactions-call-to-relax.md) | A/B Interactions: A Call to Relax (Microsoft ExP, 2023) | Empirical study across 4 products: interaction rate is 1-in-50,000 metric pairs; run tests concurrently |
| [statsig-detecting-interaction-effects.md](articles/statsig-detecting-interaction-effects.md) | Detecting Interaction Effects of Concurrent Experiments (Statsig, 2025) | 2×2 factorial split to test whether combined effect differs from sum; overlap + monitoring beats mutual exclusion |
| [statsig-speeding-up-ab-tests.md](articles/statsig-speeding-up-ab-tests.md) | Speeding Up A/B Tests with Discipline (Statsig, 2025) | Four levers: concurrent testing, proxy metrics (10× sample), CUPED (40% variance), adaptive allocation |
| [eppo-rethinking-experimental-impact.md](articles/eppo-rethinking-experimental-impact.md) | The Whole Is Less Than the Sum of Its Parts (Eppo/Sven Schmit, 2025) | Four reasons summed wins overstate impact: winner's curse, interactions, novelty decay, selection bias |
| [etsy-collective-impact-experiments.md](articles/etsy-collective-impact-experiments.md) | Understanding the Collective Impact of Experiments (Etsy, 2025) | Global holdout held out of all experiments for a quarter; sum of wins ≠ true collective product impact |
| [etsy-winners-curse-mitigation.md](articles/etsy-winners-curse-mitigation.md) | Mitigating the Winner's Curse in Online Experiments (Etsy, 2022) | Bayesian shrinkage with empirical prior fitted on historical lifts; adaptive discounting per experiment precision |
| [statsig-kaplan-meier-ab-retention.md](articles/statsig-kaplan-meier-ab-retention.md) | Kaplan-Meier: Visualizing A/B Test Retention (Statsig, 2025) | Survival analysis for retention experiments; handles censored data; 20–30% sensitivity gain over point-in-time retention metrics |
| [abadie-value-of-evidence-2026.md](articles/abadie-value-of-evidence-2026.md) | Estimating the Value of Evidence-Based Decision Making (Abadie, Agarwal, Imbens et al., 2026) | p < 0.05 rules leave 27–30% of attainable value on the table; empirical Bayes decision rules recover most of it — validated on 4,800+ Upworthy A/B tests |
| [growthbook-5-2-interleaving-hitl.md](articles/growthbook-5-2-interleaving-hitl.md) | GrowthBook 5.2: Interleaving Experiments and Human-in-the-Loop for Agents (GrowthBook, Nov 2026) | Open-source platform ships native interleaving (10–100× more efficient for ranking comparisons) and HITL governance layer for agentic experiment workflows |
| [growthbook-surrogate-index-lessons.md](articles/growthbook-surrogate-index-lessons.md) | Long-term effects: what I learned from trying the surrogate index (Poppius, GrowthBook, Nov 2026) | Weekly auto-surrogates over 3–6 months worked; 12-month predictions, engagement surrogates, and discount pull-forward broke it; validate with experiment splitting |
| [netflix-power-of-a-picture.md](articles/netflix-power-of-a-picture.md) | The Power of a Picture (Netflix, 2016) | Artwork drives 82%+ of browsing focus; winning patterns: emotional faces, villains, ≤3 people, regional variants — hypothesis source, no stats reported |
| [airbnb-listing-lifetime-value.md](articles/airbnb-listing-lifetime-value.md) | How Airbnb Measures Listing Lifetime Value (Airbnb, 2025) | Baseline vs. incremental vs. marketing-induced LTV; cannibalization via supply/demand production function — model-based incrementality, not experimental |
| [uber-forecasting-introduction.md](articles/uber-forecasting-introduction.md) | Forecasting at Uber: An Introduction (Smyl & Bell, Uber, 2018) | Classical vs. ML vs. hybrid forecasting; time-ordered backtesting, naive benchmarks, and prediction intervals |
| [meta-how-data-scientists-lead.md](articles/meta-how-data-scientists-lead.md) | How data scientists lead and drive impact at Meta (Analytics at Meta, 2025) | Embedded DS-per-team model; Ecosystem Score for network effects; year-long Messenger × Facebook experiment program as a leadership example |

---

## Tags in Use

`agentic-experimentation` · `data-quality` · `power-analysis` · `multi-arm` · `validity` · `creative-testing` · `hypothesis-generation` · `incrementality` · `cannibalization` · `ltv` · `forecasting` · `time-series` · `backtesting` · `prediction-intervals` · `surrogate-index` · `auto-surrogate` · `agentic-ai` · `behavioral-data` · `pre-screening` · `scientific-methodology` · `reproducibility` · `data-exploration` · `exposure-mapping` · `replication` · `underpowered-tests` · `ux-patterns` · `winner's-curse` · `randomization-tests` · `model-specification` · `algorithm-comparison` · `industry-consensus` · `novelty-effects` · `tier-framework` · `platform-evaluation` · `model-evaluation` · `policy-overlap` · `amplitude` · `checkout` · `proxy-metrics` · `robust-design` · `conditional-effects` · `conversion-optimization` · `marketing-measurement` · `micro-conversions` · `mmm` · `off-policy-evaluation` · `roas` · `empirical-bayes` · `frequentist-vs-bayesian` · `forms` · `always-valid-inference` · `attribution-window` · `bayesian` · `behavioral-economics` · `binary-outcomes` · `book` · `booking-com` · `brand-level` · `career` · `causal-inference` · `client-side-assignment` · `cluster-randomization` · `community` · `concurrent-experiments` · `continuous-deployment` · `crawl-walk-run-fly` · `culture` · `cupac` · `cuped` · `decision-theory` · `delayed-conversion` · `democratization` · `deployment-decision` · `difference-in-differences` · `distributionally-robust` · `engagement` · `eppo` · `ethics` · `experimental-meta-analysis` · `exposure-logging` · `false-positive` · `feature-flags` · `funnel` · `generalization` · `glm` · `governance` · `guardrail-metrics` · `heavy-tailed` · `heterogeneous-treatment-effects` · `holdout` · `hte` · `infrastructure` · `interference` · `interleaving` · `interrupted-time-series` · `layered-experiments` · `layers` · `llm-evals` · `long-term-effects` · `loss-aversion` · `marketplace` · `maturity-model` · `metric-design` · `mid-size-ecommerce` · `ml-covariate` · `ml-integration` · `mlrate` · `joint-estimation` · `mobile` · `mobile-ab` · `multi-experiment` · `modular-inference` · `monetization` · `msprt` · `multiple-testing` · `netflix` · `network-effects` · `non-technical-access` · `notifications` · `oec` · `organizational-maturity` · `outlier-treatment` · `overlapping-experiments` · `peeking` · `personalization` · `platform` · `platform-acquisition` · `platform-consolidation` · `policy-learning` · `post-stratification` · `practitioner-interviews` · `prognostic-score` · `quasi-experimental` · `ranking` · `rapid-iteration` · `regret` · `regression-to-mean` · `right-censoring` · `sample-size` · `sequential-testing` · `social-graph` · `srm` · `staged-rollout` · `stakeholder-communication` · `streak-mechanics` · `surprising-findings` · `surrogate-metrics` · `sutva` · `switchback` · `synthetic-control` · `time-adaptive` · `two-sided-markets` · `type-i-error` · `user-lifecycle` · `variance-reduction` · `warehouse-native` · `xlnt`
