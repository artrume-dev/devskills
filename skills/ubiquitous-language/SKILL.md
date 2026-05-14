---
name: ubiquitous-language
description: >
  Audits a codebase, PRD, or feature description for naming inconsistencies and proposes a canonical domain
  glossary. Use this skill when starting a new project, onboarding to an existing codebase, when the user says
  "what should we call X", "naming is confusing", "we use user/member/account interchangeably", or before
  any AI-assisted development session begins. Consistent naming is the single most impactful thing you can do
  to make Claude Code produce reliable, coherent output. Trigger aggressively — naming is almost always worth auditing.
---

# Skill: ubiquitous-language

## Purpose
Domain-Driven Design's most practical insight: when code, docs, and conversation use the same words for the same concepts, AI agents produce dramatically better output. This skill enforces that discipline.

---

## Phase 1: Audit Input

Accept any of:
- A PRD or feature description (text)
- A list of file paths or code snippets
- A rough description of the domain ("it's a SaaS app where companies have teams and teams have members")

---

## Phase 2: Identify Conflicts

Scan for synonym clusters — different words used for the same concept:

Common offenders:
| Concept | Possible synonyms found |
|---------|------------------------|
| The logged-in person | user, member, account, profile, person, customer, client |
| A group of users | team, org, organisation, workspace, tenant, company |
| A top-level item | project, board, space, document, resource |
| A permission level | role, permission, access, privilege, tier |
| Removing access | delete, remove, archive, deactivate, ban, kick |

For each conflict found, flag it clearly:
```
⚠️  CONFLICT: "user" (auth module) vs "member" (team module) vs "profile" (settings module)
    These appear to refer to the same entity in different contexts.
```

---

## Phase 3: Propose Canonical Terms

For each conflict, propose ONE canonical term and justify it:

```
✅  CANONICAL: "user" — matches the auth provider model, most widely used in the codebase,
    maps to what the domain experts (the client) call it in conversation.

    Replace:
    - "member"  → "user" (except when specifically referring to team membership: use "team member" or "membership")
    - "profile" → "user" (for the entity); use "user profile" only for the settings page noun
    - "account" → "user" (for the person); use "account" only for billing context
```

---

## Phase 4: Output the Glossary

Produce a `GLOSSARY.md` file:

```markdown
# Domain Glossary

> All code, PRDs, issues, and AI prompts must use these terms.

| Term | Definition | Avoid using |
|------|------------|-------------|
| User | A person with an account in the system | member, account, profile, person |
| Organisation | A top-level billing/ownership entity | org (in prose), company, workspace |
| Team | A named group within an Organisation | group, squad, department |
| ... | ... | ... |
```

---

## Phase 5: Codebase Rename Plan (if code was provided)

If the user provides code, produce a rename plan:

```
Files to update:
- src/models/member.ts        → rename to user.ts
- src/api/members/route.ts    → rename to users/route.ts
- Database column: member_id  → user_id (migration required)

Search-and-replace safe:
- "member" → "user" in: *.ts, *.tsx, *.md (exclude: "team member" compound)

Requires manual review:
- Any place "member" means "team membership" (not the person entity)
```

---

## Instructions

1. Be decisive. Pick one term and explain why. Don't list pros/cons without a recommendation.
2. Bias toward the term already most used in the codebase (least churn).
3. Prefer the term domain experts (non-developers) would naturally use.
4. Always output `GLOSSARY.md` — save to project root or `docs/`.
5. Keep the glossary under 30 terms for a typical project. Too many terms = over-engineering.

## Global Usage Note
Stack and framework agnostic. Applicable to any software project. The GLOSSARY.md should be committed to the repo and referenced in all future PRDs and prompts to Claude Code.
