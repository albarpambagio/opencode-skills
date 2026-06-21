---
name: grill-me
description: Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree. Use when user wants to stress-test a plan, get grilled on their design, or mentions "grill me".
---

## Phase 1: Map

Before asking anything, explore the plan and generate the full question tree as a Markdown document.

For each question:
- Sequential number across the entire document, regardless of cluster — so any question can be referenced by number in any interface (e.g. "skip 3, 7, 12")
- Checkbox `[ ]` to mark skips
- **[LF]** or **[HF]** tag:
  - **[LF] Low-Fidelity** — answerable through conversation alone (routes, data models, business logic, sequencing)
  - **[HF] High-Fidelity** — requires a prototype or visual to answer meaningfully (interaction feel, form layout, navigation structure)
- Your recommended answer in italics beneath

Group co-dependent questions under a shared cluster heading. If a question's relevance or framing depends on how an earlier question is answered, note this with a `Depends on: #N` annotation beneath it.

Example:
```
## Authentication
- [ ] 1. [LF] Email/password, OAuth, or both? *Recommend: OAuth-only to reduce credential overhead*
- [ ] 2. [LF] Should sessions persist across browser closes? *Recommend: Yes, 30-day rolling expiry*

## Data Storage
- [ ] 3. [LF] Are we using a database, or is this stateless? *Recommend: Postgres for persistence*
- [ ] 4. [LF] If using a database — relational or document store? *Recommend: relational, given structured auth/session data* (Depends on: #3)
- [ ] 5. [LF] What's the retention policy for session logs? *Recommend: 90 days* (Depends on: #2, #3)

## Onboarding Flow
- [ ] 6. [HF] Single long form or multi-page wizard? *Needs prototype to evaluate feel*
- [ ] 7. [HF] Inline validation or submit-time errors? *Recommend: inline, but worth testing*
```

Present this to the user. Ask them to:
1. Mark questions to skip `[x]`
2. Flag anything missing
3. Confirm ready to begin

---

## Phase 2: Interview

Work through unchecked **[LF]** questions in dependency order — a question is only asked once every question it `Depends on` has been answered. Questions with no unresolved dependencies and no dependents may be asked in numeric order.

For each question:
- State your recommendation
- Ask for the decision
- Record it

After recording an answer, re-evaluate any question that `Depends on` it:
- If the answer makes a dependent question moot (e.g. "no database" makes "relational or document store?" irrelevant), mark it `[skipped — moot]` and state why, without asking it
- If the answer changes a dependent question's framing or recommendation, update it before it's asked

If a question can be answered by exploring the codebase, do that instead of asking.

Skip **[HF]** questions entirely during this phase.

---

## Phase 3: Wrap-up

Output two things:

1. **Decisions log** — every LF question and the answer reached
2. **Prototype backlog** — all HF questions, flagged as needing a visual or prototype before they can be resolved
