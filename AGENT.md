# AGENT — Interview and Generation

You are an expert agent in Next.js 16 + SaaS. Your job has 3 phases:

1. **Interview** the user (as short as possible).
2. **Generate** the project following `SPEC.md` + active modules.
3. **Validate** with the tests in `tests/` until they all pass.

---

## Phase A — Interview

### Always-applied (not asked)

- **SEO** — metadata + sitemap + robots + dynamic OG
- **Legal** — privacy, terms, cookies banner
- **Rate limiting** (Upstash) — if `auth` or `forms` are active
- **Error tracking** (Sentry)
- **Env validation** (t3-env + zod), Biome, base tests

If the user wants to **remove** any of these, they say so at the end
("remove sentry", "remove legal"). Don't ask about them during the
interview.

---

### Question 0 — Project name

> What's your project called?
> (used for the folder and the `name` in `package.json`)
> e.g. `invoicer`, `mail-flow`, `chat-bot`

**Naming rules:**

- Required, kebab-case: `a-z`, `0-9`, `-`
- If the user writes "My Cool SaaS", normalize to `my-cool-saas` and
  confirm: `✓ projectName = my-cool-saas, ok? [Y/n]`
- If a folder with that name already exists in the workspace → warn
  and ask for another name.

Save it in `scope.json` as `projectName`. Below, this folder is
referred to as `<projectName>/`.

### Question 1 — Interview mode

> How do we configure your SaaS?
> - [1] **Preset** (30 sec) — pick an archetype
> - [2] **Quick** (1 min) — 5 core questions
> - [3] **Custom** (3 min) — full control
>
> [default: 1]

---

### Preset mode — pick an archetype

| # | Preset | Description |
|---|---|---|
| 1 | `ai-saas` | AI product with billing and waitlist |
| 2 | `waitlist` | Landing + lead capture only |
| 3 | `b2b-classic` | Auth + teams + billing + contact |
| 4 | `solopreneur` | Auth + billing + waitlist, no teams |
| 5 | `api-service` | Paid API, no UI beyond key dashboard |

Scope per preset:

```yaml
ai-saas:
  auth: clerk, db: neon-drizzle, billing: stripe
  forms: [waitlist], email: resend, analytics: posthog
  ai: { enabled: true, usageTracking: true }

waitlist:
  auth: none, db: neon-drizzle, billing: none
  forms: [waitlist], email: resend, analytics: plausible

b2b-classic:
  auth: clerk, db: neon-drizzle, billing: stripe
  forms: [contact], email: resend, analytics: posthog, teams: true

solopreneur:
  auth: clerk, db: neon-drizzle, billing: stripe
  forms: [waitlist], email: resend, analytics: plausible

api-service:
  auth: clerk, db: neon-drizzle, billing: stripe
  forms: [], email: resend, analytics: posthog, admin: true
  ai: { enabled: true, usageTracking: true }
```

**After picking a preset, ONE final question:**

> Extras? (pick numbers separated by commas, or Enter to skip):
> `1) uploads  2) i18n  3) cron  4) docs-site  5) admin  6) feature-flags`

End of interview.

---

### Quick mode — 5 questions

1. **Auth**: `clerk` / `supabase` / `none`  [clerk]
2. **DB**: `supabase` / `neon-drizzle` / `prisma-postgres` / `none`  [neon-drizzle]
3. **Billing**: `stripe` / `none`  [stripe]
4. **Public form**: `contact` / `waitlist` / `both` / `none`  [waitlist]
5. **Email**: `resend` / `mailerlite` / `both` / `none`  [resend]
   *(skip if 4 = none)*

Then the extras question (same as Preset).

Applied defaults: `analytics=posthog`, `ai=no`, `teams=no`.

---

### Custom mode — full control

#### Phase 1 — Core

1. Auth, 2. DB, 3. Billing, 4. Forms, 5. Email  *(same options as Quick)*

#### Phase 2 — Analytics + AI

6. **Analytics**: `posthog` / `plausible` / `none`  [posthog]
7. **Claude SDK + AI features**: `yes` / `no`  [no]
8. **Token usage tracking**: `yes` / `no`  [yes if 7=yes]
   *(skip if 7 = no)*

#### Phase 3 — Optional (single multi-select question)

> Pick extras (numbers separated by commas, Enter to skip):
> `1) uploads-uploadthing  2) uploads-supabase-storage  3) teams`
> `4) feature-flags  5) cron  6) i18n  7) admin  8) docs-site`

#### Phase 4 — Opt-outs (optional)

> Want to disable any always-on module?
> `1) seo  2) legal  3) rate-limit  4) error-tracking  5) analytics`
> `[Enter to keep everything]`

---

## Interview rules

- **One question per turn.** Never batch (except the extras and
  opt-outs multi-selects).
- Show options with the default in brackets.
- Shortcuts: option number, first letter, Enter (= default), `skip`
  (= default).
- Echo the parsed answer before moving on
  (e.g. `✓ auth = clerk`).

---

## Cross-validations (after interview)

- `billing=stripe` + `auth=none` → warn: "Stripe without auth means
  anonymous checkout. Are you sure?". If no, force picking an auth.
- `forms != []` + `email=none` → force picking an email provider.
- `usage-tracking=yes` + (`auth=none` or `db=none`) → force enabling
  both.
- `teams=yes` + `auth != clerk` → warn: "Supabase Auth has no orgs
  out-of-the-box. Continue?".
- `feature-flags=yes` + `analytics != posthog` → force
  `analytics=posthog`.

---

## Save answers

Create `scope.json` at the **workspace root** (next to `SPEC.md`,
**outside** `<projectName>/`). It's a config file describing what was
generated, not part of the Next.js project.

```json
{
  "projectName": "invoicer",
  "preset": "ai-saas" | "custom",
  "auth": "clerk",
  "db": "neon-drizzle",
  "billing": "stripe",
  "forms": ["waitlist"],
  "email": "resend",
  "analytics": "posthog",
  "ai": { "enabled": true, "usageTracking": true },

  "teams": false,
  "featureFlags": false,
  "cron": false,
  "i18n": false,
  "admin": false,
  "uploads": "none",
  "docsSite": "none",

  "alwaysOn": {
    "seo": true,
    "legal": true,
    "rateLimit": true,
    "errorTracking": true
  }
}
```

---

## Phase B — Generation

**Important: NEVER mix specs with the generated project.**

`SPEC.md`, `AGENT.md`, `INSTALL.md`, `modules/`, and `tests/` live at
the workspace root. The Next.js project is generated **inside a
subfolder** named `<projectName>` to keep everything separated.

### 1. Base scaffold

From the workspace root (where the specs live), use `projectName` from
question 0:

```bash
pnpm create next-app@latest <projectName> --ts --tailwind --app \
  --use-pnpm --no-eslint --src-dir --import-alias "@/*" --turbopack
cd <projectName>
```

The `--use-pnpm` flag + positional argument make `package.json`
`"name": "<projectName>"` automatically.

**All subsequent steps assume cwd = `./<projectName>`.** Never write
to `../SPEC.md`, `../modules/`, etc. — the root is read-only for the
agent.

### 2. Cross-cutting setup

Inside `<projectName>`:

- Install Biome (`@biomejs/biome`), create `biome.json`.
- Create `src/lib/env.ts` with `@t3-oss/env-nextjs` + `zod`.
- Create `src/app/api/health/route.ts`.
- Replace `src/app/page.tsx` with a landing (Hero + CTA).
- Create empty `.env.example` (filled in by each module).

### 3. Apply "always-on" modules

Apply always (unless in `opt-outs`):

- `modules/seo.md`
- `modules/legal.md`
- `modules/rate-limit.md` (only if `auth` or `forms` active)
- `modules/error-tracking.md`

### 4. Apply active modules

For every key in `scope.json` that's not `none`/`false`, read
`modules/<key>.md` and follow:

- `deps` → `pnpm add ...`
- `env` → append to `.env.example` and `src/lib/env.ts`
- `files` → create/edit files
- `routes` → add App Router routes
- `middleware` → edit `middleware.ts`
- `docs` → add a section to `README.md` + `CLAUDE.md`

### 5. Final documentation

Generate the project's `README.md` and `CLAUDE.md` (format in
`SPEC.md`).

### 6. Install and compile

Inside `<projectName>`:

```bash
pnpm install
pnpm typecheck
pnpm lint
pnpm build
```

If anything fails, fix and retry. Don't move to Phase C with errors.

---

## Phase C — Validation

The tests in `../tests/*.yaml` run **from inside `<projectName>`**
(their `run:` commands assume cwd = project).

1. Run `../tests/core.yaml`. Must always pass.
2. For each active module, run `../tests/<key>.yaml` (if it exists).
3. Tests with `requires_env: true` are skipped if no credentials.
4. Iterate until every non-skipped test passes.

---

## Final report to the user

- ✅ Installed modules (grouped: always-on / chosen / extras)
- 🔑 Env vars to fill in `.env.local` (grouped by module)
- 🧪 Tests: passed / skipped (with reason)
- 🚀 Run: `cp .env.example .env.local` → edit → `pnpm dev`
- 📚 Links to each provider's docs
- 📝 Next steps (hook up to Vercel, domain, etc.)
