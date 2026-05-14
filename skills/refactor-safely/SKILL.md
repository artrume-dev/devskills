---
name: refactor-safely
description: >
  Produces a step-by-step refactoring plan where every step keeps tests green and the system deployable.
  Use this skill before any refactor, cleanup, or restructure. Trigger on: "refactor this", "clean up this file",
  "restructure this module", "extract this into", "rename this", "I want to simplify this code",
  "migrate from X to Y". Never refactor in one big bang. Each step must be independently committable and
  verifiable. Prevents the most common AI-assisted refactor failure: working code becoming broken code
  with no clear rollback point.
---

# Skill: refactor-safely

## Purpose
Break any refactoring goal into a sequence of small, independently verifiable steps.
Each step: makes ONE change, keeps tests passing, can be committed and deployed standalone.

**The Strangler Fig pattern** — new code grows alongside old code; old code is removed only after new code is proven.

---

## Before Starting: Pre-flight Checks

Before producing the plan, verify:
```
□ Tests exist that cover the code being refactored
  → If not: write tests FIRST (use write-behavioural-tests skill), then refactor
□ The current tests pass (baseline green)
□ The refactoring goal is clear (what does "done" look like?)
□ Scope is bounded (what will NOT change in this refactor?)
```

If tests don't exist, output:
```
⛔ STOP: Refactoring without tests is rewriting, not refactoring.
   Run `write-behavioural-tests` first, get them passing, then return here.
```

---

## Step Template

```
### Step [N]: [Title — imperative verb, specific]
**Type**: Rename | Extract | Move | Delete | Replace | Inline | Introduce abstraction
**Risk**: Low | Medium | High
**Reversible**: Yes | No (flag High risk + No reversible combinations for extra caution)

What to do:
[Precise instruction — file, function, line if known]

Verify by:
[Which tests to run, or what to manually check]

Commit message:
`refactor: [conventional commit message]`

---
```

---

## Common Refactor Patterns

### Rename (lowest risk)
```
Step 1: Add new name as alias (const newName = oldName)
Step 2: Update all call sites to use newName
Step 3: Remove old name
Step 4: Verify tests still pass
```

### Extract Function/Module (low risk)
```
Step 1: Identify the code to extract, write tests for its current behaviour
Step 2: Create new function/file with extracted code (don't delete original yet)
Step 3: Replace original code with a call to new function
Step 4: Verify tests still pass
Step 5: Remove old code
```

### Replace Library/Dependency (medium risk — Strangler Fig)
```
Step 1: Create adapter interface (wraps both old and new library)
Step 2: Implement adapter using OLD library — all tests pass
Step 3: Implement adapter using NEW library
Step 4: Swap adapter implementation — all tests should still pass (they test behaviour, not library)
Step 5: Remove old library
```

### Split God File (medium risk)
```
Step 1: Identify distinct responsibility groups in the file
Step 2: Create new files (empty, just exports) — no logic moved yet
Step 3: Move ONE group to new file, re-export from original file
Step 4: Tests pass (original file still exports everything)
Step 5: Update import sites to use new file path
Step 6: Remove re-export from original
Step 7: Repeat for next group
```

### Database Migration (high risk — always reversible)
```
Step 1: Write and run additive migration (add new column/table, don't remove old)
Step 2: Deploy code that writes to BOTH old and new structure
Step 3: Backfill old data into new structure
Step 4: Deploy code that reads from new structure
Step 5: Monitor for errors (keep old structure for N days)
Step 6: Deploy code that stops writing to old structure
Step 7: Drop old column/table
```

---

## Output Format

```markdown
## Refactoring Plan: [Goal in one sentence]
**Prerequisite**: Tests passing ✅ / ⛔ (see above)
**Estimated steps**: N
**Total effort**: Small | Medium | Large

### Steps

[Step blocks as above]

### Rollback Plan
If any step introduces failures: `git revert HEAD` returns to last green state.
[Any additional rollback notes for high-risk steps]
```

---

## Instructions

1. Never produce a plan where step 1 is "rewrite the file". That's not a plan.
2. Flag any step rated High risk + Not reversible — these need extra review before execution.
3. Each step should take <30 minutes to execute. If a step is larger, break it down further.
4. After the plan, suggest running `retrospective-on-ai-session` after completion to check for new tech debt.

## Global Usage Note
Language and framework agnostic. Works for TypeScript, Python, Go, database migrations, infrastructure changes, and more.
