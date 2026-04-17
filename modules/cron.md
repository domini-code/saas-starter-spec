# Module: cron

Active when `scope.cron == true`. Uses Vercel Cron (free up to 2 jobs
on the Hobby plan).

## Files

### `vercel.json`

```json
{
  "crons": [
    { "path": "/api/cron/cleanup", "schedule": "0 3 * * *" },
    { "path": "/api/cron/digest", "schedule": "0 9 * * 1" }
  ]
}
```

### `src/app/api/cron/cleanup/route.ts`

```ts
import { NextResponse } from "next/server";
import { env } from "@/lib/env";

export async function GET(req: Request) {
  const auth = req.headers.get("authorization");
  if (auth !== `Bearer ${env.CRON_SECRET}`) {
    return new NextResponse("Unauthorized", { status: 401 });
  }

  // cleanup logic
  return NextResponse.json({ ok: true });
}
```

## Env vars

```
CRON_SECRET=                 # generate with: openssl rand -hex 32
```

Vercel automatically injects this header in cron jobs when configured
in `vercel.json` + the `CRON_SECRET` env var.

## Note

- Hobby plan: max 2 crons, once per day minimum.
- Pro plan: unlimited.
- Alternative: Upstash QStash for more flexible schedules.

## Docs

- https://vercel.com/docs/cron-jobs
