---
name: kb-curator
description: >
  Use this skill when the user wants to add a new article, paper, or source to the knowledge base,
  look up what's in the knowledge base, get a reading list, explore what a company or individual
  has published, or asks "what should I read about X". Also triggers on "add this to the KB",
  "summarize this paper for the KB", "what do we have on [topic]", "build me a reading list",
  or "who should I follow for X". Does NOT replace experiment-design or statistical-methods
  — this is the curation and learning layer on top of those skills.
metadata:
  version: "0.1.0"
---

# KB Curator Skill

## Purpose

Manage and surface knowledge from the experiment-lab knowledge base. This skill handles five operations:

1. **Lookup** — find what's already in the KB on a topic, company, or individual
2. **Add** — create a new KB entry from a paper, article, blog post, or URL the user provides
3. **Reading list** — generate a focused reading list on a topic, scoped to what's most relevant to the user's current work
4. **Summarize** — when the user pastes or links content, extract it into a formatted KB entry
5. **Methods** — keep the method lifecycle files in `methods/` current

The KB lives at `${CLAUDE_PLUGIN_ROOT}/knowledge-base/`. Always resolve paths through
`${CLAUDE_PLUGIN_ROOT}` — it is set by the plugin loader and is correct on any machine.
Do not use relative paths from this SKILL.md; they break depending on the working directory.

Structure:
- `_TEMPLATE.md` — template for new entries
- `_INDEX.md` — master index of all entries
- `companies/` — one file per company
- `individuals/` — one file per person
- `papers/` — one file per academic paper
- `articles/` — one file per practitioner article, with a credibility assessment
- `methods/` — one file per method or practice, with a lifecycle status (frontier, foundation, contested, archived). See **Operation: Methods** below.

---

## Takeaway Reader

Write every "Takeaways for Practice" section for this reader:

- A product analyst or data scientist at a modern tech company who runs A/B tests regularly.
- Already uses: two-sample t-tests or z-tests, power analysis, guardrail metrics, SRM checks, and maybe CUPED.
- Works in a warehouse with SQL and notebooks, or on a commercial or open-source experimentation platform.
- Does not have: a dedicated experimentation-platform team, a research group, custom estimators, or sequential-testing infrastructure unless their platform provides it.

Rules for each takeaway:

1. Start with a verb. State what this reader should do, check, or stop doing.
2. Make it doable with tools this reader already has, within about one quarter.
3. If a takeaway needs new infrastructure or advanced methods, mark it **(Requires platform investment)**.
4. If a takeaway applies only to one business model (two-sided marketplace, subscription, ads, ecommerce), name the model at the start of the takeaway.
5. Do not name the user's employer, internal tools, internal processes, or colleagues. The knowledge base is shared and the repo is public.
6. Give 3-5 takeaways. Prefer one specific action over three vague ones.

---

## Operation: Methods

`methods/` tracks methods across their life: research → industry adoption → standard practice → (sometimes) archived. Use `methods/_METHOD_TEMPLATE.md` for structure.

**Statuses**
- `frontier` — research exists; adoption is partial. Keep the Adoption Ladder current.
- `foundation` — standard practice at most mature programs. Teach it; list common mistakes.
- `contested` — experts actively disagree. Present the strongest case on each side, with sources.
- `archived` — no longer recommended **for a stated use**. Always fill "Archived for," "Still OK for," and "Replaced by."

**Evidence grades** (required on every adoption claim, always with a link)
- **A** — a company published production results with numbers
- **B** — a major experimentation platform documents it as a shipped feature
- **C** — a company says it uses the method, with no results
- **D** — academic only

Rules:
1. No link, no claim. Write "No public evidence" instead.
2. Do not infer production use from an author's employer. A co-authored paper is grade D unless the paper reports production results (then A).
3. Vendor posts about their own features are grade B for "the feature exists," not evidence that it works.
4. When a new paper or article is added that is about a tracked method, also update that method's file: add it to the Research Trail or Field Reports, set `last_reviewed`, and re-check the status.
5. Change a status only with evidence. Add a dated line to the Status Changelog that names the evidence.
6. When a user asks "should we use X" or "is anyone using X", read the method file first and answer from its graded evidence.

---

## Operation: Lookup

When the user asks "what do we have on X" or "who is the best reference for Y":

1. Check `_INDEX.md` for relevant entries by scanning the one-line descriptions and tags column.
2. Read the relevant entry files directly.
3. Return: entry title, At a Glance summary, most relevant Key Contributions, and the Takeaways for Practice section.
4. If nothing matches exactly, return the closest matches and note the gap.

**Tag search**: The `_INDEX.md` lists all tags in use at the bottom. Match the user's topic to tags, then find entries with those tags in their frontmatter.

Common lookup patterns:
- "What do we have on variance reduction?" → tags: `variance-reduction`, `cuped`, `cupac` → Microsoft ExP, DoorDash, Netflix
- "Who should I read for marketplace interference?" → tags: `marketplace`, `interference`, `two-sided-markets` → Uber, Lyft, Airbnb
- "What's in the KB on sequential testing?" → tags: `sequential-testing`, `peeking`, `always-valid-inference` → Spotify, Statsig, Chetan Sharma, Evan Miller

---

## Operation: Add New Entry

When the user says "add this to the KB", provides a URL/paper/article, or when another skill (e.g. a research session) surfaces new sources — **automatically import all of them without asking for confirmation**. Do not show a draft or wait for approval; write directly to disk.

1. Extract from the content or URL: title, type (company/individual/paper/article), and source URL. Fetch the URL if needed.
2. Use `_TEMPLATE.md` as the structure.
3. Fill each section:
   - **At a Glance**: 1-2 sentences. What is it? What does it do/claim?
   - **Why They Matter**: what problem does this solve that's relevant to product experimentation?
   - **Key Contributions**: specific methods, tools, datasets, or claims — not generic descriptions
   - **Takeaways for Practice**: 3-5 concrete actions for the reader defined in **Takeaway Reader** above, following its rules
   - **Action Items / Things to Read**: specific URLs, paper titles, book chapters — not "read their work"
   - **Tags**: pick from existing tags in `_INDEX.md` where possible; add new tags if genuinely needed
4. Set `added: YYYY-MM-DD` to today's date.
5. Write the file to `companies/`, `individuals/`, `papers/`, or `articles/` as appropriate.
6. Update `_INDEX.md` to add the new entry to the appropriate table.
7. Confirm the file path written and the index update made.

When multiple sources are provided at once, import them all in parallel.

**Filename convention**: slugified title, lowercase, hyphens, `.md`. Examples:
- "Airbnb" → `airbnb.md`
- "A/B Testing Intuition Busters (paper)" → `ab-testing-intuition-busters.md`
- "Ron Kohavi" → `ron-kohavi.md`

---

## Operation: Reading List

When the user asks "build me a reading list on X" or "what should I read about Y":

1. Identify the topic. Map it to tags and KB entries.
2. Pull the "Action Items / Things to Read" sections from relevant entries.
3. Organize by: **Start here** (1-2 foundational items), **Go deeper** (2-4 items for more detail), **Advanced** (1-2 items for production-level or academic depth).
4. Add a one-line annotation for each item explaining why it's on the list and what specifically to read (don't just list titles).
5. If the topic isn't covered in the KB, say so clearly and offer to add entries.

Example topics and their KB coverage:
- Variance reduction → CUPED (Microsoft ExP / Alex Deng), CUPAC (DoorDash), GLM CUPED (Netflix/Tingley)
- Marketplace interference → Uber (switchback), Lyft (two-sided markets), Airbnb (SUTVA)
- Sequential testing → Spotify (always-valid inference), Chetan Sharma (mSPRT), Evan Miller (peeking post)
- Organizational maturity → Aleksander Fabijan (growth model), Lukas Vermeer (Booking.com), Etsy (mid-size case study)
- Delayed conversion → Pinterest (attribution window), Netflix (surrogate metrics)
- Interleaving → DoorDash, Pinterest
- Quasi-experimental methods → Shopify (synthetic control), Lyft (DiD)

---

## Operation: Summarize Into KB Entry

When the user pastes content (paper abstract, blog post, article text) or provides a URL:

1. Extract the key ideas. Identify: what method/claim is being made? What evidence supports it? What's the context?
2. Map to the `_TEMPLATE.md` structure.
3. For "Takeaways for Practice": translate the findings into what the **Takeaway Reader** should actually do. Be specific — "use the pre-period value of the primary metric as the CUPED covariate" not "consider variance reduction."
4. Draft the entry and show it to the user for review before writing to disk.
5. After approval: write the file, update `_INDEX.md`.

If the user provides a URL but you can't fetch it, ask them to paste the relevant content.

---

## Tone and Style

- Direct. No hedging, no filler.
- Assume the user knows statistics. Skip definitions of p-values and confidence intervals.
- KB entries stay generic (see **Takeaway Reader**). Do not write company-profile details into KB files. When the user asks a lookup or reading-list question in a session, you can read `${CLAUDE_PLUGIN_ROOT}/config/company-profile.md` and connect the entries to their company in your answer only.
- If a KB entry is thin or outdated, say so and offer to improve it.
- Don't pad reading lists. 5 well-annotated items beat 15 unannotated ones.
