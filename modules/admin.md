# Module: admin

Active when `scope.admin == true`. `/admin` panel protected for owners.

## Files

### `src/app/(app)/admin/layout.tsx`

```tsx
import { redirect } from "next/navigation";
import { getCurrentUser } from "@/lib/auth";  // helper from the active auth module

export default async function AdminLayout({ children }) {
  const user = await getCurrentUser();
  if (!user || user.role !== "admin") redirect("/dashboard");
  return <div className="p-8">{children}</div>;
}
```

### `src/app/(app)/admin/page.tsx`

Dashboard with KPIs:

- Total users / new in last 7 days
- MRR / active subscriptions (if `billing` active)
- Tokens consumed last 7 days (if `usage-tracking` active)
- Last 10 signups / payments

### `src/app/(app)/admin/users/page.tsx`

Paginated user list. Actions: view detail, ban, refund (if billing).

### `src/app/(app)/admin/users/[id]/page.tsx`

Detail: info, subs, usage, recent events.

## Schema (if `db` active)

Add a `role text default 'user'` column to the `users` table. Values:
`'user' | 'admin'`.

## Seeding the first admin

In the project `README.md`:

> After the first signup, manually run:
> ```sql
> update users set role='admin' where email='you@domain.com';
> ```

## Cross-integrations

- **Billing**: show metrics and allow refunds via Stripe.
- **Usage tracking**: show top consumers.
- **Error tracking**: link to the Sentry dashboard.
