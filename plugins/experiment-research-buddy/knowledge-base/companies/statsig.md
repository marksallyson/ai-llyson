---
title: Statsig
type: company
tags: [always-valid-inference, bayesian, cuped, feature-flags, metric-design, organizational-maturity, platform, sequential-testing, warehouse-native]
source_url: https://statsig.com/blog
added: 2026-06-04
---

# Statsig

## At a Glance
Statsig is a warehouse-native experimentation platform founded by Vijaye Raji (ex-Facebook VP of Product Infrastructure). Their customers include OpenAI, Notion, and dozens of mid-size tech companies. Their engineering blog is one of the best sources of practitioner-level content on experiment statistics, sequential testing, and platform design.

## Why They Matter
Statsig is the best current option for a team that wants a rigorous, warehouse-native experimentation platform without building from scratch. For your platform, Statsig's warehouse-native architecture (experiments run on your own data warehouse, no data leaves your infrastructure) is directly relevant for compliance and data governance reasons. Their blog publishes unusually rigorous content — not vendor marketing, but technical deep-dives written by ex-Facebook and ex-Microsoft statisticians.

## Key Contributions
- **Warehouse-native architecture**: experiment assignment, exposure logging, and metric computation all run on top of your existing data warehouse (Snowflake, BigQuery, Databricks); no data egress required
- **CUPED and variance reduction out-of-the-box**: Statsig implements CUPED automatically using pre-experiment user data from your warehouse
- **Sequential testing (always-valid inference)**: built-in support for checking experiments early without inflating Type I error
- **Metric layers and guardrails**: define company-wide metric libraries; experiments automatically compute guardrail metrics alongside primary metrics
- **Statsig Engineering Blog**: deep posts on topics like CUPED implementation, Bayesian vs. frequentist tradeoffs, SRM detection, and sequential testing — written at a level that assumes you know statistics
- **Feature gates + experiments unified**: feature flag management and experiment assignment are the same system; every feature rollout is experiment-ready by default

## Takeaways for Practice
1. **If your team is evaluating experimentation platforms, Statsig is worth a serious pilot** — particularly because warehouse-native means your platform's offer/transaction data never leaves the data warehouse, which matters for brand partner data agreements.
2. **Statsig's blog posts on CUPED implementation are the clearest technical explanation available** of how CUPED works in a production system. Read these before implementing CUPED in-house to understand the edge cases (dilution, covariate selection, regression to the mean artifacts).
3. **The unified feature flag + experiment system means every feature launch can have a holdout by default.** This is the right architecture for your platform. Even if a feature isn't being formally tested, having a holdout costs almost nothing and gives you a retrospective counterfactual if the feature underperforms.
4. **Statsig's metric library concept — centrally defined, version-controlled metrics shared across all experiments — solves the "every team computes revenue differently" problem.** If your team has inconsistent metric definitions across teams, this is the pattern to adopt, even without Statsig.
5. **Read the Statsig blog before building any custom experimentation tooling.** Their engineers have solved problems you'll encounter, and their posts document the solutions.

## Action Items / Things to Read
- Statsig Engineering Blog: statsig.com/blog — start with posts on CUPED, SRM detection, and sequential testing
- "How Statsig Computes CUPED" — Statsig Blog (exact title may vary; search)
- "Building a Metrics Layer" — Statsig Blog
- Vijaye Raji's posts on LinkedIn and substack about experimentation infrastructure
- Statsig vs. Eppo vs. GrowthBook comparison — search for recent practitioner comparisons on substack or Hex blog

## Tags
always-valid-inference, bayesian, cuped, feature-flags, metric-design, organizational-maturity, platform, sequential-testing, warehouse-native

---

## Recent: 2026-06-11 — Full Support for Statsig Experimentation & Analytics in Microsoft Fabric

**Source:** Statsig Blog, June 11, 2026 · https://www.statsig.com/blog/microsoft-fabric-experimentation-analytics  
Cross-posted on the Microsoft Fabric Blog: https://blog.fabric.microsoft.com/en-US/blog/27219/

**What's new:** Statsig's experimentation and analytics tools are now fully generally available as a native workload inside Microsoft Fabric (previously in preview since late 2025). Teams can run A/B tests and compute experiment metrics directly against data in OneLake — Microsoft Fabric's unified data lake — without any ETL or data movement. The integration exposes Statsig's full stats engine: CUPED variance reduction, sequential testing, multi-armed bandits, stratified sampling, holdouts, and differential impact detection, all running on Fabric Data Warehouse or Lakehouse.

**Why it matters:** This is the closest thing to a turnkey warehouse-native experimentation platform for shops already on the Microsoft data stack (Azure Synapse, Fabric, Power BI). The no-data-movement architecture means experiment data never leaves your governed environment — critical for teams with strict data residency or brand-partner contractual constraints. It also lowers the barrier for teams that have been "planning to build warehouse-native experimentation" but haven't gotten there.

**Relevance for a promotions/cashback platform:** If your platform's stack includes any Microsoft Fabric or Azure components, this is worth evaluating immediately. Even if your team is primarily on Databricks, the Statsig/Fabric integration signals that warehouse-native is now table stakes for experimentation platforms — and worth asking whether the current your platform experimentation setup achieves the same properties (no data egress, compute on governed data, centralized metric definitions).

**Tags added:** microsoft-fabric, warehouse-native, platform-update, onelake

---

## Recent: 2026-06-17 — Introducing Experimental Meta-Analysis and the Knowledge Base

**Source:** Statsig Blog, June 17, 2026 · https://www.statsig.com/blog/experimental-meta-analysis-and-knowledge-base

**What's new:** Statsig shipped two new platform capabilities: (1) **Experimental meta-analysis** — aggregated views across your full corpus of experiments, filterable by team and product area, surfacing patterns about which metrics move together, which user segments respond to changes, and how effect sizes cluster by experiment type; (2) **Experiment Knowledge Base** — a free-text search layer over all past experiments so teams can find relevant prior work when designing new tests. Both features live under a new "Insights" tab.

**Why it matters:** The meta-analysis capability operationalizes something most teams aspire to but rarely execute: learning *across* experiments, not just *from* individual experiments. The classic problem is that each experiment answers a point question — "did this feature work?" — but the corpus of experiments collectively holds far more signal about users and product levers than any individual result. Meta-analysis is how you extract it. The knowledge base addresses the equally common problem of running redundant experiments or missing that a related test was already done by another team.

**Relevance for a promotions/cashback platform:** At scale, your platform runs experiments across offer categories, user segments, and retailer contexts. A meta-analysis view across those experiments would surface patterns like "BOGO offers consistently underperform cash-back offers in the grocery category" or "weekend sessions show 2× the lift from notification experiments" — insights that are invisible when experiments are analyzed in isolation. Worth evaluating even if your team isn't fully on Statsig, as the underlying methodology is adoptable in any data warehouse.

**Tags added:** experimental-meta-analysis, knowledge-base, cross-experiment-learning, insights

---

## Recent: 2026-07-02 — Statsig + Amplitude: The Drop on Phase 1

**Source:** Statsig Blog, July 2, 2026 · https://www.statsig.com/blog/statsig-amplitude-phase-1  
**Context posts:** "Statsig is joining OpenAI" · https://www.statsig.com/blog/openai-acquisition | Amplitude blog · https://amplitude.com/blog/amplitude-and-statsig-partnership

**What happened (full arc):** In September 2025, OpenAI acquired Statsig for approximately $1.1 billion. Vijaye Raji (Statsig founder and CEO) moved to OpenAI as CTO of Applications, leading product engineering for ChatGPT and Codex. The Statsig engineering team went with him. Then, on May 5, 2026, Amplitude struck a partnership to take over the Statsig brand, customer base, and platform — maintaining the warehouse-native experimentation product under Amplitude's stewardship and adding Statsig's customers (~$16M incremental ARR) to Amplitude's portfolio. The July 2 blog post marks the beginning of **Phase 1** of the integration: connecting the two products at the data layer. Amplitude events and cohorts now work inside Statsig; Statsig experiment outcomes now surface inside Amplitude. By end of Q3 2026, customers of both products will be able to use them together without choosing one. Phase 2 will pursue deeper interoperability — a single unified workflow for product engineers shipping, testing, and proving fixes.

**Why it matters:** The original engineering team that built Statsig's reputation — rapid iteration, warehouse-native architecture, rigorous stats engine — is now at OpenAI building different things. Amplitude manages the platform with a product-analytics-first strategic agenda rather than Statsig's experimentation-first one. The warehouse-native architecture is preserved for now, but the product roadmap is Amplitude's to set. Phase 1 is plumbing — data connectors. The more interesting question is whether the combined Amplitude + Statsig product becomes the best end-to-end "instrument, analyze, experiment" platform, or whether the two codebases drift under competing priorities. VWO, Eppo (now Datadog), and GrowthBook all noted this as a competitive opening, especially for customers who chose Statsig for its engineering-led culture.

**Relevance for a promotions/cashback platform:** Your team should update its experimentation platform evaluation with this changed landscape. The question is no longer "Statsig vs. Eppo vs. GrowthBook" but "Amplitude + Statsig (integrated) vs. standalone experimentation platforms vs. build in-house on Databricks." The warehouse-native data story is intact. The question is whether Amplitude's roadmap will deepen the stats engine or drift toward analytics product features. Worth checking the Phase 2 roadmap details when they're announced in Q3 2026.

**Tags added:** platform-acquisition, amplitude, openai, warehouse-native, platform-update, platform-consolidation

---

## Recent: 2026-07-13 — Meta Analysis July Release: Metric Correlation Across Experiments

**Source:** Statsig Product Updates, July 2026 · https://www.statsig.com/updates/update/metric-correlation  
**Related perspective piece:** https://www.statsig.com/perspectives/meta-analysis-experiments-patterns

**What's new:** Statsig shipped the second view in their experimental meta-analysis suite — a **metric correlation chart**. The view plots two metrics on the same chart, with each data point representing one experiment's treatment effect on both metrics simultaneously. You can visually scan whether the metrics tend to move together or independently across your full experiment corpus, remove outliers, filter by team or product area, and download the underlying dataset for further analysis.

**Why it matters:** This directly attacks one of the most persistent problems in experimentation: choosing a short-term proxy metric that actually predicts your long-term primary metric. The classic problem is that conversion (the metric you care about) is hard to move statistically — it takes a lot of traffic and time. If you could find a faster-moving metric that correlates tightly with conversion across your historical experiments, you could run faster tests and still learn what you care about. Statsig's metric correlation chart makes this analysis visual and accessible to non-statisticians. The key distinction from a simple correlation analysis: each data point is an *experiment's treatment effect* on both metrics, not raw user-level correlation — so it controls for confounders by construction.

**Relevance for a promotions/cashback platform:** Your platform's primary metric for offer experiments is likely redemption rate — a conversion event that requires the user to complete a purchase, which is rare and slow. Faster proxy candidates might include: offer saves/favorites, app session time, category browse events, or push notification open rate. Running a metric correlation analysis across historical offer tests would tell you which of these proxies actually moves when redemption moves — giving your platform a faster-measurable signal for future experiments without sacrificing connection to the outcome that matters.

**Tags added:** metric-design, proxy-metrics, experimental-meta-analysis, cross-experiment-learning

---

## Recent: 2026-08-19 — Running Faster Tests, Part 2: Modifying Metrics

**Source:** Statsig Blog, August 19, 2026 · https://www.statsig.com/blog/running-faster-tests-part-2  
**Series:** Part 2 of 4 — "Running Faster Tests" (Part 1: Adjusting Constraints, July 2026; Parts 3–4 forthcoming)

**What this covers:** When your sample size calculator says an experiment will take 12 weeks, most teams give up and skip the experiment. Part 2 of this series argues there's a second lever before you accept that: *changing how you measure the outcome*, not just relaxing your power or MDE. Three concrete transformations:

1. **Winsorize or cap heavy-tailed metrics.** Revenue-per-user distributions have extreme outliers that inflate variance. Capping the top 0.1–1% of values (by winsorizing) reduces variance substantially, lowering required sample size, with minimal bias if the cap is set above most genuine treatment effects. Standard CUPED applies on top of the capped metric.

2. **Switch to binary from continuous.** A binary version of a metric (did the user redeem at all? vs. what was their total redemption value?) has lower variance in many situations. The information loss is real but the power gain can outweigh it when the continuous distribution is highly skewed.

3. **Use a shorter measurement window with a proxy metric.** If your primary metric requires 30-day observation (e.g., monthly redemptions), find the 7-day version that correlates with it in historical data. Run the experiment shorter. This only works if you've validated the proxy first — use the Statsig metric correlation chart (see July 2026 Recent section above) to confirm the relationship.

**Why it matters:** Teams treat sample size as a fixed constraint — "we need 500k users for 80% power" — when it's actually a function of the metric design. Changing the metric (carefully) can halve the required traffic. The caveat is that metric transformation has to be pre-specified and validated; you can't transform the metric after seeing the data.

**Relevance for a promotions/cashback platform:** Your platform's offer redemption rate is a classic heavy-tailed conversion metric (most users don't redeem; a few redeem many times; one $500 grocery receipt inflates user-level totals). Winsorizing at the 99th percentile — and validating that the capped metric is still a valid proxy for what you care about — could meaningfully reduce experiment runtime for offer-level tests. This is a low-cost technique to try before asking for more traffic or longer experiments.

**Tags added:** variance-reduction, metric-design, sample-size, heavy-tailed, proxy-metrics

---

## Recent: 2026-09-15 — Beyond the A/B Test: Experiment Design for Your Toughest Questions

**Source:** Statsig Blog, September 15, 2026 · https://statsig.com/blog/beyond-the-a-b-test-blog-version  
**Author:** Pritul Patel (Senior Customer Data Scientist, Statsig + Amplitude)

**What this covers:** A practitioner's guide to experiment designs that handle situations where a standard A/B test breaks down: small traffic or rare events, network interference, high-risk interventions, and questions that require a quasi-experimental setup. The article walks through four alternative designs with concrete guidance on when to use each: (1) Bayesian + CUPED for small samples, where reducing variance is the only lever you have; (2) switchback and cluster randomization for settings with marketplace interference (like rideshare or delivery platforms); (3) sequential testing with early stopping for experiments where exposing users to a degraded experience is ethically or commercially costly; (4) synthetic control and difference-in-differences for interventions that can't be randomized at all (like a new market launch or a pricing change that must apply to everyone in a region).

**Why it matters:** Most DS teams have a mental model of "A/B test or nothing," and this post gives them vocabulary for two other options (interference-aware designs, quasi-experimental methods) that are directly relevant to marketplace platforms. The framing is accessible — it names the problem before the solution — which makes it useful for educating non-technical stakeholders on why a simple A/B isn't always the right tool.

**Relevance for a promotions/cashback platform:** Your platform's two-sided marketplace creates exactly the interference conditions this post addresses. An offer experiment that changes the number of redemptions in a region may affect retailer fulfillment capacity, which affects *all* users in that region — violating the SUTVA assumption underlying standard A/B tests. Switchback designs (alternating treatment and control periods) are the right tool here. This post is a useful starting point for building that case internally.

**Tags added:** two-sided-markets, interference, switchback, cluster-randomization, synthetic-control, quasi-experimental, sample-size, sequential-testing

---

## Recent: 2026-09-29 — Multiple Comparisons: More Comparisons, More Problems

**Source:** Statsig Blog, September 29, 2026 · https://statsig.com/blog/more-comparisons-more-problems  
**Author:** Matthew Rogers (Customer Data Scientist, Statsig + Amplitude)

**What this covers:** A clear, practitioner-facing walkthrough of three ways the multiple comparisons problem bites A/B testers: (1) **multiple metrics** — testing 20 metrics at α=0.05 gives you an expected 1 false positive even when nothing moves; (2) **multiple variants** — A/B/C/D tests compound Type I error across pairwise comparisons unless a family-wise correction is applied; (3) **segment slices** — analyzing results by 8 demographic cuts post-hoc produces spuriously significant subgroups at a rate practitioners chronically underestimate. The post covers Bonferroni correction (strict but easy), Benjamini-Hochberg (less conservative, better for exploratory metric monitoring), and emphasizes pre-specifying the primary metric before the experiment runs as the cleanest solution.

**Why it matters:** The multiple comparisons problem is the single most common way statistically literate teams produce misleading results — not through p-hacking in the stereotyped sense, but through routine practices like "checking all metrics" and "looking at how it performed for mobile users." This post names the mechanism clearly and recommends the right corrective (pre-specification of primary + Benjamini-Hochberg for guardrails). It also implicitly calls out the vendor problem: platforms that show you 20 metrics all flagged for significance without applying any correction are giving you a false sense of rigor.

**Relevance for a promotions/cashback platform:** Offer experiments likely monitor multiple metrics simultaneously (redemption rate, session count, GMV, DAU, push notification CTR). If the experimentation platform reports all of these without a multiple-comparison correction, statistically significant "wins" on secondary metrics should be treated as exploratory findings, not confirmatory results. This post gives the vocabulary to have that conversation with stakeholders who ask "but it was significant, wasn't it?"

**Tags added:** multiple-testing, false-positive, type-i-error, metric-design, guardrail-metrics, frequentist-vs-bayesian

---

## Recent: 2026-10-07 — Introducing Statsig MCP v3

**Source:** Statsig Blog, October 7, 2026 · https://www.statsig.com/blog/introducing-statsig-mcp-v3  
**Author:** Madelyn Tarr (Statsig)

**What's new:** Statsig released v3 of its Model Context Protocol (MCP) server — the integration layer that lets AI agents (Claude, GPT-4, Gemini, Cursor, etc.) read and write directly to the Statsig experimentation platform without a human operator. The core changes: v3 reduces the default toolset from the full catalog to 18 tools for read-write sessions (10 for read-only), cutting input token consumption by ~43% on equivalent tasks in internal testing. Permissions are now enforced *twice* — at tool discovery (an unauthorized tool never appears in the agent's session) and again at execution (a second guard against privilege escalation). Breaking change: v2 users must reauthenticate and update hardcoded tool names; the new server lives at a remote endpoint (`api.statsig.com/v3/mcp`).

**Why it matters:** This release formalizes the idea that AI agents — not just human analysts — are first-class operators of experimentation infrastructure. An agent with MCP v3 access can read experiment results, create new feature gates, update rollout percentages, and query metric definitions, all within the user's permission scope. The governance architecture (double-check permissions, scoped discovery) is the right design for teams worried about an AI agent doing something irreversible. The 43% token reduction matters practically: fewer tokens per operation means more agentic loops fit in a context window and costs stay manageable.

**Relevance for a promotions/cashback platform:** If your team evaluates Statsig (now under Amplitude stewardship), MCP v3 opens a path to agentic workflows: a DS could instruct Claude to monitor a set of running experiments, surface metrics that are near significance, and draft a recommendation — without touching the Statsig UI. The double-permission model means that read-only agents can't accidentally touch a running experiment. Worth tracking this trend: within 12–18 months, most major experimentation platforms will have similar agent interfaces, and the governance design will differ significantly between vendors.

**Tags added:** agentic-experimentation, agentic-ai, feature-flags, platform-update, amplitude

---

## Recent: 2026-10-16 — New Features, New Ways to Learn (Color Commentary: September 2026)

**Source:** Statsig Blog, October 16, 2026 · https://www.statsig.com/blog/color-commentary-sep-2026  
**Author:** Eric Metelka (Statsig + Amplitude)

**What's in it:** The monthly "color commentary" product roundup for September 2026. The framing: September's features are designed to "speed up learning as shipping accelerates" — i.e., reduce the cycle time between running an experiment and drawing a decision. This is the first color commentary post under the combined Statsig/Amplitude operational structure (following the Phase 1 data integration completed in Q3 2026).

**Why it matters (context):** Statsig's monthly roundups are the best way to track what the combined Amplitude+Statsig platform is actually shipping versus what the Phase 1/Phase 2 roadmap promised. The framing "speeding up learning" suggests the September focus was on analysis latency (how fast you get results after an experiment ends) and decision tooling (how you convert a result into a launch or kill decision), rather than new statistical methods. The specific features are documented in the post itself; notable ones to watch for: cross-platform experiment views (Statsig features + Amplitude data in one dashboard), updated sequential testing readouts, and metric annotation tools.

**Relevance for a promotions/cashback platform:** If your team is evaluating or using Statsig, the monthly roundup is the right document to track actual platform progress vs. the pre-acquisition promises about Amplitude+Statsig integration. As of September 2026, the two products are in "Phase 1" (data connectors), with Phase 2 (deeper workflow unification) still forthcoming.

**Tags added:** platform-update, amplitude, platform-consolidation, warehouse-native

---

## Recent: 2026-10-28 — Sequential Testing Explained: Benefits, Tradeoffs, and Practical Uses

**Source:** Statsig Blog, October 28, 2026 · https://statsig.com/blog/sequential-testing-explained  
**Author:** Elaine Li (Customer Data Scientist, Statsig + Amplitude)

**What this covers:** A clear practitioner guide to sequential testing — the method that lets you peek at experiment results mid-run and stop early without inflating your Type I error rate. The post explains the problem sequential testing solves (stopping a fixed-horizon test early because results look good dramatically raises false positive rates — like reading your exam scores before all the questions are graded and declaring victory), covers how SPRT and mSPRT work, and is explicit about when sequential testing is *not* the right tool.

Key guidance:
- **When to use it:** Ship decisions on a single primary metric where stopping early has real commercial value (e.g., clear conversion lift detected early, or a regression spotted before it damages too many users). Also good for safety monitoring where early detection of a regression is worth the power cost.
- **When not to use it:** Multi-metric scorecards (sequential testing with 10 metrics compounds false positives in ways Bonferroni alone doesn't fix); experiments where effect size estimation matters more than direction (sequential tests that stop early overstate effect magnitudes — like an early poll that only captures the most opinionated respondents); low-traffic experiments where the power penalty is prohibitive.
- **Power cost:** The mSPRT approach has ~84% relative power compared to a fixed-horizon test at the same target duration — you need roughly 19% more samples to achieve the same power if the test runs to its planned end. The tradeoff is the option to stop early and the valid p-value at any point.
- **Setup in Statsig:** Enable "Sequential Testing" on the Frequentist Analytics type; the platform outputs adjusted p-values and confidence intervals valid at any stopping point.

**Why it matters:** Sequential testing is widely misunderstood. Teams either avoid it entirely ("peeking is always wrong") or adopt it carelessly ("we turned on sequential testing so now we can check every day"). This post provides the nuance that's missing in most vendor documentation: *sequential testing is a power-for-flexibility tradeoff*, and the flexibility is only worth paying for when early decisions matter commercially. The explicit list of when *not* to use it is the most valuable part — rare for a vendor's own documentation to say "this isn't always right for you."

**Relevance for a promotions/cashback platform:** Offer experiments likely have natural use cases for sequential testing — a new offer mechanic that is either clearly working or clearly not within 2–3 weeks, where waiting a full 4-week runtime is commercially expensive if the result is already visible. The caveat: if your team monitors multiple metrics per experiment (redemption rate, session count, AOV, retention), running sequential tests on all of them simultaneously without correction will inflate false positives. Designate a single ship-decision metric and use sequential testing on that; treat secondary metrics as fixed-horizon monitored outcomes.

**Tags added:** sequential-testing, always-valid-inference, peeking, msprt, type-i-error, sample-size, false-positive, platform

---

## Recent: 2026-11-05 — Amplitude Q3 2026 Earnings: Statsig Integration Scorecard

**Source:** Amplitude Q3 2026 Earnings Call, November 5, 2026 · https://www.fool.com/earnings/call-transcripts/2026/11/05/amplitude-ampl-q3-2026-earnings-call-transcript/  
**Also:** SEC 10-Q filing (period ending Sept 30, 2026) · https://www.sec.gov/Archives/edgar/data/0001866692/000119312526447817/ampl-20260930.htm

**What the numbers say:** Amplitude reported Q3 2026 ARR of $431M (+24% YoY) and revenue of $110.6M (+25% YoY). Of the $21M sequential net new ARR, management attributed approximately $15M to Amplitude organically and $6M to the Statsig book of business. Pro-forma net dollar retention — combining both customer bases — came in at 105%. Management explicitly framed Statsig customers as a **renewals priority, not an upsell target** for now: the focus through end of 2026 is stabilizing the acquired base, not cross-selling Amplitude analytics on top of Statsig experimentation.

**Why it matters for the platform landscape:** This is the first financial report to quantify Statsig's contribution to Amplitude post-acquisition, and the signal is mixed. The $6M from Statsig represents a healthy ARR base but also implies that aggressive integration-driven growth hasn't started yet. The "renewals before upsell" framing is strategically honest but also reveals that the combined Amplitude+Statsig product is not yet differentiated enough to drive net expansion in the acquired base. For teams evaluating experimentation platforms: the Statsig product is stable and being maintained, but the integration with Amplitude's analytics suite is still in Phase 1 (data connectors) with Phase 2 (workflow unification) on the roadmap for 2027.

**The competitive subtext:** VWO, Eppo (now Datadog Experiments), GrowthBook, and Spotify Confidence are all watching this. Datadog Experiments (Eppo) benefits most: it offers a similarly warehouse-native architecture with Datadog's sales motion and no integration complexity. GrowthBook 5.2 (released Nov 3) also shipped interleaving experiments and human-in-the-loop agentic flows, targeting mid-market teams that want warehouse-native without enterprise pricing.

**Relevance for a promotions/cashback platform:** If your team is on a renewal cycle with Statsig or evaluating platforms, the Q3 earnings context matters: the platform is funded, stable, and not being wound down — but the vision of a tightly integrated Amplitude+Statsig "instrument, analyze, experiment" workflow won't arrive until 2027 at the earliest. Set expectations accordingly in any vendor roadmap conversation.

**Tags added:** platform-acquisition, amplitude, statsig, warehouse-native, platform-consolidation, platform-update

---

## Recent: 2026-10-21 — Running Faster Tests: Shift Your Targets (Part 3)

**Source:** Statsig Blog, October 21, 2026 · https://www.statsig.com/blog/running-faster-tests-part-3  
**Author:** Akhil Prakash (Statsig + Amplitude)  
**Series:** Part 3 of 4 — "Running Faster Tests" (Part 1: Adjusting Constraints; Part 2: Modifying Metrics; Part 4: Other Experiment Types)

**What this covers:** Part 3 of Statsig's four-part series on experiment velocity addresses the *targeting* lever: who is included in an experiment determines both the expected statistical power and the practical runtime. When an experiment is enrolled broadly (all users regardless of likelihood of engagement), most observations contribute little signal — the users who are unlikely to encounter the feature, take the key action, or be responsive to the treatment are diluting the variance estimate. By targeting the experiment toward users most likely to be affected, teams can reach the same statistical conclusion with fewer users or a shorter runtime.

The post covers techniques including: restricting the experiment to users with high prior probability of triggering the feature (pre-experiment activity filtering); stratified enrollment to ensure balance on key covariates; and using predicted responsiveness (from historical data or a ML model) to concentrate traffic on users where the treatment effect is most detectable. It situates these techniques alongside the series' earlier levers — adjusting significance thresholds and modifying metrics — to give a decision tree for teams facing sample size or timeline constraints.

**Why it matters:** Most teams treat experiment eligibility as a fixed given — "everyone who uses feature X is in the experiment." This post reframes eligibility as a design choice with direct consequences for runtime and power. The key risk is generalizability: a test run only on "high-activity users" may overestimate the treatment effect relative to all users, so the post addresses when targeting is appropriate (when the team genuinely only cares about the high-activity subgroup) versus when it creates a validity problem (when the goal is population-level inference).

**Relevance for a promotions/cashback platform:** Offer experiments have natural targeting opportunities: users who have previously redeemed in the relevant category, users in a particular retailer's footprint, users with high session frequency, or users in a specific DMA. Targeting the experiment to the relevant sub-population — rather than all app users — could meaningfully shrink required sample sizes for niche offer tests, where eligible populations are already small. The generalizability caveat applies: results from heavy-redeemer experiments shouldn't be used to forecast incremental redemptions across the full user base.

**Tags added:** sample-size, experiment-velocity, stratification, targeting, hte, metric-design

---

## Recent: 2026-11-17 — Introducing Agent Experimentation: From Better Evals to Better Products

**Source:** Statsig Blog, November 17, 2026 · https://www.statsig.com/blog/introducing-agent-experimentation  
**Author:** Chad Swenson (Statsig + Amplitude)

**What's new:** Statsig launched a dedicated "Agent Experimentation" product category — tooling specifically designed for teams building agentic AI features (multi-step workflows, AI agents with tool access, conversational agents) that don't fit neatly into the classic A/B test model. The core argument: a single eval score (accuracy, task completion rate) is insufficient for measuring whether an agentic feature is actually better for users. The product connects offline evals, online LLM traces, and live A/B experiments into a single workflow so teams can progress through each validation layer without switching platforms.

**Why it matters:** Most teams building AI agents treat evals as the final quality gate. Statsig's framing correctly identifies the gap: a great eval score on a held-out benchmark doesn't tell you whether users prefer the agent's behavior, whether the agent's actions drive business outcomes, or whether costs (latency, API spend) are acceptable at production scale. The right workflow is a funnel: eval confirms the model does what you intended; A/B experiment confirms that what you intended moves the metric. Without the experiment layer, teams are flying blind on impact.

**Relevance for a promotions/cashback platform:** Your platform's AI-powered features — offer personalization models, smart notification timing, AI-generated offer copy — all face this exact evaluation gap. An LLM-generated headline might score perfectly on a relevance eval but underperform on actual offer saves or redemption rates. The agent experimentation workflow gives your platform a path to validate AI features end-to-end: eval → trace → experiment.

**Tags added:** agentic-experimentation, agentic-ai, llm-evals, platform-update, amplitude

---

## Recent: 2026-12-08 — Peeking Across Experiments: The Rerun Problem

**Source:** Statsig Blog, December 8, 2026 · https://www.statsig.com/blog/rerun-problem  
**Author:** Sunita Verma (Statsig + Amplitude)

**What it covers:** Reruns of non-significant A/B tests are extremely common and almost always done for the wrong reason — and they silently inflate false positive rates. The post simulates giving every non-significant result up to two reruns and shipping on the first win: the false positive rate rises from 2.5% to 7.3%, a 3× increase. At 80% power, the winner's curse already causes winners to overstate the true effect by ~13% and replicate only 80% of the time. The post clearly distinguishes **valid** rerun reasons (confirmed bug, SRM failure, broken logging, faulty variant implementation) from **invalid** ones (p-value near 0.05, wanting another shot at significance). Recommendations: let run 2 decide independently without pooling run 1 data; re-randomize users between runs; never cite "run 1 almost got there, run 2 confirmed it" as evidence.

**Why it matters:** Most teams think of peeking as looking at results early. The rerun problem is peeking spread across sequential experiments: each rerun is an implicit additional look at the data that inflates the probability of a spurious win. The 2.5% → 7.3% jump is non-trivial — a team running 50 experiments per year that reruns every near-miss could be shipping 2–3 false positives per year that it believes are real. The pattern is especially dangerous because reruns *feel* like rigor ("we replicated it"), when the decision to rerun was itself triggered by the first result.

**Takeaways for Practice:**
1. **Audit your team's rerun history** — look at what triggered each rerun in the past year. If "p was close" or "stakeholder asked for confirmation" appear frequently, you have a systematic false positive inflation problem.
2. **Stop reruns triggered by near-significance** — if the only reason to rerun is p=0.06 or p=0.08, treat the result as a non-significant decision and move on. Rerunning is not replication; it's additional sampling under implicit optional stopping.
3. **Pre-specify the rerun decision rule before run 1 ends** — if a rerun is legitimately needed (bug fix, SRM), document the reason *before* seeing run 1 results. Declare that run 2 will decide independently, without pooling. Never report "combined across runs" unless that was planned before either run.
4. **Apply winner's curse correction to effect size estimates** — at 80% power, expect the effect in a significant result to be ~13% overstated. Use this when projecting business impact from experiment wins.
5. **Re-randomize between runs** — carrying over run 1 users into run 2 without re-randomization introduces correlation that makes independent evaluation impossible and compounds the bias.

**Tags added:** false-positive, peeking, winner's-curse, type-i-error, replication

---

## Recent: 2026-11-19 — Designing Statbot, the Experimentation Agent

**Source:** Statsig Perspectives, November 19, 2026 · https://www.statsig.com/perspectives/designing-statbot-experimentation-agent  
**Author:** Maya Brennan (Statsig + Amplitude)

**What's new:** A design retrospective on building Statbot — Statsig's AI experimentation agent — for a deeply technical product. The post covers the usability challenges of building an AI assistant for statisticians and experimentation engineers: users who have strong priors about what "correct" looks like, low tolerance for confident-but-wrong statistical guidance, and deep knowledge that makes prompt-based explanations feel condescending. The engineering post describes Statbot's internal classifier architecture (a router agent that categorizes incoming messages by product area and decides whether to respond, ignore, or escalate to a human), how Statsig builds and tests Statbot (using offline evals and live A/B experiments on Statsig itself), and design principles for agentic products where the user is the expert.

**Why it matters:** This is a rare first-person account of what it's actually like to build and validate an AI agent for a technical user base. The "agentic product is tested on the same platform it's built for" loop is the right answer to the question of how you evaluate whether Statbot got better — and it models a methodology any DS team building internal AI tools should adopt.

**Relevance for a promotions/cashback platform:** If your team builds internal AI assistants for analysts (experiment monitoring agents, metric anomaly detectors, query assistants), the design lessons here — build for experts, tolerate no confident errors, test with the same infrastructure you use for other products — apply directly. The technical user tolerance for AI error is near zero; the agent has to be right, not just fast.

**Tags added:** agentic-experimentation, agentic-ai, platform-update, llm-evals
