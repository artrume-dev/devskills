---
name: prd-to-issues
description: >
  Breaks a Product Requirements Document (PRD) into a set of well-scoped, vertical-slice development tasks
  (issues/tickets). Use this skill immediately after write-a-prd, or whenever the user says "break this into tasks",
  "create tickets for", "what should I build first", or "give me a Kanban board for this feature".
  Each output issue is sized for a single Claude Code session and covers one thin end-to-end slice.
  Works for any project type and any issue tracker (GitHub Issues, Linear, Jira, Notion, plain Markdown).
---

# Skill: prd-to-issues

## Purpose
Turn a PRD into an ordered list of implementation tasks where each task is:
- **Vertical** — touches all layers needed (DB → API → UI) for one slice of behaviour
- **Scoped** — completable in a single focused Claude Code session (~1–3 hours of AI work)
- **Verifiable** — has a clear definition of done that maps to a behavioural test

## Output Format

Produce a Markdown list of issues in this structure:

---

```
## Issue [N]: [Title in imperative verb form]

**Type**: Feature | Bug | Chore | Spike
**Priority**: High | Medium | Low
**Layers touched**: DB / API / UI / Auth / Infra (list applicable)
**Depends on**: Issue [N] (if applicable)

### Context
One sentence explaining why this slice exists.

### Acceptance Criteria
- [ ] Criterion 1 (user-observable behaviour)
- [ ] Criterion 2
- [ ] Error/failure case handled

### Definition of Done
- [ ] Behavioural tests written and passing
- [ ] No TypeScript/lint errors
- [ ] Manually verified in browser/client
- [ ] Code reviewed

### Out of Scope for this issue
- List explicitly what is NOT included
```

---

## Decomposition Rules

1. **Never mix infrastructure with feature work** — e.g. "set up database schema" is a separate issue from "user can register".
2. **One user-observable outcome per issue** — if two things can be tested independently, they're two issues.
3. **Spike first** — if any issue has major technical unknowns, create a preceding Spike issue to investigate.
4. **Order by dependency** — sort issues so earlier ones unblock later ones.
5. **Name with ubiquitous language** — use the domain terms from the PRD, not technical jargon.

## Instructions

1. Read the full PRD before decomposing.
2. Start with foundation issues (auth, schema, design system tokens) before feature slices.
3. Produce a **Kanban-ready summary table** at the top:

| # | Title | Type | Priority | Depends On |
|---|-------|------|----------|------------|
| 1 | ...   | ...  | ...      | —          |

4. After the issues, suggest running `write-behavioural-tests` on Issue 1 before any implementation begins.

## Global Usage Note
Output is plain Markdown. Users can paste directly into GitHub Issues, Linear, Jira, or save as `docs/issues/sprint-N.md`. Stack-agnostic.
