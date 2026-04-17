# Module: forms-contact

Active when `scope.forms` includes `"contact"`.

## Deps

```bash
pnpm add zod
```

(If you want shadcn/ui form primitives:
`pnpm add react-hook-form @hookform/resolvers`.)

## Files

### `src/app/(marketing)/contact/page.tsx`

Form with:

- `name` (string, min 2)
- `email` (email)
- `message` (string, min 10, max 2000)
- Hidden honeypot field (`website` empty) to block bots

### `src/app/(marketing)/contact/actions.ts`

Server Action `submitContact(formData)`:

1. Validate with Zod.
2. If `rateLimit` is active: check IP before processing.
3. Save to DB (if `db` active) — `contact_messages` table.
4. Send email (if `email` active):
   - `resend` → send to `CONTACT_EMAIL_TO` (owner)
   - `mailerlite` → optional, also create a lead
5. Return `{ ok: true }` or `{ error: "..." }`.

## Env vars

```
CONTACT_EMAIL_TO=owner@domain.com
CONTACT_EMAIL_FROM=no-reply@domain.com
```

## Cross-integrations

- **Requires `email != none`** to send the notification.
- **If `rateLimit` is active**: wrap the action with
  `5 submits / hour / IP`.
