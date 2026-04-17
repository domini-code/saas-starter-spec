# Module: db-neon-drizzle

Active when `scope.db == "neon-drizzle"`.

## Deps

```bash
pnpm add drizzle-orm @neondatabase/serverless
pnpm add -D drizzle-kit
```

## Env vars

```
DATABASE_URL=postgresql://...   # Neon pooled connection
```

In `src/lib/env.ts`: `DATABASE_URL` (string, url).

## Files

### `src/lib/db/index.ts`

```ts
import { neon } from "@neondatabase/serverless";
import { drizzle } from "drizzle-orm/neon-http";
import { env } from "@/lib/env";
import * as schema from "./schema";

const sql = neon(env.DATABASE_URL);
export const db = drizzle(sql, { schema });
```

### `src/lib/db/schema.ts`

```ts
import { pgTable, text, timestamp, uuid } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: uuid("id").primaryKey().defaultRandom(),
  email: text("email").notNull().unique(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});
```

### `drizzle.config.ts` at the project root

```ts
import type { Config } from "drizzle-kit";
export default {
  schema: "./src/lib/db/schema.ts",
  out: "./drizzle",
  dialect: "postgresql",
  dbCredentials: { url: process.env.DATABASE_URL! },
} satisfies Config;
```

## Scripts

```json
{
  "db:generate": "drizzle-kit generate",
  "db:migrate": "drizzle-kit migrate",
  "db:studio": "drizzle-kit studio"
}
```

## Cross-integrations

- **If `auth == "clerk"`**: webhook sync adds `clerkId` to `users`.
- **If `billing == "stripe"`**: `stripeCustomerId`,
  `stripeSubscriptionId` columns on `users` + a `subscriptions` table.
- **If `usage-tracking`**: `aiUsage(userId, model, inputTokens, outputTokens, createdAt)` table.

## Docs

- https://orm.drizzle.team/docs/get-started/neon-new
