---
name: learnings-init
description: Initialize or append to a LEARNINGS.md file for capturing engineering post-mortems and hard-won project rules. Use this skill whenever the user wants to set up a learnings log for a new project, add a new learning entry to an existing log, or asks about capturing lessons learned, engineering gotchas, or project rules. Triggers include "init learnings", "add a learning", "log this as a learning", "capture this lesson", or any mention of creating or updating a LEARNINGS.md file.
---

# Learnings Init Skill

Two operations:
1. **INIT** — Generate a fresh `LEARNINGS.md` in a project directory
2. **APPEND** — Add a new numbered entry to an existing `LEARNINGS.md`

Detect which operation is needed from context. If ambiguous, ask.

---

## Operation 1: INIT

### Step 1 — Guard check

Before generating, check whether `LEARNINGS.md` already exists at the target path:

```bash
ls <target_dir>/LEARNINGS.md 2>/dev/null && echo "EXISTS" || echo "NOT_FOUND"
```

- If **NOT_FOUND**: proceed.
- If **EXISTS**: warn the user — "LEARNINGS.md already exists at `<path>`. Overwrite? This will delete all existing entries." — and abort unless they explicitly confirm.

### Step 2 — Resolve target directory

Default: `docs/` subdirectory of the current working directory.
If the user specified a path, use that instead.
Create the directory if it doesn't exist:

```bash
mkdir -p <target_dir>
```

### Step 3 — Capture timestamp

```bash
CREATED_AT=$(date "+%Y-%m-%d %H:%M")
```

Use `{CREATED_AT}` in the template below to insert the current timestamp.

### Step 4 — Generate the file

Write `LEARNINGS.md` to the target path using the template below.
Replace `{PROJECT_NAME}` with the name of the current directory or whatever the user provided.
Replace `{CREATED_AT}` with the captured timestamp.
Do not alter any other placeholder text — leave it for the user to fill in.

---

### LEARNINGS.md Template

````markdown
# {PROJECT_NAME} — Engineering Learnings

**Created:** {CREATED_AT}

A log of hard-won lessons: problems hit, root causes found, solutions applied, and rules distilled.
Add entries as they happen. Never delete entries — use `Superseded by` to mark outdated rules.

---

## How to Add a Learning

1. Copy the entry template below
2. Increment the number (next after the last entry)
3. Fill in all four required sections
4. Add a row to the Table of Contents
5. Add the entry number to the relevant topic(s) in the Quick Reference table

**Entry template:**

```
## N. {Short Title}

**Date:** YYYY-MM-DD
<!-- Superseded by: #N (delete this line if not applicable) -->
<!-- Confidence: High | Medium | Low (delete this line if not applicable) -->

### The Problem

{What went wrong or what was discovered. Be specific — include symptoms and context.}

### Root Cause

{Why it happened. Distinguish between surface cause and underlying cause.}

### Solution

{What was done to fix or prevent it.}

### Rule

{The single actionable rule distilled from this learning. Start with a verb. Example: "Always quote free-text CSV fields explicitly — never rely on implicit formatting rules."}
```

---

## Table of Contents

| # | Title | Date |
|---|-------|------|
| 1 | [Example: Replace This With Your First Real Learning](#1-example-replace-this-with-your-first-real-learning) | YYYY-MM-DD |

---

## Quick Reference by Topic

Add topics relevant to your project. Remove or rename these starter categories.

| Topic | Learnings |
|-------|-----------|
| Data Pipeline | |
| LLM Behavior | |
| Infrastructure | |
| Process & Tooling | |
| Output & Validation | |

---

## 1. Example: Replace This With Your First Real Learning

**Date:** YYYY-MM-DD
<!-- Superseded by: #N -->
<!-- Confidence: High | Medium | Low -->

### The Problem

{Describe the symptom. What broke, failed silently, or produced unexpected output?}

**Root Cause:** {One sentence on why.}

### Solution

{What you changed or added to fix it.}

### Rule

{Actionable rule in one sentence. Start with a verb.}
````

---

### Step 5 — Confirm output

After writing the file, print:

```
✓ Created <full_path>/LEARNINGS.md
  Next: replace entry #1 with your first real learning, and update the Quick Reference topics to match your project domain.
```

---

## Operation 2: APPEND

Use this when the user wants to log a new learning into an existing file.

### Step 1 — Locate the file

Check common locations in order:
1. Path the user specified
2. `docs/LEARNINGS.md`
3. `./LEARNINGS.md`

If not found, offer to run INIT first.

### Step 2 — Determine the next entry number

Read the file and find the highest existing entry number. Next entry = highest + 1.

### Step 3 — Gather entry content

Extract from the user's description (or conversation context):
- **Title** — short, noun-phrase label
- **Date** — today's date (capture with `ENTRY_DATE=$(date +%Y-%m-%d)`)
- **The Problem** — what went wrong
- **Root Cause** — why it happened
- **Solution** — what fixed it
- **Rule** — single actionable rule, starting with a verb

If any section is thin, ask one focused question to fill it before writing.

For the **Rule** section specifically: if the user's description doesn't yield a crisp verb-led rule, propose one and ask for confirmation before writing.

### Step 4 — Write the entry

Append the formatted entry to the end of the file (before the final EOF, after the last `---` divider).

### Step 5 — Update Last Updated header

Read the first few lines of the file. If a `**Last updated:**` line exists, replace it using:

```bash
TIMESTAMP=$(date "+%Y-%m-%d %H:%M")
```

If not, add `**Last updated:** {TIMESTAMP}` on the line after `{PROJECT_NAME} — Engineering Learnings` or after `**Created:**` if present.

### Step 6 — Update the Table of Contents

Add a row to the ToC table:
```
| N | [Title](#anchor) | $ENTRY_DATE |
```

The anchor is the title lowercased, spaces replaced with `-`, punctuation stripped — matching standard Markdown heading anchors.

### Step 7 — Update Quick Reference

Ask the user: "Which topic(s) should this be filed under in the Quick Reference table?" List the current topic rows so they can choose or add a new one.

Update the relevant rows by appending `[#N](#anchor)` to the Learnings cell.

### Step 8 — Confirm

Print:
```
✓ Added learning #N: "{Title}" to <path>
  ToC and Quick Reference updated.
```

---

## Notes

- **Never renumber** existing entries. If an entry is superseded, add `Superseded by: #N` to the old entry and create the new entry at the next number.
- **Model-agnostic**: these instructions contain no references to specific AI models or tools. Keep it that way when extending this skill.
- **Single file always**: do not split into per-entry files regardless of size. Use the Quick Reference table for navigation.
