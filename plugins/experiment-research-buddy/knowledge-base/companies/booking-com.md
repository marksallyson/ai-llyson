---
title: Booking.com
type: company
tags: [democratization, funnel, guardrail-metrics, metric-design, non-technical-access, organizational-maturity, platform, sequential-testing, two-sided-markets]
source_url: https://booking.ai
added: 2026-06-04
---

# Booking.com

## At a Glance
Booking.com runs 25,000+ concurrent experiments — one of the highest densities of any company globally. Lukas Vermeer built both the technical infrastructure and the organizational culture that made this possible, including giving non-technical product and marketing teams access to run experiments without engineering support.

## Why They Matter
Booking.com is the canonical case study for "democratized experimentation at scale." Their story is especially relevant to your platform because promotions and offer design decisions are often made by brand/marketing teams, not engineers — and the gap between "who runs experiments" and "who makes decisions" is where experimentation culture either grows or dies. Booking's approach of building trust through education, clear metric ownership, and guardrail systems is directly replicable.

## Key Contributions
- **25k+ concurrent experiments**: achieved through strict layering, automated guardrail checking, and decentralized ownership
- **Non-technical experiment authoring**: product managers and marketers can define and launch experiments via UI without engineering tickets
- **"Democratizing Online Controlled Experiments at Booking.com"** (Vermeer et al., 2019): academic paper documenting the culture and infra work
- **Guardrail metrics system**: automated alerts if any business-critical metric degrades below a threshold during an experiment, regardless of the primary metric
- **Conversion funnel experimentation**: Booking runs experiments at every stage of the booking funnel — including pricing, trust signals, and urgency messaging — with clear incrementality framing
- **Trust-building through education**: internal certification programs, experiment review boards, and mandatory training before teams can own experiments

## Takeaways for Practice
1. **Guardrail metrics are non-negotiable.** For every experiment, define 2-3 guardrails (e.g., app crash rate, unsubscribe rate, brand-funded offer budget burn) that trigger a stop if breached, regardless of whether the primary metric improves. Booking bakes this into the platform; if your team doesn't have it, document it manually in every experiment design.
2. **If brand/category managers want to test offer design but can't get engineering time, the bottleneck is cultural and tooling, not statistical.** Booking's answer was self-serve experiment tooling. Your platform's short-term answer might be templatized experiment requests with pre-built analysis notebooks.
3. **Democratization without education creates bad experiments.** Booking required training before teams could launch. Any push to expand experiment access on your platform should be paired with a "what makes an experiment trustworthy" guide.
4. **For offer experiments with urgency or scarcity messaging (e.g., "Offer expires in 3 days"), Booking's conversion funnel testing is directly relevant.** They've run thousands of these and have a clear framework for measuring funnel lift vs. baseline churn.
5. **Read Vermeer's 2019 paper as a blueprint for building internal experimentation culture.** It's one of the most practical org-building documents in the field.

## Action Items / Things to Read
- Vermeer et al. (2019) "Democratizing Online Controlled Experiments at Booking.com" — arXiv:1710.08217
- booking.ai blog — https://booking.ai
- Lukas Vermeer's conference talks (search YouTube: "Lukas Vermeer experimentation")
- "It's All A/Bout Testing: The Netflix Experimentation Platform" vs. Booking.com blog post comparison — good contrast in cultures

## Tags
democratization, funnel, guardrail-metrics, metric-design, non-technical-access, organizational-maturity, platform, sequential-testing, two-sided-markets

---

## Recent: 2026-03-24 — Scaling Experimentation Quality at Booking.com

**Source:** Booking.com ML & DS Blog (booking.ai), March 24, 2026 · Edgar Cano, Daisy Duursma, Nils Skotara, Melanie Mueller  
**URL:** https://booking.ai/scaling-experimentation-quality-at-booking-com-726152ee4ef0

**Context:** Booking.com found that 80% of experiments on their internal platform lacked a power calculation — experiments were being launched under-powered and teams didn't know it. This post describes the systematic response: a three-pillar Experimentation Quality metric and tooling built into the platform to enforce it.

**Core contribution — Three-pillar Quality metric:**  
Quality is decomposed into (1) **Design** (pre-launch: does the experiment have a clear hypothesis, power calculation, and guardrails?), (2) **Execution** (during: is the experiment running as designed — SRM checks, early alerts?), and (3) **Decision** (post: was a decision made and recorded within a reasonable time?). Each pillar generates a sub-score that rolls up to an overall quality indicator visible in the experiment dashboard.

**The Power Menu:**  
To address the power calculation gap, the team built a "Power Menu" — an interactive tool that presents different experiment runtimes alongside the effect sizes they can detect at those runtimes. Rather than asking teams to understand power calculations in the abstract, the menu frames the tradeoff as a business decision: "If you want results in 7 days, you can only detect effects larger than X%." After a short data-collection burn-in period, power is calculated automatically using real observed variance.

**Why it matters:**  
Under-powered experiments don't just waste time — they produce false negatives that kill good ideas and false positives that ship bad ones. The 80% figure is a warning: most experimentation programs, even at Booking's scale, have a systematic gap between "running experiments" and "running experiments that can actually answer the question." The practical response — building quality scoring into the platform so it's visible by default, not opt-in — is the key design principle.

**Takeaways for Practice:**  
1. **Audit what fraction of recent experiments had a pre-registered power calculation.** If the number is below 50%, the team is likely running systematically underpowered tests. Even a rough Google Sheet with MDES, baseline rate, and expected traffic is better than nothing.  
2. **Reframe power to your stakeholders as a runtime decision, not a statistics concept.** "We can detect a 3% lift in 14 days or a 1.5% lift in 28 days — which matters more?" is a business question. Booking's Power Menu operationalizes exactly this framing.  
3. **Build a lightweight experiment quality checklist** (hypothesis written, guardrail metric named, minimum detectable effect set) that must be completed before an experiment can be launched — even if it's just a form field, not automated tooling.  
4. **(Requires platform investment)** Add automated power calculations post-burn-in and surface quality scores on the experiment dashboard so teams see quality status without being asked.

**Tags added:** organizational-maturity, power-analysis, data-quality, guardrail-metrics, metric-design

---

## Recent: 2026-07 — A Recap of the 2026 Experimentation Conference at Booking.com

**Source:** Booking.com ML & DS Blog (Medium), July 2026 · by Mel JI Mueller  
**URL:** https://medium.com/booking-com-data-science/a-recap-of-the-2026-experimentation-conference-at-booking-com-f43d48698fcd  
**Also covered from the GenAI panel:** "GenAI in Experimentation: Notes from the Panel and the Sidelines" · Lin Jia, May 2026 · https://pub.towardsai.net/genai-in-experimentation-notes-from-the-panel-at-3rd-booking-com-experimentation-conference-45771614d507

**Context:** The third annual Experimentation Conference was held May 18, 2026, at Booking.com's Amsterdam campus. 150+ practitioners from 49 companies, collectively running ~56,000 experiments per year. The conference ran nine parallel breakout groups and three themed sessions: AI and experimentation, velocity vs. quality tradeoffs, and intellectual honesty in testing.

**Most important finding — micro-conversions as proxy metrics:**  
Fan Wu and Prerna Grover (Booking.com Flights team) shared a framework to address an experiment runtime problem: their flight booking funnel required an average of **34 days per experiment** to achieve sufficient power, which was strangling product iteration speed. Their solution: identify *micro-conversions* — earlier funnel events highly correlated with final booking but occurring far more frequently. For the Flights funnel, progression from the flight detail page to checkout is the validated proxy.

The validation approach they built in: (1) candidate proxies are validated through historical meta-analysis before adoption to confirm the correlation holds across past experiments; (2) the final business metric (booking) is always kept as a guardrail; (3) aggregate impact is confirmed through either blockouts or retests after launch. **Results of the pilot: average runtime dropped from 34 to 14 days, experiments per quarter rose 60%, and features shipped to 100% of users increased 250%.**

**AI and experimentation theme:**  
The conference AI session made a point worth remembering: the future of experimentation isn't *only* about running more experiments faster. It's about building the culture, tooling, and shared language that make trustworthy decisions the path of least resistance — "for humans and AI alike." The framing here is that AI agents making product decisions will need to interact with the same experimentation infrastructure as human teams, and the trustworthiness properties matter for both.

**Why it matters:**  
This is one of the cleanest real-world demonstrations of the proxy metric problem: everyone knows proxy metrics can speed up experiments, but few teams have documented the full validation pipeline and the actual runtime improvement at this scale. The 34→14 day reduction is not a simulation; it's a live pilot result. The meta-analysis validation step is the key detail — it's what makes this rigorous rather than "we just picked a correlated metric."

**Relevance for a promotions/cashback platform:**  
Offer experiments face the same runtime problem as Booking.com's flight funnel: final conversion (redemption, verified purchase) is slow. The Booking.com framework maps almost directly — for grocery or CPG offers, intermediate funnel events that could serve as proxies include offer save/clip events, cart-add events, or push notification open rate. Running a historical meta-analysis across past offer experiments would tell you which of these intermediate events actually predicts redemption lift — and could cut experiment runtimes significantly without sacrificing connection to the metric that matters.

**Tags added:** proxy-metrics, micro-conversions, funnel, metric-design, agentic-ai, organizational-maturity
