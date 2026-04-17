# Module: email-mailerlite

Active when `scope.email` is `"mailerlite"` or `"both"`.

## Deps

```bash
pnpm add @mailerlite/mailerlite-nodejs
```

## Env vars

```
MAILERLITE_API_KEY=
MAILERLITE_WAITLIST_GROUP_ID=
MAILERLITE_CUSTOMERS_GROUP_ID=
```

## Files

### `src/lib/mailerlite.ts`

```ts
import MailerLite from "@mailerlite/mailerlite-nodejs";
import { env } from "@/lib/env";
export const mailerlite = new MailerLite({ api_key: env.MAILERLITE_API_KEY });
```

### `src/lib/newsletter.ts`

Helpers:

- `addSubscriber(email, groupId, fields?)` — upsert subscriber into a
  group
- `removeSubscriber(email, groupId)` — unsubscribe

## Cross-integrations

- **Waitlist**: use `MAILERLITE_WAITLIST_GROUP_ID`.
- **Billing**: on `checkout.session.completed` → move user to
  `MAILERLITE_CUSTOMERS_GROUP_ID`.

## Note

MailerLite is better for **nurturing and marketing campaigns**. Resend
is better for **transactional**. If `scope.email == "both"`: use
Resend for txn and MailerLite for marketing.

## Docs

- https://developers.mailerlite.com/
