---
title: Reuse Schemas with Composition
impact: MEDIUM
description: Define schemas once. Use .pick() and .partial() to derive variants; .omit() lets fields added later through.
tags: composition, pick, omit, partial, DRY
---

# Reuse Schemas with Composition

## Problem

Duplicating field definitions across related schemas (Create, Update, Response) leads to drift. When a field changes, only some schemas get updated.

## Incorrect

```typescript
// BAD: fields duplicated across schemas
const UserCreate = z.object({
  name: z.string(),
  email: z.email(),
  password: z.string().min(8),
})

const UserUpdate = z.object({
  name: z.string().optional(),
  email: z.email().optional(),
  // forgot password field — drift
})

const UserResponse = z.object({
  id: z.string(),
  name: z.string(),
  email: z.email(),
  createdAt: z.date(),
})
```

## Correct

```typescript
// GOOD: single source, derive variants
const User = z.object({
  id: z.string(),
  name: z.string(),
  email: z.email(),
  password: z.string().min(8),
  createdAt: z.date(),
})

const UserCreate = User.pick({ name: true, email: true, password: true })
const UserUpdate = User.pick({ name: true, email: true }).partial()
const UserResponse = User.pick({ id: true, name: true, email: true, createdAt: true })
```

## Why

`pick()`, `omit()`, `partial()`, and `required()` derive new schemas from a base. Changes to the base propagate automatically to all derived schemas. The inferred types also stay in sync. Use `.pick()` for what a client may send and what it may read: with `.omit()`, an `isAdmin` or `resetToken` field added to `User` later is accepted from the client and returned to it. `.exactPartial()` (Zod 4.5) makes keys omittable without accepting an explicit `undefined`, and `z.deepPartial()` makes nested objects partial too. `.partial()` and `z.deepPartial()` throw on an object that carries its own refinement.
