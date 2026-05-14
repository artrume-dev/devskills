---
name: write-a-prd
description: >
  Converts a raw idea, feature request, or vague goal into a structured Product Requirements Document (PRD).
  Use this skill BEFORE writing any code, creating any tasks, or prompting Claude Code to implement anything.
  Trigger whenever the user says "I want to build", "new feature", "add X to the app", "I have an idea for",
  or when a development session is about to begin without a clear written spec. This is the first gate in the
  engineering workflow — never skip it. Works for any project type: web apps, APIs, mobile, CLI tools.
---

# Skill: write-a-prd

## Purpose
Transform a vague idea into a precise, AI-agent-ready Product Requirements Document. This PRD becomes the single source of truth for all downstream tasks, tests, and implementation.

## Output Format

Produce a Markdown document with the following sections:

---

### 1. Overview
- **Feature name**: Short, domain-accurate name using ubiquitous language
- **Problem statement**: What user pain does this solve? (1–3 sentences)
- **Success criteria**: How will we know this is done and working?

### 2. User Stories
List as: `As a [role], I want to [action] so that [outcome].`
Include at minimum: happy path, error/failure path, edge case.

### 3. Functional Requirements
Numbered list of concrete behaviours the system must exhibit.
Use precise domain language. Avoid implementation details.

### 4. Non-Functional Requirements
- Performance expectations
- Security considerations
- Accessibility requirements
- Browser/platform support (if applicable)

### 5. Scope
**In scope** (explicit list)
**Out of scope** (explicit list — equally important)

### 6. Open Questions
Anything that needs a decision before implementation can begin.

### 7. Acceptance Criteria
Checkboxes the developer/QA can use to verify completion. These will become the basis for behavioural tests.

---

## Instructions

1. Ask clarifying questions ONLY if critical information is missing (role, core action, or success state).
2. Make reasonable assumptions and state them clearly in the PRD under a "Assumptions" subsection.
3. Use the project's existing domain language if the user provides context about their codebase.
4. Keep requirements technology-agnostic unless the user specifies a stack.
5. After producing the PRD, suggest running `prd-to-issues` as the next step.

## Global Usage Note
This skill is stack-agnostic. It works equally for React/Next.js frontends, Node/Python backends, mobile apps, and CLI tools. Always produce output in plain Markdown so it can be saved to the project repo (e.g. `docs/prd/feature-name.md`).
