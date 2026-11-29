---
title: Evolve Schemas Without Breaking Consumers
impact: HIGH
description: Decide whether a schema parses input or describes output before calling a change safe. Additive changes are safe for input, and a new union member or a loosened bound breaks output readers.
tags: architecture, versioning, backward-compatibility, api-evolution
---

# Evolve Schemas Without Breaking Consumers

## Problem

Removing or tightening fields in a Zod schema silently breaks consumers. Because `z.object()` strips unknown keys by default, removed fields vanish from parsed output without any error — consumers reading that field get `undefined` at runtime despite TypeScript showing no compile error if they haven't updated their types.

## Incorrect

```typescript
// v1 — consumers depend on `role`
const UserV1 = z.object({
  name: z.string(),
  email: z.email(),
  role: z.enum(["admin", "user"]),
  nickname: z.string(),
})

// v2 — BREAKING: removed `role`, consumers silently get undefined
const UserV2 = z.object({
  name: z.string(),
  email: z.email(),
  nickname: z.string(),
  // role is gone — consumers calling user.role get undefined
})
```

## Correct

```typescript
// v2 — non-breaking: keep role, add displayName as optional, deprecate nickname
const UserV2 = z.object({
  name: z.string(),
  email: z.email(),
  role: z.enum(["admin", "user"]),         // kept — not removed
  nickname: z.string(),                     // kept — deprecate in docs, remove in v3
  displayName: z.string().optional(),       // new — optional so old payloads still parse
})

type UserV2 = z.infer<typeof UserV2>
```

## Decision Table: Schema Changes

Whether a change breaks depends on which way the data flows. An **input** schema parses what callers send you (a request body, a form, a message you consume): it breaks when data that used to pass now fails. An **output** schema describes what you send (a response, an event you publish): it breaks when a consumer meets a shape or value it does not handle.

| Change | Input schema | Output schema | Safe approach |
|--------|--------------|---------------|---------------|
| Add optional field | No | No | `.optional()`: old data still parses, readers ignore it |
| Add required field | **Yes**: old payloads fail | No for readers | Input: optional first, required in the next major |
| Remove field | No: old payloads still parse, the key is stripped | **Yes**: readers get `undefined` | Deprecate first, remove in the next major |
| Tighten constraint (e.g., min 1 → min 5) | **Yes**: valid data now fails | No | Input: announce, then tighten in the next major |
| Loosen constraint (e.g., min 5 → min 1) | No | **Yes**: readers relying on the bound break | Output: treat it as a major change |
| Rename field | **Yes** | **Yes** | Add the new name, keep the old one, migrate |
| Change type (e.g., string → number) | **Yes** | **Yes** | New field with a new name, deprecate the old |
| Add union or enum member | No | **Yes**: an exhaustive `switch` meets a value it has no case for | Output: ship readers that handle unknown values first |
| Remove union or enum member | **Yes**: data with that value fails | No | Input: deprecate the value first |

## Why

Zod schemas are runtime contracts. Changing them has the same impact as changing an API — consumers that depend on the shape will break. For an input schema, additive changes (new optional fields, loosened constraints, new union members) are safe and subtractive changes need a migration. For an output schema the direction flips: a new union member or a loosened bound reaches readers that do not expect it. Decide which side of the contract the schema sits on before calling a change safe.
