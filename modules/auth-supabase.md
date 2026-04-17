# Module: auth-supabase

Active when `scope.auth == "supabase"`.

## Deps

```bash
pnpm add @supabase/supabase-js @supabase/ssr
```

## Env vars

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=     # server-only, for admin operations
```

In `src/lib/env.ts`:

- Server: `SUPABASE_SERVICE_ROLE_KEY` (optional if admin ops not used)
- Client: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`

## Files

### `src/lib/supabase/server.ts`

Server-side client with `createServerClient` + cookies.

### `src/lib/supabase/client.ts`

Browser-side client with `createBrowserClient`.

### `src/middleware.ts`

Use `@supabase/ssr`'s `updateSession` to refresh cookies and redirect
to `/sign-in` when there's no session on `/dashboard/*` routes.

### `src/app/sign-in/page.tsx` and `src/app/sign-up/page.tsx`

Forms using Server Actions:

- `signInWithPassword(email, password)`
- `signUp(email, password)`
- Optional: `signInWithOAuth({ provider: 'google' })`

### `src/app/auth/callback/route.ts`

OAuth callback handler (exchange code → session).

### `src/app/(app)/dashboard/layout.tsx`

`const { data: { user } } = await supabase.auth.getUser();`
If no user → redirect `/sign-in`.

## Cross-integrations

- **If `db == "supabase"`**: uses the same Supabase project. Create a
  `profiles` table with `id uuid references auth.users(id)` + a
  `handle_new_user` trigger.
- **If `teams` is active**: warning — Supabase has no orgs
  out-of-the-box. Implement with RLS + an `organizations` table.

## Docs

- https://supabase.com/docs/guides/auth/server-side/nextjs
