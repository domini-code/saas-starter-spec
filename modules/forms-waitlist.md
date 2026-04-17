# Module: forms-waitlist

Active when `scope.forms` includes `"waitlist"`.

## Deps

```bash
pnpm add zod
```

## Files

### `src/app/(marketing)/waitlist/page.tsx`

Focused landing with:

- Headline + subcopy
- Email input + "Join" button
- Social proof / counter (optional)
- Honeypot anti-bot

### `src/components/waitlist-form.tsx`

Client component with a Server Action. States:
`idle | submitting | success | error`.

### `src/app/(marketing)/waitlist/actions.ts`

Server Action `joinWaitlist(formData)`:

1. Validate `email` with Zod.
2. If `rateLimit` is active: `3 submits / hour / IP`.
3. Save to DB (if active) — `waitlist(email, created_at, source)` table.
4. Subscribe via the email provider:
   - `resend` → create contact in audience `AUDIENCE_WAITLIST_ID`
   - `mailerlite` → add to group `MAILERLITE_WAITLIST_GROUP_ID`
5. Send a welcome email (optional).
6. Return `{ ok: true }`.

## Env vars

```
# if resend active
RESEND_AUDIENCE_WAITLIST_ID=
# if mailerlite active
MAILERLITE_WAITLIST_GROUP_ID=
```

## Cross-integrations

- **Requires `email != none`** (if the goal is to capture leads).
- **If `rateLimit` is active**: `3 / hour / IP`.
