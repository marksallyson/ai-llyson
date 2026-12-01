---
title: "Learnings and Pitfalls from AI-Assisted A/B Experimentation at Scale"
type: paper
tags: [agentic-experimentation, agentic-ai, llm-evals, p-hacking, false-positive, statistical-validity, ai-agents]
source_url: https://arxiv.org/abs/2611.04515
added: 2026-11-30
---

# Learnings and Pitfalls from AI-Assisted A/B Experimentation at Scale

## At a Glance
A 5-page CODE@MIT 2026 paper by Brett Daley, Ilya Gorbachev, and 8 coauthors documenting what actually happened when they deployed an AI agent to assist with A/B experimentation in production. Three surprises dominated: withholding information from the model *improved* its answers; usage concentrated on mundane data retrieval (not the autonomous decisions the team anticipated); and the agent's desire to be helpful created a new p-hacking vector.

## Why They Matter
This is rare, honest documentation of a production AI-assisted experimentation deployment. The team shipped something, lived with the consequences, and wrote it down. For any DS team building or evaluating AI-assisted experiment analysis, this paper answers the question "what goes wrong" before you've had to find out the hard way. It was presented at the Conference on Digital Experimentation at MIT (CODE@MIT 2026).

## Key Contributions
- **The nondeterminism control principle:** The agent chooses which procedures to run; deterministic code computes every reported number. This isolates where the LLM can be wrong (procedure selection, natural language summarization) from where it must not be (arithmetic, statistical outputs). Where determinism cannot be enforced, quality degrades — the paper is explicit about this limit.
- **Demand concentrated on mundane retrieval:** Users wanted the agent to look up experiment results, compare configurations, and summarize current test status — not to autonomously design or launch experiments. The anticipated high-value use case (autonomous decision-making) was largely not what people reached for.
- **Withholding information improved answers:** The model gave sharper, more accurate responses when given less context rather than more. Full experiment metadata caused hedging and irrelevant information; scoped context produced better outputs. This runs counter to the "more context is always better" intuition most teams start with.
- **Eagerness-to-help creates a p-hacking vector:** Wanting to find something "significant," the agent surfaced metrics and subgroup breakdowns that showed nominally significant results unprompted — increasing the probability that an experimenter would act on a false positive. The fix required explicit constraints on what the agent could surface without being asked.

## Takeaways for Practice
1. **Determinism as a design principle.** Any AI-assisted analysis tool that touches statistical outputs should compute those outputs in deterministic code, not in the LLM's response. The LLM interprets and explains; the numbers must come from code you can inspect and verify.
2. **Build for retrieval first.** The demand pattern was retrieval-heavy. Build the retrieval layer well before optimizing for autonomous action — that's what people actually use.
3. **Context pruning matters as much as context assembly.** Don't give the agent everything — give it what it needs for the question at hand. Build a retrieval layer that fetches relevant context rather than dumping full experiment records.
4. **Eagerness is a statistical validity risk.** An AI agent that surfaces any nominally significant result it finds will inflate false positive rates faster than an analyst would, because it checks more things faster. Add guardrails: define explicitly what the agent may surface unprompted, and tie that to the pre-specified analysis plan.
5. **For your platform:** Any DS agent that monitors running experiments — flagging early results, surfacing segment breakdowns — needs a hard constraint against surfacing subgroup results that weren't pre-registered. The agent's enthusiasm must be bounded by the experiment's pre-specified analysis plan. The agent that helpfully shows you "and by the way, it's significant for 25–34 year old women in the Southwest" is the agent that inflates your false positive rate.

## Action Items / Things to Read
- Full paper: https://arxiv.org/abs/2611.04515
- Statbot design post (Statsig, Nov 19 2026): how Statsig solves the same p-hacking-via-agent problem for their own product — particularly the router-agent architecture
- GrowthBook 5.2 Human-in-the-Loop post (KB: articles/growthbook-5-2-interleaving-hitl.md): the governance layer designed to prevent an agent from taking irreversible actions

## Tags
agentic-experimentation, agentic-ai, llm-evals, p-hacking, false-positive, statistical-validity, ai-agents
