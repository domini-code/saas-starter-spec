# Module: billing-stripe

Active when `scope.billing == "stripe"`.

## Deps

```bash
pnpm add stripe @stripe/stripe-js
```

## Env vars

```
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_PRICE_ID_PRO=price_...
```

## Files

### `src/lib/stripe.ts`

```ts
import Stripe from "stripe";
import { env } from "@/lib/env";
export const stripe = new Stripe(env.STRIPE_SECRET_KEY, {
  apiVersion: "2024-11-20.acacia",
});
```

### `src/app/(marketing)/pricing/page.tsx`

Pricing table with 2–3 tiers. "Subscribe" button → Server Action that
creates a Checkout Session and redirects.

### `src/app/api/stripe/checkout/route.ts`

Creates a Checkout Session. Requires `userId` from the active auth
system. Sets `client_reference_id` with `userId`.

### `src/app/api/stripe/webhook/route.ts`

Validates the signature with `stripe.webhooks.constructEvent`. Handles
at least:

- `checkout.session.completed` → create/update subscription in DB
- `customer.subscription.updated` → update status
- `customer.subscription.deleted` → mark as cancelled
- `invoice.payment_failed` → optional, email the user

Return `200` only after processing. Idempotency: check `event.id`
against a `stripe_events` table before processing.

### `src/app/(app)/dashboard/billing/page.tsx`

Shows the current subscription + "Manage" button → Customer Portal.

### `src/app/api/stripe/portal/route.ts`

Redirects to Stripe Customer Portal.

## Cross-integrations

- **Requires `db` active** to persist subscriptions. If `db=none`,
  force enabling one.
- **Requires `auth` active** (or explicit confirmation for anonymous
  checkout).

## Docs

- https://docs.stripe.com/payments/checkout
- https://docs.stripe.com/billing/subscriptions/webhooks
