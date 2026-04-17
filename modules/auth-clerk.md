# Module: auth-clerk

Active when `scope.auth == "clerk"`.

## Deps

```bash
pnpm add @clerk/nextjs
```

## Env vars

```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard
```

In `src/lib/env.ts`:

- Server: `CLERK_SECRET_KEY` (string, min 10)
- Client: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` (string, min 10)

## Files

### `src/middleware.ts`

```ts
import { clerkMiddleware, createRouteMatcher } from "@clerk/nextjs/server";

const isProtectedRoute = createRouteMatcher(["/dashboard(.*)"]);

export default clerkMiddleware(async (auth, req) => {
  if (isProtectedRoute(req)) await auth.protect();
});

export const config = {
  matcher: [
    "/((?!_next|[^?]*\\.(?:html?|css|js|jpg|png|svg|ico|webp)).*)",
    "/(api|trpc)(.*)",
  ],
};
```

### `src/app/layout.tsx`

Wrap with `<ClerkProvider>`.

### `src/app/sign-in/[[...sign-in]]/page.tsx`

```tsx
import { SignIn } from "@clerk/nextjs";
export default function Page() {
  return <SignIn />;
}
```

### `src/app/sign-up/[[...sign-up]]/page.tsx`

```tsx
import { SignUp } from "@clerk/nextjs";
export default function Page() {
  return <SignUp />;
}
```

### `src/app/(app)/dashboard/layout.tsx`

Use `auth()` from `@clerk/nextjs/server` to read `userId`.

## Cross-integrations

- **If `db` is active**: create a webhook at `/api/webhooks/clerk` to
  sync `user.created` / `user.updated` / `user.deleted` to the `users`
  table. Extra env: `CLERK_WEBHOOK_SECRET`.
- **If `teams` is active**: enable Clerk Organizations and expose
  `orgId` via middleware.

## Docs

- https://clerk.com/docs/quickstarts/nextjs
