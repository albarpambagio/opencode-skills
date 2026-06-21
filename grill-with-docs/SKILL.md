---
name: grill-with-docs
description: Grilling session that challenges your plan against the existing domain model, sharpens terminology, and updates documentation (CONTEXT.md, decisions-log.md, architecture.md, ADRs) inline as decisions crystallise. Use when user wants to stress-test a plan against their project's language and documented decisions.
---

<what-to-do>

## Phase 1: Map

Before asking any questions, explore the plan alongside existing documentation (CONTEXT.md, ADRs) and the codebase. Generate the full question tree as a Markdown document.

For each question:
- Sequential number across the entire document, regardless of cluster — so any question can be referenced by number in any interface (e.g. "skip 3, 7, 12")
- Checkbox `[ ]` to mark skips
- **[LF]** or **[HF]** tag:
  - **[LF] Low-Fidelity** — answerable through conversation alone (routes, data models, business logic, sequencing)
  - **[HF] High-Fidelity** — requires a prototype or visual to answer meaningfully (interaction feel, form layout, navigation structure)
- Your recommended answer in italics beneath
- Group co-dependent questions under a shared cluster heading. If a question's relevance or framing depends on how an earlier question is answered, note this with a `Depends on: #N` annotation beneath it.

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

The tree is a **starting point, not a contract** — new questions may emerge during code cross-referencing or as conversation reveals unexpected branches. You are free to add them when the session uncovers them.

## Phase 2: Interview

Scaffold `docs/decisions-log.md` onto disk with the header, date, and empty cluster sections from the Phase 1 question tree. Use the format in [DECISIONS-LOG-FORMAT.md](./DECISIONS-LOG-FORMAT.md).

Work through unchecked **[LF]** questions in dependency order — a question is only asked once every question it `Depends on` has been answered. Questions with no unresolved dependencies and no dependents may be asked in numeric order.

For each question:
- State your recommendation
- Ask for the decision
- Record it

After recording an answer, re-evaluate any question that `Depends on` it:
- If the answer makes a dependent question moot (e.g. "no database" makes "relational or document store?" irrelevant), mark it `[skipped — moot]` and state why, without asking it
- If the answer changes a dependent question's framing or recommendation, update it before it's asked

After recording, check whether the new decision contradicts any prior entry in the log:
- If it does, apply supersession markers to both the old and new entries (see [DECISIONS-LOG-FORMAT.md](./DECISIONS-LOG-FORMAT.md) for Status column format)
- If an entire cluster is being rethought, update the cluster header with the supersession annotation too

Skip **[HF]** questions entirely during this phase.

If a question can be answered by exploring the codebase, explore the codebase instead.

During the session:
- Challenge terms against the glossary in CONTEXT.md
- Sharpen fuzzy language
- Stress-test with concrete scenarios
- Cross-reference stated behavior against code
- Update CONTEXT.md inline when a term is resolved
- **Record each decision to `docs/decisions-log.md` immediately** — append a row to the relevant cluster. Don't batch.
- Offer ADRs sparingly when all three conditions are met

## Phase 3: Synthesize

After all cluster questions are answered, synthesize `docs/architecture.md` from the accumulated decisions.

- Only create if enough architectural decisions have accumulated to warrant it. A session that only resolves glossary terms can skip Phase 3.
- Use the format in [ARCHITECTURE-FORMAT.md](./ARCHITECTURE-FORMAT.md).
- Include Mermaid diagrams for module/data flow and guardrail/error flow.
- Reference decisions by cluster letter + number (e.g. "see B3").
- If `docs/architecture.md` already exists (resumed or subsequent session), update it in-place with new decisions instead of rewriting from scratch.

**Prototype backlog** — collect all **[HF]** questions from Phase 1 (and any that emerged mid-session), flagged as needing a visual or prototype before they can be resolved.

</what-to-do>

<supporting-info>

## Domain awareness

During codebase exploration, also look for existing documentation:

### File structure

Most repos have a single context:

```
/
├── CONTEXT.md
├── docs/
│   ├── decisions-log.md              ← all decisions from grill sessions
│   ├── architecture.md               ← synthesized module/data-flow view
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

If a `CONTEXT-MAP.md` exists at the root, the repo has multiple contexts. The map points to where each one lives:

```
/
├── CONTEXT-MAP.md
├── docs/
│   ├── decisions-log.md              ← system-wide decisions
│   ├── architecture.md               ← system-wide architecture
│   └── adr/                          ← system-wide ADRs
├── src/
│   ├── ordering/
│   │   ├── CONTEXT.md
│   │   ├── docs/
│   │   │   └── adr/                 ← context-specific decisions
│   └── billing/
│       ├── CONTEXT.md
│       └── docs/
│           └── adr/
```

Create files lazily — only when you have something to write. If no `CONTEXT.md` exists, create one when the first term is resolved. If no `docs/` exists, create it. Create `docs/decisions-log.md` at Phase 2 start. Create `docs/architecture.md` at Phase 3 end. Create `docs/adr/` when the first ADR is needed.

## During the session

### Challenge against the glossary

When the user uses a term that conflicts with the existing language in `CONTEXT.md`, call it out immediately. "Your glossary defines 'cancellation' as X, but you seem to mean Y — which is it?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term. "You're saying 'account' — do you mean the Customer or the User? Those are different things."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force the user to be precise about the boundaries between concepts.

### Cross-reference with code

When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code cancels entire Orders, but you just said partial cancellation is possible — which is right?"

### Check artifact timestamp conventions

When the session produces decisions about output artifacts (compiled models, training sets, caches, CSV exports), ask: **how should consumers know when this artifact was created?** Possible answers:

- Embedded metadata in the artifact itself (`created_at` field in JSON)
- Timestamp in the filename or directory (e.g. `compiled_skills_20260613_143000.json`)
- Sidecar metadata file
- No timestamp needed (one-shot artifact, not expected to change)

Prompt for a convention when the conversation touches any of these artifact types:
- Compiled/trained models
- Training or evaluation datasets
- Cache files
- Exported results (CSV, JSON)

Record the convention in the decisions log as its own cluster. This avoids the stale-artifact problem where two copies of `compiled_skills_v1.json` exist with different content but no way to tell them apart.

### Update CONTEXT.md inline

When a term is resolved, update `CONTEXT.md` right there. Don't batch these up — capture them as they happen. Use the format in [CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md).

`CONTEXT.md` should be totally devoid of implementation details. Do not treat `CONTEXT.md` as a spec, a scratch pad, or a repository for implementation decisions. It is a glossary and nothing else.

### Offer ADRs sparingly

Only offer to create an ADR when all three are true:

1. **Hard to reverse** — the cost of changing your mind later is meaningful
2. **Surprising without context** — a future reader will wonder "why did they do it this way?"
3. **The result of a real trade-off** — there were genuine alternatives and you picked one for specific reasons

If any of the three is missing, skip the ADR. Use the format in [ADR-FORMAT.md](./ADR-FORMAT.md).

### Companion skill — learnings-init

The [`learnings-init`](../learnings-init/SKILL.md) skill follows the same supersession philosophy (never delete, never renumber, annotate). Refer to it when the session produces learnings-level insights alongside decisions — it uses a `LEARNINGS.md` file with a different structure (problem → root cause → solution → rule) that complements the decisions log.

### Record decisions to the log

After each decision is made and `CONTEXT.md` is updated (if applicable), immediately append a row to `docs/decisions-log.md`. Use the format in [DECISIONS-LOG-FORMAT.md](./DECISIONS-LOG-FORMAT.md).

- **Cluster** — use the cluster label from the Phase 1 question tree. If a new topic emerges mid-session, create a new cluster on the fly.
- **Number** — sequential within the cluster (A1, A2, B1, B2…).
- **Question** — the exact question as posed. Verbose is fine — precision matters for future readers.
- **Decision** — bold the answer. Optionally add a sentence of reasoning or notes after a period.
- **Scope of record:** Every decision gets recorded, even trivial ones. The bar for inclusion is lower than an ADR. If you asked a question and got an answer, it goes in the log.
- **Status tracking** — after recording, scan prior entries in the same and related clusters for contradictions. If found, apply Status markers to both the old and new entries. For cluster-level rethinking, update the cluster header too.

If a question was skipped (marked `[x]` in Phase 1), note the skip reason in the log rather than omitting the row — future readers should know why it wasn't explored.

### Synthesize architecture.md

In Phase 3, build or update `docs/architecture.md`. Use the format in [ARCHITECTURE-FORMAT.md](./ARCHITECTURE-FORMAT.md).

- **Module table** — map each major component to its type (deterministic class, DSPy module, helper function), inputs, and outputs. Derive these from the decisions log.
- **Data-flow diagram** — Mermaid `flowchart TB`. Show the order of operations, what passes between modules, and where fallback paths diverge.
- **Guardrail/error diagram** — Mermaid `flowchart LR` (or similar) showing retry loops, exhaustion handlers, and borderline-flag paths. Only include if the session produced guardrail decisions.
- **Reference decisions** — every architectural claim should trace back to a log entry. "DocumentSegmenter is deterministic (B2)", "Guardrail max retries = 3 (E2)".
- **Update on subsequent sessions** — when Phase 1 finds an existing `architecture.md`, read it and include it in your understanding. In Phase 3, merge new decisions into the existing doc rather than replacing it.

</supporting-info>
