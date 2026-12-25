---
title: reportInput Leaks Sensitive Data
impact: HIGH
description: Never enable reportInput in production. It embeds raw input values in error messages.
tags: security, reportInput, logging, production
---

# reportInput Leaks Sensitive Data

## Problem

The `reportInput` parse option includes the raw input value in each issue. Zod leaves it out by default for this reason (zod.dev/error-customization). If enabled in production, sensitive data (passwords, tokens, PII) ends up in error logs, monitoring systems, and API responses.

## Incorrect

```typescript
const UserSchema = z.object({ email: z.email(), password: z.string().min(12) })

// BUG: leaks passwords, tokens, PII into error messages
app.post("/register", (req, res) => {
  const result = UserSchema.safeParse(req.body, { reportInput: true })
  if (!result.success) {
    // error.issues[0].input could contain: "myP@ssw0rd123"
    logger.error(result.error.issues)
    res.status(400).json({ errors: result.error.issues })
  }
})
```

## Correct

```typescript
// GOOD: only use reportInput in development/debugging
const parseOptions = {
  reportInput: process.env.NODE_ENV === "development",
}

app.post("/register", (req, res) => {
  const result = UserSchema.safeParse(req.body, parseOptions)
  if (!result.success) {
    // In production, issues carry no input values. Unknown and record key names still appear
    const flat = z.flattenError(result.error)
    res.status(400).json({ errors: flat.fieldErrors })
  }
})
```

## Why

Error issues are routinely logged, sent to error monitoring (Sentry, Datadog), and sometimes returned in API responses. Including raw input values in these flows violates data privacy principles and can expose sensitive user data.

Input reaches an error in three ways even with `reportInput` off: `unrecognized_keys` names the unknown keys in `keys` and in its message, a record or map key appears in `path`, or in `key` when a map key is an object, and a custom message carries whatever you build it from, such as `issue.input` or the `message` of a caught `JSON.parse()` error. Escape such text before writing it to a line-based log.
