# Module: teams

Active when `scope.teams == true`.

## With Clerk (recommended)

Enable **Organizations** in the Clerk dashboard.

### Files

- `src/middleware.ts`: add `orgId` to the context.
- `src/app/(app)/dashboard/layout.tsx`: read `orgId` with `auth()`.
- `src/components/org-switcher.tsx`: use `<OrganizationSwitcher />`.
- `src/app/(app)/teams/page.tsx`: basic management (invites, roles).

Every DB query filters by `orgId`.

## With Supabase Auth

Custom implementation:

### Schema

```sql
create table organizations (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  slug text unique not null,
  created_at timestamptz default now()
);

create table organization_members (
  org_id uuid references organizations(id) on delete cascade,
  user_id uuid references auth.users(id) on delete cascade,
  role text check (role in ('owner','admin','member')),
  primary key (org_id, user_id)
);

create table organization_invites (
  id uuid primary key default gen_random_uuid(),
  org_id uuid references organizations(id),
  email text not null,
  role text not null,
  token text unique not null,
  expires_at timestamptz not null
);
```

### RLS

Every query to app tables uses
`where org_id = current_setting('app.org_id')::uuid`.

## Cross-integrations

- **Billing**: subscriptions attach to `orgId`, not `userId`.
- **Routes**: add `/org/[slug]/...` or header-based switching.

## Warning

If `auth != clerk`, implementation cost goes up significantly. The
agent should warn before generating.
