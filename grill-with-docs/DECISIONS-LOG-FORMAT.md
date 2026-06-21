# Decisions Log Format

## Structure

```md
# Decisions Log — {Session/Project Title}

All decisions made during the `grill-with-docs` session on {date}.
References: `CONTEXT.md` (glossary), `docs/adr/` (ADRs), `docs/architecture.md`.

## Cluster {Letter} — {Cluster Name}

| # | Question | Decision | Status |
|---|---|---|---|
| {Letter}{N} | {Question text} | **{Decision}**. {Reasoning and notes} | |
```

## Rules

- **Clusters** are defined in Phase 1 (the question tree). One cluster = one group of co-dependent questions.
- **Numbering:** Sequential letter prefix per cluster — `A1`, `A2`, … `B1`, `B2`, … No gaps.
- **One row per decision.** If a question produces multiple decisions, split into separate rows with distinct numbers.
- **Decision text is bold.** Reasoning (after the period) is plain. E.g. `**Deterministic, not LLM-based**. 3-level fallback chain: exact heading → pattern match → content boundary.`
- **Reasoning is required.** Every decision must include the rationale, not just the answer. If the reasoning seems obvious, state it anyway — future readers won't have the context of this session.
- **Reference the question tree number** when applicable — keeps the log traceable back to the original line of inquiry.
- **Record immediately** after each decision is made, before moving to the next question. Don't batch — details get lost.
- **New clusters can emerge mid-session.** If a decision doesn't fit any existing cluster, create a new one on the fly and note the late addition.
- **Status is implicit** — empty Status = `Active`. Only set Status when a row is superseded or supersedes another.
- **Supersession is bidirectional** — when `B1` supersedes `A2`, `A2` gets `Superseded by B1` and `B1` gets `Supersedes A2`. Both entries stay in place; neither is deleted or renumbered.
- **Cluster-level supersession** — if an entire cluster is rethought, the old cluster header gets `[Superseded by Cluster D]` and each row gets `Superseded by D{N}`. The new cluster header gets `[Supersedes Cluster A]`.
- **Cross-session supersession** — when resuming a session, read existing `decisions-log.md`. New decisions that contradict prior entries follow the same protocol.
- **Never delete or renumber rows** — mirroring the [`learnings-init`](../learnings-init/SKILL.md) approach. Old rows stay visible, marked superseded. The chain of reasoning remains traceable.

## Relationship to other docs

| Document | Role |
|---|---|
| `CONTEXT.md` | Glossary — terms this log references |
| `docs/adr/*.md` | Deep-dive for decisions that are hard to reverse, surprising, or tradeoff-driven |
| `docs/architecture.md` | Synthesized view — what the system looks like given these decisions |
| This log | The raw transcript of every decision made, in order |
