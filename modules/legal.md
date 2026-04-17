# Module: legal

Active when `scope.legal == true`.

## Files

### `src/app/(marketing)/privacy/page.tsx`

Privacy policy. Template with placeholders:

- `[COMPANY_NAME]`
- `[CONTACT_EMAIL]`
- `[JURISDICTION]` (e.g. United States, EU)
- List of third parties based on active modules:
  - Clerk / Supabase (auth)
  - Stripe (payments)
  - Resend / MailerLite (email)
  - Sentry (error tracking)
  - PostHog / Plausible (analytics)
  - Anthropic (AI, if applicable)

### `src/app/(marketing)/terms/page.tsx`

Terms of Service. Template with:

- Acceptance
- Permitted / prohibited use
- Subscriptions and refunds (if billing active)
- Limitation of liability
- Governing law

### `src/components/cookies-banner.tsx`

Banner with 3 buttons: "Accept all" / "Reject" / "Preferences". Saves
consent to a `cookie_consent` cookie. Controls whether analytics loads.

### `src/lib/consent.ts`

Helper to read/write consent + a `useConsent()` hook.

## Cross-integrations

- **Analytics**: don't load PostHog until `consent.analytics == true`.
- **Plausible**: can be skipped (no cookies) — mention it in the banner.
- **SEO**: add `/privacy` and `/terms` to the sitemap.

## Legal note

Templates are **starting points**. Tell the user:

> Have a lawyer review before going to production. This template is
> not legal advice.
