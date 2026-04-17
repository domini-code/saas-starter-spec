# Module: feature-flags

Active when `scope.featureFlags == true`. Uses PostHog.

**Requires** `analytics == "posthog"`.

## Deps

Already installed via `analytics-posthog`.

## Files

### `src/lib/flags.ts`

```ts
import { cookies, headers } from "next/headers";
import { PostHog } from "posthog-node";
import { env } from "@/lib/env";

async function getDistinctId(): Promise<string> {
  const cookieStore = await cookies();
  const id = cookieStore.get("ph_distinct_id")?.value;
  if (id) return id;
  // fallback: IP hash
  return (await headers()).get("x-forwarded-for") ?? "anon";
}

export async function flag(key: string): Promise<boolean> {
  const client = new PostHog(env.NEXT_PUBLIC_POSTHOG_KEY, {
    host: env.NEXT_PUBLIC_POSTHOG_HOST,
  });
  const id = await getDistinctId();
  const result = await client.isFeatureEnabled(key, id);
  await client.shutdown();
  return !!result;
}
```

### Usage in Server Components

```tsx
import { flag } from "@/lib/flags";

export default async function Page() {
  const newDashboard = await flag("new-dashboard");
  return newDashboard ? <NewDashboard /> : <OldDashboard />;
}
```

## Cross-integrations

- **Analytics PostHog**: reuses the same key.
- **Auth**: pass `userId` as `distinctId` for consistency.

## Docs

- https://posthog.com/docs/feature-flags
