# Module: email-resend

Active when `scope.email` is `"resend"` or `"both"`.

## Deps

```bash
pnpm add resend @react-email/components
pnpm add -D react-email
```

## Env vars

```
RESEND_API_KEY=re_...
RESEND_FROM_EMAIL=hello@yourdomain.com
```

## Files

### `src/lib/resend.ts`

```ts
import { Resend } from "resend";
import { env } from "@/lib/env";
export const resend = new Resend(env.RESEND_API_KEY);
```

### `src/emails/welcome.tsx`

React Email template:

```tsx
import { Html, Head, Body, Container, Heading, Text } from "@react-email/components";

export default function Welcome({ name }: { name: string }) {
  return (
    <Html>
      <Head />
      <Body>
        <Container>
          <Heading>Welcome, {name}</Heading>
          <Text>Thanks for joining.</Text>
        </Container>
      </Body>
    </Html>
  );
}
```

### `src/lib/email.ts`

Helper `sendEmail({ to, subject, react })` that wraps Resend and
returns `{ id }` or throws with context.

## Cross-integrations

- **Waitlist/contact forms**: call `resend.contacts.create` with
  `audienceId`.
- **If `billing`**: transactional emails (subscription activated,
  payment failed).

## Docs

- https://resend.com/docs/send-with-nextjs
- https://react.email
