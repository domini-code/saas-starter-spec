# Module: rate-limit

Active when `scope.rateLimit == true`.

## Deps

```bash
pnpm add @upstash/ratelimit @upstash/redis
```

## Env vars

```
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
```

## Files

### `src/lib/rate-limit.ts`

```ts
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";

export const redis = Redis.fromEnv();

export const authLimiter = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(5, "15 m"),
  analytics: true,
  prefix: "rl:auth",
});

export const formLimiter = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(3, "1 h"),
  analytics: true,
  prefix: "rl:form",
});

export const apiLimiter = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(60, "1 m"),
  prefix: "rl:api",
});
```

### Usage in Server Actions / API routes

```ts
import { headers } from "next/headers";
import { formLimiter } from "@/lib/rate-limit";

const ip = (await headers()).get("x-forwarded-for") ?? "unknown";
const { success } = await formLimiter.limit(ip);
if (!success) return { error: "Too many requests" };
```

## Cross-integrations

- **Forms**: wrap contact/waitlist actions.
- **Public API routes**: `apiLimiter`.
- **Auth sign-in**: `authLimiter` to prevent brute force.

## Docs

- https://upstash.com/docs/oss/sdks/ts/ratelimit/overview
