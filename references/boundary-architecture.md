# Boundary Architecture — Where Zod Fits

Checked against Zod 4.6.7, Express 5, tRPC 11, React Hook Form 7 with @hookform/resolvers 7, and @t3-oss/env-nextjs 0.13.

## Contents

- Overview
- Express / Fastify — Route Handler vs Middleware
- tRPC — `.input()` Parsing
- Next.js Server Actions
- React Hook Form — zodResolver
- Environment Variables — Startup Parsing
- External API Responses
- Database Layer
- Summary: Boundary Layer Checklist

## Overview

Zod belongs at **system boundaries** — the points where your application receives data it doesn't control. Parse once at the boundary, then pass typed data inward. Domain logic should never see `unknown`.

## Express / Fastify — Route Handler vs Middleware

### In the Route Handler (Recommended for Most Cases)

```typescript
const CreateUserSchema = z.object({ name: z.string().min(1), email: z.email() })
type CreateUser = z.infer<typeof CreateUserSchema>

async function createUser(input: CreateUser) {
  return { id: crypto.randomUUID(), ...input }
}

app.post("/api/users", async (req, res) => {
  const result = CreateUserSchema.safeParse(req.body)
  if (!result.success) {
    return res.status(400).json({
      errors: z.flattenError(result.error).fieldErrors,
    })
  }
  const user = await createUser(result.data)
  res.status(201).json(user)
})
```

### As Middleware (For Shared Validation Logic)

```typescript
import type * as express from "express"

function validate<T extends z.ZodType>(schema: T) {
  return (req: express.Request, res: express.Response, next: express.NextFunction) => {
    const result = schema.safeParse(req.body)
    if (!result.success) {
      return res.status(400).json({
        errors: z.flattenError(result.error).fieldErrors,
      })
    }
    req.body = result.data // typed from here on
    next()
  }
}

app.post("/api/users", validate(CreateUserSchema), async (req, res) => {
  // req.body is validated, but Express still types it as any
  const user = await createUser(req.body)
  res.status(201).json(user)
})
```

### When to Use Each

| Approach | Use When |
|----------|----------|
| Route handler | Schema is specific to one route, custom error responses needed |
| Middleware | Same schema/error format across many routes; the handler loses the inferred type |

## tRPC — `.input()` Parsing

tRPC handles boundary parsing for you via `.input()`:

```typescript
import { initTRPC } from "@trpc/server"

const t = initTRPC.create()
const router = t.router
const publicProcedure = t.procedure

async function getUser(id: string) {
  return { id, name: "Ada", email: "ada@example.com" }
}

export const userRouter = router({
  create: publicProcedure
    .input(CreateUserSchema) // tRPC parses the input with this schema
    .mutation(async ({ input }) => {
      // input is fully typed — z.infer<typeof CreateUserSchema>
      return createUser(input)
    }),

  getById: publicProcedure
    .input(z.object({ id: z.string() }))
    .query(async ({ input }) => {
      return getUser(input.id)
    }),
})
```

You don't call `safeParse()` yourself. tRPC accepts any Standard Schema, including Zod 4 schemas, and answers invalid input with a `BAD_REQUEST` error.

## Next.js Server Actions

```typescript
"use server"
import { revalidatePath } from "next/cache"

const CreatePostSchema = z.object({
  title: z.string().min(1),
  body: z.string().min(10),
})

export async function createPost(formData: FormData) {
  // Parse at the top of the action
  const result = CreatePostSchema.safeParse({
    title: formData.get("title"),
    body: formData.get("body"),
  })

  if (!result.success) {
    return { errors: z.flattenError(result.error).fieldErrors }
  }

  // Typed from here on
  await db.posts.create({ data: result.data })
  revalidatePath("/posts")
}
```

A Server Action is an endpoint that anyone can POST to. Check authentication and authorization inside it: a valid shape is not permission. Next.js decodes the request before the action runs, so a schema cannot protect against a flaw in that step; keep `next` and React patched.

### Next.js Route Handlers

```typescript
export async function POST(request: Request) {
  // request.json() rejects a body that is not JSON; catch it and answer 400 in production code
  const body = await request.json()
  const result = CreateUserSchema.safeParse(body)

  if (!result.success) {
    return Response.json(
      { errors: z.flattenError(result.error).fieldErrors },
      { status: 400 }
    )
  }

  const user = await createUser(result.data)
  return Response.json(user, { status: 201 })
}
```

## React Hook Form — zodResolver

The form library handles the boundary:

```tsx
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"

const ProfileSchema = z.object({
  name: z.string().min(1),
  bio: z.string().max(500).optional(),
})

type ProfileForm = z.infer<typeof ProfileSchema>

declare function updateProfile(profile: ProfileForm): Promise<void>

function ProfileEditor() {
  const { register, handleSubmit, formState: { errors } } = useForm<ProfileForm>({
    resolver: zodResolver(ProfileSchema),
  })

  const onSubmit = (data: ProfileForm) => {
    // validated for the user's benefit only; the server must parse it again
    updateProfile(data)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("name")} />
      {errors.name && <span>{errors.name.message}</span>}
    </form>
  )
}
```

## Environment Variables — Startup Parsing

Parse env vars once at application startup. Fail fast if the environment is misconfigured.

### Manual Approach

```typescript
// config/env.ts — parsed at import time
const EnvSchema = z.object({
  DATABASE_URL: z.url(),
  API_KEY: z.string().min(1),
  PORT: z.coerce.number().pipe(z.int().min(1).max(65535)).default(3000),
  NODE_ENV: z.enum(["development", "production", "test"]).default("production"), // fail closed: a missing value must not turn on debug output
})

export const env = EnvSchema.parse(process.env)
// App crashes at startup if env is invalid — this is intentional
```

### With t3-env

```typescript
import { createEnv } from "@t3-oss/env-nextjs"

export const env = createEnv({
  server: {
    DATABASE_URL: z.url(),
    API_KEY: z.string().min(1),
  },
  client: {
    NEXT_PUBLIC_APP_URL: z.url(),
  },
  runtimeEnv: {
    DATABASE_URL: process.env.DATABASE_URL,
    API_KEY: process.env.API_KEY,
    NEXT_PUBLIC_APP_URL: process.env.NEXT_PUBLIC_APP_URL,
  },
})
```

## External API Responses

Always validate data coming from external services — their schemas can change without warning.

```typescript
class ExternalServiceError extends Error {}

const WeatherResponse = z.object({
  temperature: z.number(),
  humidity: z.number().min(0).max(100),
  conditions: z.string(),
})

async function getWeather(city: string) {
  const res = await fetch(`https://api.weather.example/v1/${encodeURIComponent(city)}`)
  const json = await res.json()

  // Parse at the boundary — don't trust external data
  const result = WeatherResponse.safeParse(json)
  if (!result.success) {
    logger.warn("weather_api_schema_mismatch", {
      schema: "WeatherResponse",
      fieldErrors: z.flattenError(result.error).fieldErrors,
    })
    throw new ExternalServiceError("Weather API returned unexpected shape")
  }

  return result.data // typed Weather
}
```

## Database Layer

Parse DB results when the schema might drift from the actual DB shape (e.g., after migrations, with untyped ORMs, or with raw SQL).

```typescript
const UserRow = z.object({
  id: z.string(),
  name: z.string(),
  email: z.string(),
  // node-postgres returns a Date for timestamp columns; a NULL column fails here instead of
  // turning into a date. A driver that returns text needs z.iso.datetime({ offset: true }).
  created_at: z.date(),
})

// The client resolves to a result object; parse the part you read, not the whole result as one row.
const UserQueryResult = z.object({ rows: z.array(UserRow) })

async function getUserById(id: string) {
  // Validate if using raw SQL or untyped ORM
  const { rows } = UserQueryResult.parse(await db.query("SELECT * FROM users WHERE id = $1", [id]))
  return rows[0] ?? null
}
```

Avoid `z.coerce.date()` on database rows: it runs `new Date(value)`, so a `NULL` column becomes 1970-01-01 and passes.

If you use a fully typed ORM like Prisma or Drizzle that generates types from your schema, additional Zod parsing of DB results is usually unnecessary.

## Summary: Boundary Layer Checklist

| Boundary | Who Parses | Schema Location |
|----------|------------|-----------------|
| Express/Fastify route | Your middleware or handler | `api/[resource]/schemas.ts` |
| tRPC procedure | tRPC via `.input()` | Inline or co-located |
| Next.js Server Action | Top of action function | Co-located with action |
| React Hook Form | zodResolver | `features/[name]/form-schema.ts` |
| Env vars | Startup (parse, not safeParse) | `config/env.ts` |
| External API response | After fetch, before use | Co-located with API client |
| Database results | After query (if untyped) | Co-located with data access |
| Message queue | Top of consumer handler | Co-located with consumer |
