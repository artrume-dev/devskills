---
name: write-behavioural-tests
description: >
  Writes behavioural tests (TDD-style) for a feature, module, or API endpoint BEFORE implementation begins.
  Tests describe WHAT the system does, not HOW it does it. Use this skill after prd-to-issues or api-contract-first,
  and before any Claude Code implementation session. Trigger on: "write tests for", "TDD", "test-driven",
  "what tests should I write", "write specs for", "add test coverage for". Also trigger when a user is about
  to implement something without tests — this is the most important habit to enforce. Works with Vitest, Jest,
  Playwright, Cypress, pytest, and any xUnit-style framework.
---

# Skill: write-behavioural-tests

## Purpose
Tests written before implementation serve as:
1. A precise specification for Claude Code to implement against
2. A verification mechanism that doesn't require reading generated code
3. Protection against regression during refactors
4. Documentation of intended behaviour

**Rule:** Never write tests that test implementation details (function internals, DB queries). Only test observable behaviour.

---

## Test Levels to Generate

### Unit / Integration Tests (default)
Test one module in isolation. Mock external dependencies.

### API / Route Tests
Test HTTP endpoints or tRPC procedures end-to-end within the server (real DB in test mode, or seeded in-memory).

### E2E Tests (Playwright/Cypress)
Test critical user journeys through the full browser stack. Only for flows that cross multiple systems.

---

## Output Format

### File header

```typescript
/**
 * Tests for: [Feature / Module name]
 * Covers:    [PRD section or issue number]
 * Level:     Unit | Integration | E2E
 */
```

### Test structure (Arrange–Act–Assert)

```typescript
describe('[Module/Feature name]', () => {

  describe('[sub-behaviour]', () => {

    it('should [observable outcome] when [condition]', async () => {
      // Arrange
      const input = { ... }

      // Act
      const result = await subjectUnderTest(input)

      // Assert
      expect(result).toEqual({ ... })
    })

  })

})
```

---

## Test Scenarios to Always Cover

For every feature, generate tests for:

| Scenario | Description |
|----------|-------------|
| ✅ Happy path | The normal successful case |
| ❌ Validation failure | Invalid / missing input |
| 🔒 Auth / permission | Unauthenticated or unauthorised caller |
| 🚫 Not found | Resource doesn't exist |
| ♻️ Idempotency | Calling twice produces safe result (where applicable) |
| 🔄 Edge case | Empty list, zero, null, max value, special characters |
| 💥 Dependency failure | What happens when DB / external API is down |

---

## Example Output (TypeScript / Vitest)

```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { createUser } from '@/modules/users/user.service'
import { mockUserRepository } from '@/tests/mocks/user-repository.mock'

describe('createUser', () => {

  beforeEach(() => {
    vi.clearAllMocks()
  })

  describe('happy path', () => {
    it('should return the created user when input is valid', async () => {
      // Arrange
      mockUserRepository.findByEmail.mockResolvedValue(null)
      mockUserRepository.create.mockResolvedValue({
        id: 'usr_123',
        name: 'Alice',
        email: 'alice@example.com',
        role: 'user',
        createdAt: new Date(),
      })

      // Act
      const result = await createUser({ name: 'Alice', email: 'alice@example.com' })

      // Assert
      expect(result.ok).toBe(true)
      expect(result.value).toMatchObject({ name: 'Alice', email: 'alice@example.com' })
    })
  })

  describe('validation', () => {
    it('should return VALIDATION_FAILED when email is missing', async () => {
      const result = await createUser({ name: 'Alice', email: '' })
      expect(result.ok).toBe(false)
      expect(result.error.type).toBe('VALIDATION_FAILED')
      expect(result.error.fields).toContain('email')
    })
  })

  describe('conflict', () => {
    it('should return EMAIL_ALREADY_EXISTS when email is taken', async () => {
      mockUserRepository.findByEmail.mockResolvedValue({ id: 'existing' })
      const result = await createUser({ name: 'Alice', email: 'alice@example.com' })
      expect(result.ok).toBe(false)
      expect(result.error.type).toBe('EMAIL_ALREADY_EXISTS')
    })
  })

})
```

---

## Anti-Patterns to Avoid

❌ `expect(mockFn).toHaveBeenCalledWith(...)` — tests implementation, not behaviour
❌ Testing private methods directly
❌ Brittle selectors in E2E: `cy.get('.btn-primary-2')` → use `cy.getByRole('button', { name: 'Submit' })`
❌ `expect(result).toBeDefined()` — too weak, assert on actual shape
❌ Multiple unrelated assertions in one `it()` block

---

## Instructions

1. Generate ALL scenario types from the table above — don't skip error cases.
2. Write tests that will FAIL before implementation (red phase of TDD).
3. After generating, tell the user: "Run these tests — they should all fail. Now use Claude Code to make them pass."
4. If the user provides an API contract (from `api-contract-first`), map each contract error type to a test.

## Global Usage Note
Adapts to any test framework. Mention your stack (Vitest/Jest/pytest/RSpec) and the output will use correct syntax. The behavioural testing philosophy is universal.
