---
title: Bound Untrusted Input Before Checking Its Contents
impact: HIGH
description: Put .max() first on every untrusted array, set and map, cap record keys and nesting depth yourself, and limit the request body before Zod runs.
tags: security, denial-of-service, max, array, record, depth
---

# Bound Untrusted Input Before Checking Its Contents

## Problem

`safeParse()` reports every issue, so a caller who sends a million bad array elements gets a million issue objects allocated, and the error response is larger than the request. Since Zod 4.6.6 a size limit on an array, set or map is checked before the elements, but only when it comes before any refinement.

## Incorrect

```typescript
// BUG: no limit; 1,000 bad elements give 1,000 issues
const Unbounded = z.object({ ids: z.array(z.uuid()) })

// BUG: .max() after .refine() is checked last, so every element is still visited
const CappedLate = z
  .array(z.uuid())
  .refine((ids) => new Set(ids).size === ids.length, { error: "Duplicate id" })
  .max(100)

// BUG: a length test inside .superRefine() also runs after the elements
const CappedInRefinement = z.array(z.uuid()).superRefine((ids, ctx) => {
  if (ids.length > 100) ctx.addIssue({ code: "custom", message: "Too many ids", input: ids })
})
```

## Correct

```typescript
// GOOD: an oversized array gives one too_big issue and no element is parsed
const Ids = z
  .array(z.uuid())
  .max(100)
  .refine((ids) => new Set(ids).size === ids.length, { error: "Duplicate id" })

// GOOD: z.record() has no .max(); count the keys first, and stop there on failure
const Labels = z
  .custom<Record<string, unknown>>(
    (v) => typeof v === "object" && v !== null && Object.keys(v).length <= 50,
    { error: "Expected an object with at most 50 keys", abort: true }
  )
  .pipe(z.record(z.string().max(63), z.string().max(255)))

// GOOD: check the depth of parsed JSON before a recursive schema or z.json() sees it
function withinDepth(value: unknown, max: number): boolean {
  let level: unknown[] = [value]
  for (let depth = 0; level.length > 0; depth++) {
    if (depth > max) return false
    level = level.flatMap((v) => (typeof v === "object" && v !== null ? Object.values(v) : []))
  }
  return true
}

const Metadata = z
  .unknown()
  .refine((v) => withinDepth(v, 32), { error: "Nested too deeply", abort: true })
  .pipe(z.json())
```

## Why

| Input | Limit | What happens without it |
|-------|-------|-------------------------|
| Request body | The server's body limit, e.g. `express.json({ limit: "100kb" })` | The memory is spent in `JSON.parse()` before any schema runs |
| `z.array()`, `z.set()`, `z.map()` | `.max(n)` before any refinement, on zod 4.6.6 or later | One issue per bad element |
| `z.record()`, a tuple with `.rest()` | A count before the schema, as in `Labels` | One issue per bad entry |
| Recursive schema, `z.json()` | A depth check before the schema | A `RangeError` escapes `safeParse()`; on Node about 30 KB of nested arrays or objects is enough |
| `z.string()` | `.max(n, { abort: true })` | Later refinements run on the whole string; `.max(n)` alone rejects it but does not stop them |

An oversized array reports only `too_big`: the element issues and the later refinements do not run, so a test that expects both fails on 4.6.6. `.encode()` does not stop early. The body limit is the one limit that covers every version and every shape; the schema limits say what the domain allows. `npm audit` flags zod below 4.6.6 under GHSA-mrhx-c7xc-m3w5 for the array case. Its CVE was rejected as expected validator behaviour, and upgrading alone does nothing for a schema with no `.max()`.

`withinDepth()` is for the output of `JSON.parse()`, which has no cycles.
