---
name: jtbd-backlog
description: Organize a feature/enhancement backlog by Jobs to Be Done (JTBD) — restructuring ideas around user progress rather than implementation domain. Use when the user mentions backlog, enhancement ideas, feature ideas, roadmap, or asks to organise a product idea list by user needs.
---

## Method

### 1. Harvest the raw ideas

Collect all existing ideas from the current backlog. Note any existing organisation scheme (by feature area, by implementation layer, by priority). This is your starting material.

### 2. Identify the jobs

For each idea, ask: "What progress is the user trying to make?" Cluster ideas that serve the same underlying job. Aim for 3–5 distinct jobs. A good cluster shares a common "When… I want to… so I can…" statement.

If clustering produces more than 5 jobs, check whether some are sub-cases of a broader statement — e.g. "find my first career" and "find my next promotion" might both be "find my next career move." If it produces 1 or 2, the statements may be too broad — look for meaningful distinctions that were collapsed (e.g. individual career exploration vs. manager workforce planning are different jobs). The range is a guideline, not a constraint; forcing artificial splits or merges to hit it produces a worse document.

### 3. Write job statements

For each job cluster, write:
- **Job statement** in the format: *When [circumstance], I want to [progress], so I can [outcome].*
- **Functional** dimension: What does the user need to accomplish?
- **Emotional** dimension: How do they want to feel?
- **Social** dimension: How do they want to be perceived?

### 4. Map ideas to sections

Place each idea under its primary job. Use the following decision tree for tricky cases:

- **Serves multiple jobs but has one clear primary home** → place there. Cross-cutting is not for ideas that merely *help* other sections.
- **Serves multiple jobs with no clear primary owner** → place in **Cross-cutting infrastructure** with a Serves column listing all jobs it serves.
- **Fits none of the identified jobs and isn't foundational infrastructure** → place in the **Candidate Pipeline** table at the end. This signals the idea may be premature or point to an unrecognised job. When reviewing candidates, ask: "Would adding a new job section clarify the document, or does this idea lack a clear user need?"

### 5. Tag each idea with a JTBD force

| Force | Definition | Example |
|-------|-----------|---------|
| **Pull** | Attraction of a better solution | New endpoint, richer data, better matching |
| **Push** | Surfaces frustration with current state | Pain-point diagnostics, "signs you've outgrown" |
| **Anxiety** | Reduces fear of trying something new | Confidence intervals, guarantees, peer stories |
| **Habit** | Lowers friction to re-engage | Saved state, alerts, one-click repeat queries |

### 6. Add Pull vs Push explanation (if the backlog uses both)

| | Push | Pull |
|---|---|---|
| **Direction** | Away from a negative present | Toward a better future |
| **Dynamics** | "This is broken / frustrating" | "I want that outcome" |
| **Common mistake** | Ignoring Push — only adding capability, never naming why current way hurts | Ignoring Pull — solving pain without offering a compelling alternative |

Most backlogs over-index on Pull. A balanced roadmap addresses both.

### 7. Run the gap analysis

For each of the four forces, count how many ideas address it. Identify underrepresented forces and draft opportunity descriptions for each. Place these in a **Gaps & opportunities** section — they function as a prompt for future ideas, not specs.

### 8. Create the document

The template duplicates the force table and Pull vs Push reference from Steps 5–6. This is intentional: the backlog document is self-contained so future contributors can add or revise ideas without re-reading this skill. The same content serves two audiences — the skill for the organiser, the template for everyone who maintains the backlog.

Use the template below.

---

## Document template

```markdown
# Enhancement Ideas

Ideas for extending [PROJECT NAME] beyond current scope. Once an idea matures into a concrete spec, it should graduate to its own PRD.

Lifecycle: **Backlog** → **In design** → **PRD ready** → **Deferred**

## How to read this — Jobs to Be Done (JTBD) structure

This document is organised by **user job** — the progress someone wants to make in specific circumstances — not by implementation domain. This prevents a feature-factory mindset and keeps the focus on what the user accomplishes.

### Adding a new idea

Before adding, answer these two questions:

1. **Which job does it serve?** Read the job statements below. If none fit, a new job may have emerged — add a new section with its own statement.
2. **Which JTBD force does it primarily address?** Mark it in the Force column (see force table below).

Ideas with no clear primary owner — serving multiple jobs equally — go in **Cross-cutting infrastructure** with a Serves column noting all jobs served.

### Force reference

| Force | Definition | Example |
|-------|-----------|---------|
| **Pull** | Attraction of a better solution | New endpoint, richer data, better matching |
| **Push** | Surfaces frustration with current state | Pain-point diagnostics, "signs you've outgrown" |
| **Anxiety** | Reduces fear of trying something new | Confidence intervals, guarantees, peer stories |
| **Habit** | Lowers friction to re-engage | Saved state, alerts, one-click repeat queries |

---

## [J1 label] — "[job statement]"

*When [circumstance], I want to [progress], so I can [outcome].*

- **Functional:** …
- **Emotional:** …
- **Social:** …

| # | Idea | Explanation | What it adds | Force | Effort | Dependencies |
|---|------|-------------|-------------|-------|--------|-------------|
| 1 | **Idea name** | … | … | Pull | Low | … |

…

## Cross-cutting infrastructure

| # | Idea | Explanation | What it adds | Force | Serves | Effort | Dependencies |
|---|------|-------------|-------------|-------|--------|--------|-------------|
| … | … | … | … | Pull | J1, J2 | Low | … |

## Gaps & opportunities

| Force | Gap | Opportunity | Relevant job |
|-------|-----|-------------|-------------|
| … | … | … | … |

## Candidate Pipeline

| # | Idea | Explanation | What it adds | Effort | Dependencies |
|---|------|-------------|-------------|--------|-------------|
| | *(space for future ideas)* | | | | |

† *Optional footnote for external-data risk or other cross-cutting notes.*
```

---

## Common pitfalls

- **Tagging Anxiety when it's really Pull.** A feature that adds capability (new endpoint, richer data) is Pull. Anxiety features explicitly reduce fear of adoption — confidence intervals, guarantees, peer proof. If the spec doesn't mention reassurance, tag Pull.
- **Tagging Habit when it's really Pull.** Performance improvements (caching, faster queries) are Pull — they make the product more attractive. Habit features explicitly reduce re-engagement friction: saved state, alerts, one-click repeat queries.
- **Organising by feature area instead of job.** If you catch yourself writing "API" or "UI" as a section header, you're back to implementation domain. Re-read the job statement and verify it describes a user circumstance, not a product component.
- **Overlapping job statements.** If most ideas fit in multiple sections, your job statements are too broad. Narrow each statement until assignment is unambiguous. Use the Serves column only in cross-cutting for ideas that genuinely serve 3+ jobs.
- **Empty gap sections.** If no force is underrepresented, you haven't thought hard enough about what's missing. Non-consumption (doing nothing) is almost always an underserved competitor.
- **Job statements that are features in disguise.** A statement like "When I need to search, I want to search better" uses JTBD grammar but describes a feature (search), not a user circumstance — it's circular. The test: can you state the job without mentioning your product's features? A real job would be "When evaluating my career options, I want to compare roles, so I can decide with confidence" — no product features mentioned.
