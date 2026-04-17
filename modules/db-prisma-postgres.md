# Module: db-prisma-postgres

Active when `scope.db == "prisma-postgres"`.

## Deps

```bash
pnpm add @prisma/client
pnpm add -D prisma
```

## Env vars

```
DATABASE_URL=postgresql://...
```

## Files

### `prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  createdAt DateTime @default(now())
}
```

### `src/lib/db.ts`

```ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };
export const db = globalForPrisma.prisma ?? new PrismaClient();
if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = db;
```

## Scripts

```json
{
  "db:migrate": "prisma migrate dev",
  "db:push": "prisma db push",
  "db:studio": "prisma studio",
  "postinstall": "prisma generate"
}
```

## Cross-integrations

- **If `auth == "clerk"`**: add `clerkId String @unique` to the `User`
  model.
- **If `billing == "stripe"`**: add `stripeCustomerId String? @unique`
  + a `Subscription` model.
- **If `usage-tracking`**: add an `AiUsage` model.

## Docs

- https://www.prisma.io/docs/getting-started
