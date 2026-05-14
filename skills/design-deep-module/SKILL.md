---
name: design-deep-module
description: >
  Designs a "deep module" for any new feature, service, component, or area of the codebase: a minimal public
  interface hiding a complex implementation. Use this skill when starting to build any new module, service,
  hook, class, or API layer — BEFORE writing implementation code. Trigger on: "how should I structure X",
  "design the architecture for", "what's the interface for", "I need a service for", "help me design this module".
  Also trigger proactively when a user is about to implement something complex without a clear interface design.
  Based on John Ousterhout's principle from A Philosophy of Software Design: deep modules reduce cognitive load
  and make AI-assisted development dramatically more reliable.
---

# Skill: design-deep-module

## Purpose
Define the minimal public interface of a module before any implementation is written. This:
- Gives Claude Code a precise target to implement against
- Prevents interface bloat that makes AI-generated code unpredictable
- Enables independent testing of each layer
- Reduces the cognitive surface area the developer needs to hold in their head

---

## The Deep Module Principle

```
SHALLOW MODULE (bad):
  Public interface: 12 functions, 8 config options, 3 event hooks
  Implementation:   200 lines
  Ratio:            High interface complexity / low value

DEEP MODULE (good):
  Public interface: 2–3 functions, 1 clear input/output shape
  Implementation:   500 lines of complex logic, safely hidden
  Ratio:            Low interface complexity / high value
```

---

## Output Format

### 1. Module Identity
```
Name:       [ModuleName] — use ubiquitous language
Purpose:    One sentence. What does this module DO for its callers?
Hides:      What complexity is encapsulated and NOT exposed?
```

### 2. Public Interface
Technology-agnostic first, then translated to the project's stack.

```typescript
// What callers see — keep this as small as possible

interface [ModuleName] {
  methodName(input: InputType): Promise<OutputType>
  // ... ideally 1–4 methods total
}

type InputType = {
  // Only fields the caller should know about
}

type OutputType = {
  // Only fields the caller needs
}

// Error cases (explicit, not thrown implicitly)
type [ModuleName]Error =
  | { type: 'NOT_FOUND'; id: string }
  | { type: 'PERMISSION_DENIED' }
  | { type: 'VALIDATION_FAILED'; fields: string[] }
```

### 3. What's Hidden (Private)
List the internal concerns the caller should NEVER need to know about:
- Database queries / ORM calls
- External API calls
- Caching logic
- Retry/error handling internals
- Data transformation
- Logging/observability

### 4. Usage Examples
Show 2–3 call-site examples. These become the basis for tests.

```typescript
// Happy path
const result = await userService.findById({ id: 'usr_123' })

// Error case
const result = await userService.findById({ id: 'nonexistent' })
// result.error.type === 'NOT_FOUND'
```

### 5. Module Boundary Checklist
- [ ] Interface has ≤ 5 public methods/functions
- [ ] No implementation types leak through the interface (no ORM models, no raw DB rows)
- [ ] All error cases are explicit in the return type
- [ ] The module can be swapped for a mock/stub using only the interface
- [ ] A new developer can use this module without reading its implementation

### 6. Red Flags (flag if present)
- More than 5 public methods → split into two modules
- Config object with >5 options → simplify or use named presets
- Callback/event system → usually a sign the module is doing too much
- Circular dependency with another module → redesign boundary

---

## Instructions

1. Always start with the *caller's* perspective: what is the simplest interface a caller could ask for?
2. Push ALL complexity inward. If in doubt, hide it.
3. After designing the interface, suggest `write-behavioural-tests` next — tests should be written against the interface, not the implementation.
4. If the proposed interface is still too large, offer to split into sub-modules.

## Global Usage Note
Stack-agnostic at the design level. Translates to TypeScript interfaces, Python protocols/ABCs, Go interfaces, or plain function signatures depending on the project stack.
