# Module: error-tracking

Active when `scope.errorTracking == true`. Defaults to Sentry.

## Deps

```bash
pnpm add @sentry/nextjs
```

## Env vars

```
NEXT_PUBLIC_SENTRY_DSN=
SENTRY_AUTH_TOKEN=           # build-time only, for sourcemaps
SENTRY_ORG=
SENTRY_PROJECT=
```

## Setup

Run the official wizard (creates files):

```bash
pnpm dlx @sentry/wizard@latest -i nextjs
```

Confirm these are generated:

- `sentry.client.config.ts`
- `sentry.server.config.ts`
- `sentry.edge.config.ts`
- `instrumentation.ts`
- `next.config.ts` updates (`withSentryConfig`)

## Files

### `src/lib/log.ts`

Uniform helper:

```ts
import * as Sentry from "@sentry/nextjs";

export function logError(err: unknown, ctx?: Record<string, unknown>) {
  console.error(err, ctx);
  Sentry.captureException(err, { extra: ctx });
}
```

## Cross-integrations

- **Everywhere**: wrap catches in Server Actions / API routes with
  `logError`.
- **AI module**: capture errors from `anthropic.messages.create` with
  context (model, userId).

## Docs

- https://docs.sentry.io/platforms/javascript/guides/nextjs/
