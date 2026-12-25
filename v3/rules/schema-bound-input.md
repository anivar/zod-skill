---
title: "Bound Untrusted Input Before Checking Its Contents (Zod 3)"
impact: HIGH
description: In Zod 3 .max() reports an oversized array and still parses every element. Cap an array of unknown, then pipe into the element schema, and limit the request body.
tags: security, denial-of-service, max, array, record, depth, zod3
---

# Bound Untrusted Input Before Checking Its Contents (Zod 3)

Zod 4 form: `rules/schema-bound-input.md`.

## Problem

Zod 4.6.6 stops at an exceeded `.max()`. Zod 3 does not: it adds `too_big` and then parses every element, so 1,000 bad elements against `.max(100)` give 1,001 issues. This holds on 3.25.76 and for `zod/v3` in later 4.x releases (V20).

## Incorrect

```typescript
// BUG: .max() reports the size, and every element is still parsed
const Ids = z.array(z.string().uuid()).max(100)
```

## Correct

```typescript
// GOOD: the first stage checks only the size; .pipe() does not run after it fails
const Ids = z.array(z.unknown()).max(100).pipe(z.array(z.string().uuid()))

// GOOD: a record has no .max(); count the keys in the first stage
const Labels = z
  .record(z.unknown())
  .refine((v) => Object.keys(v).length <= 50, { message: "Too many keys" })
  .pipe(z.record(z.string().max(63), z.string().max(255)))

// GOOD: check the depth of parsed JSON before a recursive schema sees it
function withinDepth(value: unknown, max: number): boolean {
  let level: unknown[] = [value]
  for (let depth = 0; level.length > 0; depth++) {
    if (depth > max) return false
    level = level.flatMap((v) => (typeof v === "object" && v !== null ? Object.values(v) : []))
  }
  return true
}

const Shallow = z.unknown().refine((v) => withinDepth(v, 32), { message: "Nested too deeply" })
// Shallow.pipe(Category), with the recursive schema from schema-recursive-types
```

## Why

`withinDepth()` is for the output of `JSON.parse()`, which has no cycles; do not use it to detect one.

`.pipe()` runs its second schema only when the first one succeeded, which makes it the way to stop early in Zod 3. The request-body limit still comes first: the memory for the input is spent in `JSON.parse()`, before any schema runs.

`npm audit` reports every 3.x release under GHSA-mrhx-c7xc-m3w5. Installing `zod@^4.6.6` and importing `zod/v3` clears the report and leaves this behaviour as it was, so the bound is needed either way. See "Which Zod" in `SKILL.md`.
