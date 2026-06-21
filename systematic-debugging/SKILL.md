---
name: systematic-debugging
description: Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes
---

# Systematic Debugging

## Overview

Random fixes waste time and create new bugs. Quick patches mask underlying issues.

**Core principle:** ALWAYS find root cause before attempting fixes. Symptom fixes are failure.

## The Iron Law

NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST

If you have not completed Phase 1, you cannot propose fixes.

## When to Use

Use for ANY technical issue:
- Test failures
- Bugs in production
- Unexpected behavior
- Performance problems
- Build failures
- Integration issues

**Use this ESPECIALLY when:**
- Under time pressure (emergencies make guessing tempting)
- Just one quick fix seems obvious
- You have already tried multiple fixes
- Previous fix did not work
- You do not fully understand the issue

## The Four Phases

You MUST complete each phase before proceeding to the next.

### Phase 1: Root Cause Investigation

BEFORE attempting ANY fix:

1. **Read Error Messages Carefully**
   - Do not skip past errors or warnings
   - They often contain the exact solution
   - Read stack traces completely
   - Note line numbers, file paths, error codes

2. **Reproduce Consistently**
   - Can you trigger it reliably?
   - What are the exact steps?
   - Does it happen every time?
   - If not reproducible, gather more data, do not guess

3. **Check Recent Changes**
   - What changed that could cause this?
   - Git diff, recent commits
   - New dependencies, config changes
   - Environmental differences

4. **Gather Evidence in Multi-Component Systems**

   BEFORE proposing fixes, add diagnostic instrumentation at EACH component boundary:
   - Log what data enters component
   - Log what data exits component
   - Verify environment/config propagation
   - Check state at each layer

   Run once to gather evidence showing WHERE it breaks. THEN analyze evidence to identify failing component. THEN investigate that specific component.

5. **Trace Data Flow**

   Where does bad value originate? What called this with bad value? Keep tracing up until you find the source. Fix at source, not at symptom.

### Phase 2: Pattern Analysis

Find the pattern before fixing:

1. **Find Working Examples** - Locate similar working code in same codebase
2. **Compare Against References** - Read reference implementation COMPLETELY
3. **Identify Differences** - List every difference, however small
4. **Understand Dependencies** - What other components does this need?

### Phase 3: Hypothesis and Testing

1. **Form Single Hypothesis** - State clearly: I think X is the root cause because Y
2. **Test Minimally** - Make the SMALLEST possible change to test hypothesis
3. **Verify Before Continuing** - Did it work? Yes, go to Phase 4. No, form NEW hypothesis
4. **When You Do Not Know** - Say I do not understand X. Ask for help. Research more.

### Phase 4: Implementation

1. **Create Failing Test Case** - Simplest possible reproduction, automated if possible
2. **Implement Single Fix** - Address the root cause identified, ONE change at a time
3. **Verify Fix** - Test passes? No other tests broken? Issue resolved?
4. **If Fix Does Not Work** - STOP. Count fixes tried. If less than 3, return to Phase 1. If 3 or more, question the architecture.

## Red Flags - STOP and Follow Process

If you catch yourself thinking:
- Quick fix for now, investigate later
- Just try changing X and see if it works
- Add multiple changes, run tests
- Skip the test, I will manually verify
- It is probably X, let me fix that
- I do not fully understand but this might work
- Proposing solutions before tracing data flow
- One more fix attempt (when already tried 2 or more)

ALL of these mean: STOP. Return to Phase 1.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| Issue is simple, do not need process | Simple issues have root causes too |
| Emergency, no time for process | Systematic debugging is FASTER |
| Just try this first, then investigate | First fix sets the pattern. Do it right. |
| Multiple fixes at once saves time | Cannot isolate what worked. Causes new bugs. |
| I see the problem, let me fix it | Seeing symptoms does not equal understanding root cause |

## Quick Reference

| Phase | Key Activities | Success Criteria |
|-------|---------------|------------------|
| **1. Root Cause** | Read errors, reproduce, check changes, gather evidence | Understand WHAT and WHY |
| **2. Pattern** | Find working examples, compare | Identify differences |
| **3. Hypothesis** | Form theory, test minimally | Confirmed or new hypothesis |
| **4. Implementation** | Create test, fix, verify | Bug resolved, tests pass |
