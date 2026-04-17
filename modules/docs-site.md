# Module: docs-site

Active when `scope.docsSite != "none"`. Options: `fumadocs` /
`nextra` / `none`.

Adds a public documentation site at `/docs` without spinning up a
second project. Useful for SaaS products with an API, guides, or a
knowledge base.

---

## Option A — Fumadocs (recommended)

Modern, integrated with App Router, MDX + shadcn-friendly.

### Deps

```bash
pnpm add fumadocs-ui fumadocs-core fumadocs-mdx
pnpm add -D @types/mdx
```

### Setup

1. Create `source.config.ts` at the project root:

```ts
import { defineDocs, defineConfig } from "fumadocs-mdx/config";

export const docs = defineDocs({
  dir: "content/docs",
});

export default defineConfig();
```

2. Wire it into `next.config.ts`:

```ts
import { createMDX } from "fumadocs-mdx/next";
const withMDX = createMDX();
export default withMDX(nextConfig);
```

3. Create the content tree:

```
content/docs/
  meta.json              — sidebar order
  index.mdx              — docs home
  getting-started.mdx
  api/
    meta.json
    auth.mdx
```

4. App Router routes:

```
src/app/docs/
  layout.tsx             — fumadocs-ui DocsLayout
  [[...slug]]/page.tsx   — renders the MDX
```

### Docs

- https://fumadocs.vercel.app/docs/ui

---

## Option B — Nextra

More mature, "theme docs" convention. Good for a Vercel Docs /
Prisma Docs feel.

### Deps

```bash
pnpm add nextra nextra-theme-docs
```

### Setup

1. `next.config.ts`:

```ts
import nextra from "nextra";
const withNextra = nextra({
  theme: "nextra-theme-docs",
  themeConfig: "./theme.config.tsx",
});
export default withNextra(nextConfig);
```

2. Structure under `pages/docs/` (Nextra's theme still uses Pages
   Router; it can coexist with App Router in the rest of the project).

### Docs

- https://nextra.site/docs

---

## Cross-integrations

- **SEO**: add `/docs/*` to the sitemap with priority `0.6`.
- **Analytics**: track `docs_viewed` with the page path.
- **i18n**: both support multi-locale (more ergonomic in Fumadocs).
- **Legal**: link `/privacy` and `/terms` from the docs footer.

## Trade-offs

| | Fumadocs | Nextra |
|---|---|---|
| App Router integration | ✅ native | ⚠️ Pages Router for theme |
| DX (hot reload, MDX) | ✅ | ✅ |
| Plugin ecosystem | Medium | Large |
| Aesthetic | shadcn-style | Vercel-style |

**Recommended default**: `fumadocs`.
