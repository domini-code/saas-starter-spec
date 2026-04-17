# SPEC — SaaS Core

Every project generated with this repo includes what's described here,
regardless of which modules the user picks.

## Spec / project separation

Spec files (this `SPEC.md`, `AGENT.md`, `modules/`, `tests/`) live at
the workspace root. The generated Next.js project lives in a
**subfolder named after the project** (e.g. `invoicer/`, `mail-flow/`),
which the user chooses in question 0 of the interview and is saved in
`scope.projectName`. The agent **never** writes outside that subfolder.

All paths shown below are relative to `<projectName>/`.

## Base stack (non-negotiable)

- **Next.js** 16 — App Router, React 19, Server Components by default
- **TypeScript** strict (`"strict": true`, `"noUncheckedIndexedAccess": true`)
- **Tailwind CSS** v4
- **Biome** — lint + format (replaces ESLint + Prettier)
- **pnpm** — package manager
- **Node 20+**
- **Deploy target**: Vercel

## Minimum structure

```
src/
  app/
    layout.tsx
    page.tsx                       — Landing (Hero + CTA)
    api/
      health/route.ts              — GET /api/health → { status: "ok" }
    (marketing)/                   — public routes
      pricing/page.tsx             — only if Stripe active
      terms/page.tsx               — only if legal active
      privacy/page.tsx             — only if legal active
    (app)/
      dashboard/
        layout.tsx                 — protected if auth active
        page.tsx
  lib/
    env.ts                         — validated with @t3-oss/env-nextjs + zod
    utils.ts                       — helpers (cn, etc.)
  components/
    ui/                            — shadcn/ui base (button, input, etc.)
middleware.ts                      — only if auth active
.env.example                       — consolidates env vars of active modules
CLAUDE.md                          — project context
README.md                          — setup + scripts + active modules
biome.json
next.config.ts
tsconfig.json
package.json
```

## Always-on modules (opt-out)

These modules are always applied unless the user explicitly opts out
during the interview:

- `seo` — metadata, sitemap, robots, dynamic OG
- `legal` — privacy, terms, cookies banner
- `error-tracking` — Sentry
- `rate-limit` — Upstash Redis (only if `auth` or `forms` active)

## Cross-cutting rules

1. **Env vars**: all go through `src/lib/env.ts`. Never use
   `process.env` directly in application code.
2. **Server Actions**: validate input with Zod. Failure returns a typed
   `{ error }`, never `throw`.
3. **DB writes**: if more than one in a single action, wrap in a
   transaction.
4. **API routes**: respond with JSON shaped as `{ data }` or `{ error }`.
   Use correct status codes (400/401/403/404/422/500).
5. **Auth**: if active, `/dashboard/*` redirects to sign-in when
   unauthenticated (middleware or layout guard).
6. **Logs**: on server, use `console.error` with context; if Sentry is
   active, wrap with `captureException`.

## Mandatory `package.json` scripts

```json
{
  "dev": "next dev --turbo",
  "build": "next build",
  "start": "next start",
  "lint": "biome check .",
  "lint:fix": "biome check --write .",
  "format": "biome format --write .",
  "typecheck": "tsc --noEmit",
  "test": "vitest run"
}
```

## Generated documentation files

### Project `README.md`

- Stack
- Active modules (with links)
- How to run locally
- Environment variables (copy from `.env.example`)
- npm scripts
- How to deploy to Vercel

### Project `CLAUDE.md`

- Stack + conventions
- Active modules and their key files
- Server Actions pattern
- Zod validation pattern
- Where each thing lives (auth, db, billing, email)

## Base tests

See `tests/core.yaml`. Must pass in every project regardless of modules.
