---
title: "Enum and Literal Issues Carry Input (Zod 3)"
impact: HIGH
description: Zod 3 has no reportInput option, but enum and literal issues carry the input in received, and the default enum message repeats it. Set a message on a sensitive enum and never log the body.
tags: errors, security, logging, zod3
---

# Enum and Literal Issues Carry Input (Zod 3)

Zod 4 form: `rules/error-input-security.md`.

## Problem

Zod 4 adds `reportInput`, which copies the raw input onto every issue, and the rule says never to enable it in production. Zod 3 has no such option: an issue carries `code`, `path`, `message` and code-specific fields such as `expected`, `received` and `validation`, and on `invalid_type` `received` is a type name (V7). On `invalid_enum_value` and `invalid_literal` it is the input itself, and the default enum message quotes it (V22). The other exposure is the request body logged next to the issues.

## Incorrect

```typescript
const UserSchema = z.object({ email: z.string().email(), password: z.string().min(12) })

app.post("/register", (req, res) => {
  // @ts-expect-error reportInput is not a Zod 3 parse option
  const result = UserSchema.safeParse(req.body, { reportInput: true })
  if (!result.success) {
    // BUG: the body carries the password, and raw issues can carry enum and literal input
    logger.error("validation failed", { body: req.body, issues: result.error.issues })
    res.status(400).json({ errors: result.error.issues })
  }
})
```

## Correct

```typescript
// A message of your own keeps the input out of the enum issue's message
const Plan = z.enum(["free", "pro"], { message: "Invalid plan" })

app.post("/register", (req, res) => {
  const result = UserSchema.safeParse(req.body)
  if (!result.success) {
    const flat = result.error.flatten()
    logger.warn("validation_failed", { path: req.path, fieldErrors: flat.fieldErrors })
    res.status(400).json({ errors: flat.fieldErrors })
  }
})
```

## Why

`fieldErrors` holds messages keyed by field, so it leaves out `received`; it still carries the default enum message, which contains the input, and under `.strict()` the unknown key names (V22). A `custom` issue carries whatever `params` the refinement put there, so keep secrets out of `params` too. After a move to `zod/v4`, the Zod 4 rule applies: leave `reportInput` off outside development.
