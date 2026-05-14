---
name: codebase-health-check
description: >
  Audits a codebase, directory, or set of files for structural health issues: bloated interfaces, leaked
  abstractions, circular dependencies, naming inconsistencies, missing tests, and AI-generated spaghetti.
  Use before a big feature, after a long AI-assisted sprint, when the codebase "feels messy", during tech
  debt sprints, or when onboarding to a new project. Trigger on: "health check", "codebase audit",
  "technical debt", "messy codebase", "refactoring plan", "clean up the code", "code quality",
  "the codebase is getting out of control". Outputs a prioritised list of findings and a remediation plan.
---

# Skill: codebase-health-check

## Purpose
After weeks of AI-assisted development, codebases accumulate structural debt that individual PRs don't catch.
This skill provides a holistic view of what's degrading, why it matters, and what to fix first.

---

## Audit Dimensions

### 1. Module & Boundary Health
- **Shallow modules**: Files with many small exported functions that expose too much internals
- **Boundary violations**: Module A importing from deep inside module B (not its public index)
- **God files**: Single files >300 lines doing multiple unrelated things
- **Circular dependencies**: A imports B imports A

Flag with:
```
⚠️  SHALLOW MODULE: src/utils/auth.ts exports 14 functions
    Recommendation: Group into AuthTokenService (3 functions) + AuthValidation (4 functions)
```

### 2. Naming & Language Consistency
- Domain terms used inconsistently across files (see `ubiquitous-language` skill)
- Abbreviations that obscure meaning (`usr`, `cfg`, `mgr`)
- Misleading names (`getUserData` that actually mutates state)
- Inconsistent casing conventions across similar files

### 3. Test Coverage Gaps
- Modules with no test files
- Test files that only cover happy paths
- Tests coupled to implementation (mock-heavy, tests internals)
- E2E tests that duplicate unit test coverage without adding value

### 4. AI-Generated Code Patterns to Flag
These are common outputs of unchecked AI coding sessions:
- **Copy-paste duplication**: Nearly identical functions in multiple files
- **Inconsistent error handling**: Some functions throw, others return `null`, others return `{ error }`
- **Mixed abstraction levels**: Low-level DB code mixed with business logic in the same function
- **Unused code**: Functions, types, imports that are defined but never referenced
- **Over-engineering**: Factories, registries, and plugin systems for single-use code

### 5. Performance Hotspots
- N+1 query patterns in loops
- Missing `await` on async calls (silent bugs)
- Synchronous file I/O or blocking crypto on the main thread
- Missing indexes implied by query patterns in the code

### 6. Dependency Health
- Packages imported in only one place that could be replaced with a standard lib
- Packages with no recent updates or deprecated status
- Inconsistent use of a library (same thing done 3 ways)

---

## Output Format

### Executive Summary
```
## Codebase Health Report
Date: [today]
Scope: [what was reviewed]

### Overall Health: 🟢 Good | 🟡 Needs Attention | 🔴 Critical Debt

| Dimension | Status | Issue Count |
|-----------|--------|-------------|
| Module Boundaries | 🟡 | 4 |
| Naming Consistency | 🔴 | 8 |
| Test Coverage | 🟡 | 3 |
| AI Pattern Debt | 🟠 | 6 |
| Performance | 🟢 | 1 |
```

### Prioritised Findings

**Priority 1 — Fix This Week**
```
[Finding title]
Files affected: [list]
Why it matters: [impact on AI-assisted dev / maintainability / correctness]
Effort: Small | Medium | Large
Fix: [concrete steps]
```

### Remediation Roadmap
Order findings into a suggested sprint plan:
- Sprint 1: Quick wins (small effort, high impact)
- Sprint 2: Structural fixes (medium effort)
- Sprint 3: Big refactors (large effort, plan carefully)

---

## Instructions

1. Ask for the codebase entry point or a directory listing if not provided.
2. Prioritise findings by *impact on AI-assisted development* — issues that cause Claude Code to produce unreliable output should rank highest.
3. Don't list every minor style issue — focus on structural and architectural health.
4. For each finding, estimate effort: Small (<1hr) / Medium (half day) / Large (1–3 days).
5. Suggest `ubiquitous-language` skill for naming issues, `design-deep-module` for boundary issues.

## Global Usage Note
Stack-agnostic. Works for TypeScript, Python, Go, Ruby, and more. Provide file contents, a directory tree, or paste specific files for review.
