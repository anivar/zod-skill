---
title: Pipe for Staged Parsing
impact: MEDIUM
description: Use .pipe() to chain validation stages. Parse string → coerce number → validate range.
tags: pipe, staged, coerce, chain
---

# Pipe for Staged Parsing

## Problem

Complex validation chains that coerce and validate in multiple stages become messy when done in a single transform. Each stage should parse the output of the previous stage.

## Incorrect

```typescript
// BAD: everything in one transform — no intermediate validation
const PortNumber = z.string().transform((val) => {
  const n = parseInt(val, 10)
  if (isNaN(n)) throw new Error("Not a number") // wrong: shouldn't throw
  if (n < 1 || n > 65535) throw new Error("Invalid port") // wrong: shouldn't throw
  return n
})
```

## Correct

```typescript
// GOOD: staged parsing with pipe
const PortNumber = z
  .string()
  .regex(z.regexes.integer, "Port must be digits") // stage 1: decimal digits only
  .transform(Number) // stage 2: string → number
  .pipe(z.int().min(1).max(65535)) // stage 3: validate the range

PortNumber.parse("8080") // 8080
PortNumber.safeParse("abc").success // false: stage 1 fails
PortNumber.safeParse("0x50").success // false: stage 1 fails
PortNumber.safeParse("99999").success // false: stage 3 fails
```

## Why

`.pipe()` feeds the output of one schema into another. Each stage produces Zod issues on failure, and each stage's type is inferred.

Check the string before converting it. `z.coerce.number()` looks like the obvious first stage, but it accepts whatever `Number()` accepts: `"0x50"` becomes 80, `"1e3"` becomes 1000 and `" 80 "` becomes 80. Use `.pipe(z.coerce.number())` only when those inputs are acceptable, for example a value you produced yourself.
