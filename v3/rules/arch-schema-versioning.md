---
title: "Evolve Schemas Without Breaking Consumers (Zod 3)"
impact: HIGH
description: In Zod 3 too, decide whether a schema parses input or describes output before calling a change safe. Additive changes are safe for input, and a new union member or a loosened bound breaks output readers.
tags: architecture, versioning, compatibility, zod3
---

# Evolve Schemas Without Breaking Consumers (Zod 3)

Zod 4 form: `rules/arch-schema-versioning.md`. The rule is the same; the email format is the Zod 3 method.

## Problem

Removing or tightening a field breaks consumers silently: `z.object()` strips unknown keys by default, so a removed field vanishes from the parsed output and consumers read `undefined` with no compile error until they update their types.

## Incorrect

```typescript
// v1 — consumers depend on `role`
const UserV1 = z.object({
  name: z.string(),
  email: z.string().email(),
  role: z.enum(["admin", "user"]),
  nickname: z.string(),
})

// v2 — BREAKING: `role` removed; consumers get undefined
const UserV2 = z.object({
  name: z.string(),
  email: z.string().email(),
  nickname: z.string(),
})
```

## Correct

```typescript
// v2 — non-breaking: keep role, add displayName as optional, deprecate nickname
const UserV2 = z.object({
  name: z.string(),
  email: z.string().email(),
  role: z.enum(["admin", "user"]), // kept
  nickname: z.string(), // kept; deprecate in docs, remove in v3
  displayName: z.string().optional(), // new — optional so old payloads still parse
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

A schema is a runtime contract, and changing it has the same effect as changing an API. For an input schema, additive changes are safe and subtractive ones need a coordinated migration; for an output schema a new union member or a loosened bound breaks readers (see the table). One Zod 3 point to remember here: `.default()` on a new field parses the default value (V9), so a default that fails the field's own checks breaks every old payload at once.
