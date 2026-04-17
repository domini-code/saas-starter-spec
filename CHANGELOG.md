# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this repo adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- Interview redesigned with 3 modes: **Preset** (30 sec) / Quick
  (1 min) / Custom (3 min). Previously 18–19 linear questions.
- Extras consolidated into a single multi-select question (previously
  one-by-one).
- **Generated project lives in a subfolder named by the user**
  (question 0 of the interview, stored in `scope.projectName`).
  Previously it was generated at the workspace root, mixing specs with
  app code.
- Repo content translated to English.

### Added
- 5 presets: `ai-saas`, `waitlist`, `b2b-classic`, `solopreneur`,
  `api-service`.
- "Always on (opt-out)" section in `SPEC.md`: SEO, legal, rate-limit,
  error-tracking.

### Removed
- Individual questions for: SEO (now always on), legal (now always on),
  rate-limit (always on when auth/forms present), error-tracking
  (always on).

## [0.1.0] — 2026-04-17

First public release. Inspired by
[whenwords](https://github.com/dbreunig/whenwords): a repo with no app
code, only specs, tests, and modules.

### Added

**Core**
- `SPEC.md` — fixed stack: Next.js 16 + TS strict + Tailwind v4 +
  Biome + pnpm
- `AGENT.md` — interview prompt (18 questions across 4 phases)
- `INSTALL.md` — end-user guide
- `README.md` — description and usage
- `LICENSE` — MIT

**Tests (5)**
- `core.yaml`, `auth.yaml`, `billing.yaml`, `forms.yaml`, `ai.yaml`

**Modules (26)**
- Auth: `auth-clerk`, `auth-supabase`
- DB: `db-supabase`, `db-neon-drizzle`, `db-prisma-postgres`
- Billing: `billing-stripe`
- Forms: `forms-contact`, `forms-waitlist`
- Email: `email-resend`, `email-mailerlite`
- Production: `rate-limit`, `error-tracking`, `analytics-posthog`,
  `analytics-plausible`, `seo`, `legal`
- Uploads: `uploads-uploadthing`, `uploads-supabase`
- Optional: `teams`, `feature-flags`, `cron`, `i18n`, `admin`,
  `docs-site`
- AI: `ai-claude`, `usage-tracking`

### Design notes
- Every module follows the same shape: `deps` / `env` / `files` /
  `cross-integrations` / `docs`.
- Explicit cross-validations in `AGENT.md` (e.g. `usage-tracking`
  requires `auth + db`).
- Claude model IDs referenced: `claude-opus-4-7`, `claude-sonnet-4-6`,
  `claude-haiku-4-5-20251001`.
