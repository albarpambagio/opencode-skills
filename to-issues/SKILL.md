---
name: to-issues
description: Break a plan, spec, or PRD into independently-grabbable issues on the project issue tracker using tracer-bullet vertical slices. Use when user wants to convert a plan into issues, create implementation tickets, or break down work into issues.
---

# To Issues

Break a plan into independently-grabbable issues using vertical slices (tracer bullets).

The issue tracker and triage label vocabulary should have been provided to you — run `/setup-matt-pocock-skills` if not.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes an issue reference (issue number, URL, or path) as an argument, fetch it from the issue tracker and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Issue titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

### 3. Draft vertical slices

Break the plan into **tracer bullet** issues. Each issue is a thin vertical slice that cuts through ALL integration layers end-to-end, NOT a horizontal slice of one layer.

Slices may be 'HITL' or 'AFK'. HITL slices require human interaction, such as an architectural decision or a design review. AFK slices can be implemented and merged without human interaction. Prefer AFK over HITL where possible.

<vertical-slice-rules>
- Each slice delivers a narrow but COMPLETE path through every layer (schema, API, UI, tests)
- A completed slice is demoable or verifiable on its own
- Prefer many thin slices over few thick ones
</vertical-slice-rules>

For each slice, identify **parallelization boundaries**: which work items within the slice can be built independently by separate subagents (parallel), and which must be done sequentially (serial). This ensures AFK agents can split work effectively.

For each parallel work item, specify it as a self-contained subagent task: define the inputs it needs, the outputs it must produce, and its acceptance criteria. This ensures the executing AFK agent can dispatch it via `task` subagent without further decomposition.

### Decomposition depth: when to stop

Do NOT decompose a work item into sub-sub-agents if it fits in a single file (component + its test). Each nesting level requires packing design decisions, file paths, and conventions into the prompt — the orchestration overhead exceeds the coding effort for anything under ~60 lines.

Signal that a work item should NOT be further decomposed: its description is a single component or page with no internal sequential dependencies. If the item has sub-tasks that are independently writable (e.g., tabs that depend on a shared shell but are independent of each other), decompose one level — not deeper.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each slice, show:

- **Title**: short descriptive name
- **Type**: HITL / AFK
- **Blocked by**: which other slices (if any) must complete first
- **User stories covered**: which user stories this addresses (if the source material has them)

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the dependency relationships correct?
- Should any slices be merged or split further?
- Are the correct slices marked as HITL and AFK?
- Are the parallelization boundaries correct? (Which items can run as independent subagents?)

Iterate until the user approves the breakdown.

### 5. Publish the issues to the issue tracker

For each approved slice, publish a new issue to the issue tracker. Use the issue body template below. These issues are considered ready for AFK agents, so publish them with the correct triage label unless instructed otherwise.

Publish issues in dependency order (blockers first) so you can reference real issue identifiers in the "Blocked by" field.

<issue-template>
## Parent

A reference to the parent issue on the issue tracker (if the source was an existing issue, otherwise omit this section).

## What to build

A concise description of this vertical slice. Describe the end-to-end behavior, not layer-by-layer implementation.

Avoid specific file paths or code snippets — they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it here and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.

### Parallelization

**Must be serial (sequential):** Work items within this slice that depend on each other and cannot be built concurrently.

**Can run in parallel (subagents):** Each item below is an independent subagent task. The executing AFK agent should dispatch them concurrently via `task` subagents, then integrate results.

| # | Subagent task | Inputs / context | Expected outputs | Acceptance criteria |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Blocked by

- A reference to the blocking ticket (if any)

Or "None - can start immediately" if no blockers.

</issue-template>

Do NOT close or modify any parent issue.

> **Execution note for AFK agents:** When picking up this issue, dispatch each row in the "Can run in parallel" table above as a separate `task` subagent. Wait for all subagents to complete, then integrate their outputs. Items under "Must be serial" must be done in order by the primary agent or handed off sequentially.

### 6. Generate roadmap

After publishing all issues, produce a living roadmap as `docs/<project-context>-roadmap.md` that tracks issue lifecycle from creation through completion.

The roadmap is **not a snapshot** — it includes a `Status` column that gets updated as issues move through the tracker (e.g., via a triage agent or manual edit).

<roadmap-sections>
- **Tag legend** — Define standard lifecycle tags:

  | Tag | Meaning |
  |---|---|
  | `🧪 tdd` | Must follow test-driven development |
  | `⚡ AFK` | Ready for AFK agent |
  | `🔴 HITL` | Needs human decision/interaction |
  | `📦` | Issue created |
  | `✅` | Completed |
  | `🔴 Deferred` | Paused — blocker or dependency not met |
  | `🗑️ Closed` | Closed / superseded |
  | `🔀 Merged` | Scope folded into another issue |

- **Phase tables** — Group issues into phases (e.g., Phase 0 — Foundation, Phase 1 — Core Pipeline). Each phase is a Markdown table:

  ```
  | # | Title | Tags | Blocked by | Status |
  |---|---|---|---|---|
  ```

- **Dependency graph** — ASCII-art flow with phases top-to-bottom and edges for blocked-by relationships.
- **Split recommendations** — Flag any issue where horizontal scope was split into sub-issues (e.g., #23 → #23a, #23b, #23c).
- **Parallelization notes** — Flag issues with internal subagent opportunities (e.g., "Tab 1, Tab 2, Tab 3 can be built as independent subagents").
- **Summary stats** — Counts for open, closed, deferred, merged, and total issues.
</roadmap-sections>

Update the roadmap when issues transition (done → ✅, deferred → 🔴, merged → 🔀, etc.). The roadmap is the single source of truth for project-wide execution status.
