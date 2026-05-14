---
name: api-contract-first
description: >
  Defines the complete API contract — request/response shapes, routes, error codes, and types — BEFORE any
  implementation is written. Use this skill whenever a new API endpoint, tRPC procedure, GraphQL resolver,
  server action, or internal service boundary is being created. Trigger on: "new API route", "add an endpoint for",
  "create a server action", "what should this API look like", "define the contract for". This skill decouples
  frontend and backend development so both can proceed in parallel against an agreed spec. The contract becomes
  the authoritative source for types, mocks, and tests across the full stack.
---

# Skill: api-contract-first

## Purpose
Before a single line of implementation is written, agree on the exact shape of every API boundary.
This prevents the most common full-stack bottleneck: frontend blocked on backend, or mismatched
assumptions discovered late in development.

---

## Output Format

### 1. Contract Summary Table

| Endpoint / Procedure | Method | Auth Required | Purpose |
|----------------------|--------|---------------|---------|
| /api/users           | GET    | Yes           | List users with pagination |
| /api/users/:id       | DELETE | Admin only    | Remove a user |

### 2. Full Contract Spec (per endpoint)

```
────────────────────────────────────────────
ENDPOINT: POST /api/[resource]
PURPOSE:  [What this does in plain English]
AUTH:     [None | Bearer token | Session | API key | Role: admin]
────────────────────────────────────────────

REQUEST
  Headers:
    Content-Type: application/json
    Authorization: Bearer <token>  (if required)

  Path params:
    id: string (UUID)

  Query params:
    page?: number (default: 1)
    limit?: number (default: 20, max: 100)

  Body:
    {
      "name": string,           // required, 1–100 chars
      "email": string,          // required, valid email format
      "role": "admin" | "user"  // optional, default: "user"
    }

RESPONSE — Success (201 Created)
    {
      "id": string,
      "name": string,
      "email": string,
      "role": "admin" | "user",
      "createdAt": string  // ISO 8601
    }

RESPONSE — Errors
  400 Bad Request
    { "error": "VALIDATION_FAILED", "fields": ["email"] }
  401 Unauthorized
    { "error": "UNAUTHENTICATED" }
  403 Forbidden
    { "error": "INSUFFICIENT_PERMISSIONS", "required": "admin" }
  409 Conflict
    { "error": "EMAIL_ALREADY_EXISTS" }
  500 Internal Server Error
    { "error": "INTERNAL_ERROR", "requestId": string }

RATE LIMIT: 100/minute per IP
IDEMPOTENT: No
```

### 3. Shared Type Definitions

```typescript
// types/api/[resource].ts — shared between frontend and backend

export type CreateUserRequest = {
  name: string
  email: string
  role?: 'admin' | 'user'
}

export type CreateUserResponse = {
  id: string
  name: string
  email: string
  role: 'admin' | 'user'
  createdAt: string
}

export type ApiError =
  | { error: 'VALIDATION_FAILED'; fields: string[] }
  | { error: 'UNAUTHENTICATED' }
  | { error: 'INSUFFICIENT_PERMISSIONS'; required: string }
  | { error: 'EMAIL_ALREADY_EXISTS' }
  | { error: 'INTERNAL_ERROR'; requestId: string }
```

### 4. Frontend Mock (generated from contract)

```typescript
// mocks/api/[resource].ts — frontend can develop against this immediately

export const mockCreateUser = (input: CreateUserRequest): CreateUserResponse => ({
  id: 'usr_mock_123',
  name: input.name,
  email: input.email,
  role: input.role ?? 'user',
  createdAt: new Date().toISOString(),
})
```

### 5. Contract Checklist
- [ ] All possible error states are named and typed (no generic 400/500)
- [ ] No implementation details leak into the contract (no DB field names)
- [ ] Pagination pattern is consistent with other list endpoints
- [ ] Date/time format is consistent (ISO 8601 throughout)
- [ ] Auth requirements are explicit
- [ ] Response shape is the same whether returning one item or a list (consistent wrapping)

---

## Instructions

1. Always define errors explicitly — "something went wrong" is not an error type.
2. Generate the shared TypeScript types automatically from the contract.
3. Generate a mock immediately — the frontend team should never wait on the backend.
4. If the user is using tRPC, output the router procedure definition instead of REST.
5. If the user is using GraphQL, output the schema SDL instead.
6. After defining the contract, recommend `write-behavioural-tests` to test against it.

## Global Usage Note
Adapts to REST, tRPC, GraphQL, gRPC, or server actions. The contract-first principle is universal. Save contract files to `docs/api/` or `src/types/api/`.
