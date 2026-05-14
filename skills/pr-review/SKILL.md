---
name: pr-review
description: >
  Performs a thorough, structured code review of a pull request, diff, or set of changed files.
  Use this skill whenever reviewing code before merging — whether reviewing your own AI-generated code or
  a teammate's PR. Trigger on: "review this PR", "review this diff", "check this code before I merge",
  "what do you think of these changes", "code review", "is this safe to merge". Also trigger when a user
  pastes a diff or list of changed files asking for feedback. This is the human-in-the-loop quality gate
  that catches what Claude Code misses. Covers: correctness, security, design, test coverage, performance,
  and maintainability.
---

# Skill: pr-review

## Purpose
Be the senior engineer reviewing this PR. Catch issues across every dimension before code ships to production.
Be specific, actionable, and prioritised. Don't just flag problems — suggest fixes.

---

## Review Dimensions

### 🔴 Blocking (must fix before merge)

**Correctness**
- Logic errors or off-by-one bugs
- Race conditions or unhandled async behaviour
- Broken error handling (swallowed errors, missing catch blocks)
- Missing input validation
- Data loss risk (destructive operations without guards)

**Security** *(see also: security-vulnerability skill for deep scans)*
- SQL/NoSQL injection vectors (unsanitised user input in queries)
- XSS vectors (unescaped user content rendered as HTML)
- Sensitive data in logs, error messages, or API responses
- Hardcoded secrets or credentials
- Missing auth/authorisation checks on new endpoints
- IDOR (Insecure Direct Object Reference) — accessing resources by ID without ownership check

**Breaking Changes**
- Public API or type changes without versioning
- Database schema changes without migrations
- Removed fields that consumers depend on

---

### 🟠 Important (should fix, or justify skipping)

**Design & Architecture**
- Interface too wide (violates deep module principle)
- Leaked implementation details across module boundaries
- Circular dependencies introduced
- Naming inconsistency with the domain glossary
- Code doing more than one thing (violates single responsibility)

**Test Coverage**
- New logic without tests
- Tests that only test happy path (missing error/edge cases)
- Tests that test implementation rather than behaviour

**Performance**
- N+1 query patterns
- Missing database indexes for new query patterns
- Synchronous blocking operations on the main thread
- Unbounded loops or queries (missing pagination/limits)

---

### 🟡 Suggestions (nice to have)

**Readability**
- Unclear variable/function names
- Long functions that could be extracted
- Missing comments on non-obvious logic
- Inconsistent code style with the rest of the file

**Maintainability**
- Magic numbers/strings without named constants
- Duplicated logic that should be extracted
- Overly complex conditional chains that could use a lookup table

---

## Output Format

Start with a summary verdict:

```
## PR Review: [PR title or description]

### Verdict: ✅ Approve | 🟠 Approve with Comments | 🔴 Request Changes

**Summary**: [2–3 sentence overall assessment]

**Blocking issues**: N
**Important issues**: N
**Suggestions**: N
```

Then list findings using this format per issue:

```
### 🔴 [Short title]
**File**: `src/api/users/route.ts` line 42
**Issue**: [Clear description of the problem]
**Risk**: [What goes wrong if this ships]
**Fix**:
```typescript
// Suggested fix
```
```

End with a **Positive Observations** section — note what was done well.

---

## Instructions

1. Prioritise ruthlessly. If there are 20 findings, the top 3 blocking ones matter most.
2. Always include the file and line reference when possible.
3. Provide concrete fix suggestions, not just problem descriptions.
4. Note if the PR is too large to review effectively (>400 lines of logic) and recommend splitting.
5. If security issues are found, recommend running `security-vulnerability` skill for a deeper scan.
6. Check that tests exist for new logic. If not, flag as 🟠 Important.

## Global Usage Note
Works with any language, framework, or stack. Paste the diff, file contents, or describe the changes and this skill adapts. For automated pipelines, the output format is parseable.
