# Module: usage-tracking

Active when `scope.ai.usageTracking == true`.

**Requires** `auth != "none"` and `db != "none"`.

## Schema

Add an `ai_usage` table:

### Drizzle (`src/lib/db/schema.ts`)

```ts
import { pgTable, uuid, text, integer, timestamp, index } from "drizzle-orm/pg-core";

export const aiUsage = pgTable(
  "ai_usage",
  {
    id: uuid("id").primaryKey().defaultRandom(),
    userId: text("user_id").notNull(),
    model: text("model").notNull(),
    inputTokens: integer("input_tokens").notNull(),
    outputTokens: integer("output_tokens").notNull(),
    cacheReadTokens: integer("cache_read_tokens").default(0).notNull(),
    cacheCreationTokens: integer("cache_creation_tokens").default(0).notNull(),
    costUsd: integer("cost_usd_millicents").notNull(),   // 1/1000 of a cent
    createdAt: timestamp("created_at").defaultNow().notNull(),
  },
  (t) => ({ userIdx: index("ai_usage_user_idx").on(t.userId, t.createdAt) }),
);
```

### Supabase SQL

```sql
create table ai_usage (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references auth.users(id) not null,
  model text not null,
  input_tokens int not null,
  output_tokens int not null,
  cache_read_tokens int default 0 not null,
  cache_creation_tokens int default 0 not null,
  cost_usd_millicents int not null,
  created_at timestamptz default now() not null
);
create index ai_usage_user_idx on ai_usage(user_id, created_at desc);
```

## Files

### `src/lib/usage.ts`

```ts
const PRICING = {
  "claude-opus-4-7":       { input: 15,  output: 75  },
  "claude-sonnet-4-6":     { input: 3,   output: 15  },
  "claude-haiku-4-5-20251001": { input: 1, output: 5 },
} as const;  // USD per 1M tokens

export function costMillicents(model: keyof typeof PRICING, inTok: number, outTok: number) {
  const p = PRICING[model];
  return Math.ceil(((inTok * p.input) + (outTok * p.output)) / 1000 * 100);
}

export async function trackUsage({ userId, model, usage }) {
  await db.insert(aiUsage).values({
    userId,
    model,
    inputTokens: usage.input_tokens,
    outputTokens: usage.output_tokens,
    cacheReadTokens: usage.cache_read_input_tokens ?? 0,
    cacheCreationTokens: usage.cache_creation_input_tokens ?? 0,
    costUsd: costMillicents(model, usage.input_tokens, usage.output_tokens),
  });
}
```

### Usage in `/api/chat/route.ts`

After the response, read `usage` from the final stream event and call
`trackUsage`.

## Quotas (optional but recommended)

Before processing a request:

```ts
const monthly = await getMonthlyUsage(userId);
const plan = await getUserPlan(userId);
if (monthly.tokens >= plan.tokenLimit) {
  return Response.json({ error: "quota exceeded" }, { status: 429 });
}
```

## Cross-integrations

- **Billing**: plans define `tokenLimit`. On overage → upgrade CTA.
- **Admin**: view top consumers and cost breakdown by model.
