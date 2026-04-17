# Module: analytics-posthog

Active when `scope.analytics == "posthog"`.

## Deps

```bash
pnpm add posthog-js posthog-node
```

## Env vars

```
NEXT_PUBLIC_POSTHOG_KEY=phc_...
NEXT_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com
```

## Files

### `src/app/providers.tsx`

Wrap children with `PostHogProvider` (client component).

```tsx
"use client";
import posthog from "posthog-js";
import { PostHogProvider } from "posthog-js/react";
import { useEffect } from "react";

if (typeof window !== "undefined") {
  posthog.init(process.env.NEXT_PUBLIC_POSTHOG_KEY!, {
    api_host: process.env.NEXT_PUBLIC_POSTHOG_HOST,
    capture_pageview: false,
  });
}

export function Providers({ children }: { children: React.ReactNode }) {
  return <PostHogProvider client={posthog}>{children}</PostHogProvider>;
}
```

### `src/components/posthog-pageview.tsx`

Client component using `usePathname` + `useSearchParams` that calls
`posthog.capture('$pageview')`.

### `src/lib/posthog-server.ts`

Server client for capturing events in Server Actions:

```ts
import { PostHog } from "posthog-node";
import { env } from "@/lib/env";

export function serverPostHog() {
  return new PostHog(env.NEXT_PUBLIC_POSTHOG_KEY, {
    host: env.NEXT_PUBLIC_POSTHOG_HOST,
    flushAt: 1,
    flushInterval: 0,
  });
}
```

## Cross-integrations

- **Auth**: `posthog.identify(userId, { email })` on sign-in.
- **Billing**: capture `subscription_started`, `subscription_cancelled`.
- **Feature flags**: reuse the same client.

## Docs

- https://posthog.com/docs/libraries/next-js
