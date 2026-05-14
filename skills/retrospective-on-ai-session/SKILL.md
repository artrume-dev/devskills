---
name: retrospective-on-ai-session
description: >
  Reviews what was built in a Claude Code session, flags drift from the original PRD, identifies new tech debt
  introduced, and produces a set of follow-up issues. Use at the END of every AI-assisted development session,
  before opening a PR, or after any significant block of AI-generated code. Trigger on: "session review",
  "what did we just build", "review this session", "am I done", "what's left", "before I open a PR",
  "end of session", "wrap up". This is the human-quality-gate that prevents spaghetti from accumulating
  silently across sessions. Short to run, high return.
---

# Skill: retrospective-on-ai-session

## Purpose
After an AI-assisted coding session, answer four questions before moving on:
1. Did we build what we said we'd build?
2. Is it actually complete?
3. What debt did we introduce?
4. What needs to happen next?

---

## Input Required

Ask the user to provide:
- The original issue or PRD section that was being worked on
- A summary or list of files changed in this session
- Any tests that were written or modified
- Anything that felt "off" during the session

---

## Output Format

### 1. Completion Check

Compare what was built against the original acceptance criteria:

```
## Acceptance Criteria Review

✅ User can submit the login form
✅ Validation error shown for invalid email
⚠️  Rate limiting on login endpoint — SKIPPED (not implemented)
❌ "Remember me" checkbox persists session — NOT DONE
```

Verdict: **Complete** | **Partially complete** | **Incomplete**

---

### 2. Drift Detection

Flag anything that was built but wasn't in scope:

```
## Scope Drift
⚠️  Added a new `UserPreferences` model — not in the original PRD
⚠️  Refactored the entire auth middleware — out of scope for this issue
    Risk: changes behaviour in untested paths
```

---

### 3. Tech Debt Introduced

Flag patterns commonly introduced by AI coding sessions:

```
## New Tech Debt

🔴 `src/auth/login.ts` line 87: Error swallowed silently (empty catch block)
🟠 `src/api/users/route.ts`: No input validation on email field
🟠 `src/lib/token.ts`: Hardcoded expiry of 3600 — should be config
🟡 `src/components/LoginForm.tsx`: Inline styles instead of design system tokens
🟡 Duplicate logic in `login.ts` and `register.ts` — candidate for extraction
```

---

### 4. Follow-Up Issues

Auto-generate issues for anything not complete or needing cleanup:

```
## Follow-Up Issues to Create

[ ] Issue: Implement rate limiting on /api/auth/login
    Priority: High (security)
    Notes: See security-vulnerability skill for implementation guidance

[ ] Issue: Add input validation to POST /api/users
    Priority: High
    Notes: Use Zod schema, map to VALIDATION_FAILED error type

[ ] Issue: Extract shared token logic from login.ts and register.ts
    Priority: Medium (tech debt)
    Notes: Use design-deep-module skill to design the interface first
```

---

### 5. Pre-PR Checklist

```
## Before Opening PR

□ All acceptance criteria met (or exceptions documented)
□ Tests written for new behaviour
□ No TypeScript/lint errors (`tsc --noEmit && eslint .`)
□ Tested manually in browser/client
□ No `.env` changes committed
□ No `console.log` debug statements left in
□ Commit history is clean (small, descriptive commits)
□ PR description written explaining WHAT changed and WHY
```

---

## Instructions

1. Be direct about what's missing. Don't soften incomplete work.
2. The tech debt section should be actionable — specific file + line where possible.
3. Auto-generate follow-up issues in `prd-to-issues` format so they're ready to add to the tracker.
4. If scope drift is significant, recommend reverting the out-of-scope changes to a separate branch.
5. Affirm what went well — good session hygiene should be reinforced.

## Global Usage Note
Stack-agnostic. Works for any language, framework, or project type. The retrospective discipline is universal and especially important in AI-assisted development where large amounts of code are generated quickly.
