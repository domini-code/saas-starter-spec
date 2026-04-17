# Module: analytics-plausible

Active when `scope.analytics == "plausible"`.

Privacy-friendly, cookieless, lightweight.

## Deps

```bash
pnpm add next-plausible
```

## Env vars

```
NEXT_PUBLIC_PLAUSIBLE_DOMAIN=yourdomain.com
```

## Files

### `src/app/layout.tsx`

```tsx
import PlausibleProvider from "next-plausible";

export default function RootLayout({ children }) {
  return (
    <html>
      <head>
        <PlausibleProvider domain={process.env.NEXT_PUBLIC_PLAUSIBLE_DOMAIN!} />
      </head>
      <body>{children}</body>
    </html>
  );
}
```

### Custom events

```tsx
import { usePlausible } from "next-plausible";
const plausible = usePlausible();
plausible("signup", { props: { plan: "pro" } });
```

## Trade-offs

- ✅ GDPR-compliant with no cookie banner
- ✅ Lightweight (~1KB)
- ❌ Less powerful than PostHog (no feature flags, no session replay)

## Docs

- https://plausible.io/docs/integration-guides
- https://github.com/4lejandrito/next-plausible
