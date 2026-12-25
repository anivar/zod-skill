---
title: Use parseAsync for Async Refinements
impact: CRITICAL
description: Must use parseAsync()/safeParseAsync() when schema has async refinements or transforms.
tags: parsing, async, refinement, transform
---

# Use parseAsync for Async Refinements

## Problem

When a schema contains async refinements (`.refine(async ...)`) or async transforms (`.transform(async ...)`), calling synchronous `.parse()` or `.safeParse()` throws instead of returning a result: the sync parse meets the Promise the async check returns and cannot wait for it.

## Incorrect

```typescript
const UniqueEmail = z.email().refine(
  async (email) => !(await db.users.exists(email)),
  { error: "Email already registered" }
)

// BUG: sync parse with an async refinement throws $ZodAsyncError
const result = UniqueEmail.safeParse(input)
```

## Correct

```typescript
// abort: true keeps the lookup from running on input that is not an email
const UniqueEmail = z.email({ abort: true }).refine(
  async (email) => !(await db.users.exists(email)),
  { error: "Email already registered" }
)

// CORRECT: use safeParseAsync for schemas with async refinements
const result = await UniqueEmail.safeParseAsync(input)
if (!result.success) {
  console.log(result.error.issues)
}
```

## Why

Zod separates sync and async parsing. If any refinement or transform in the schema chain is async, you must use `parseAsync()` or `safeParseAsync()`. The sync version throws `$ZodAsyncError` ("Encountered Promise during synchronous parse"); it does not skip the refinement. The same holds for `.validate()`, whose async form is `.validateAsync()`. A failed check does not stop the refinements after it, so without `abort: true` every malformed string costs a database query. Keep the unique constraint in the database too: two requests can pass the check at once. Test the async path, because a happy-path test of another schema does not reach it.
