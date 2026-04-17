# Module: seo

Active when `scope.seo == true`.

## Files

### `src/app/layout.tsx` — base Metadata

```ts
import type { Metadata } from "next";

export const metadata: Metadata = {
  metadataBase: new URL(process.env.NEXT_PUBLIC_APP_URL!),
  title: { default: "AppName", template: "%s · AppName" },
  description: "...",
  openGraph: {
    type: "website",
    siteName: "AppName",
    images: ["/opengraph-image"],
  },
  twitter: { card: "summary_large_image" },
  robots: { index: true, follow: true },
};
```

### `src/app/sitemap.ts`

```ts
import type { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  const base = process.env.NEXT_PUBLIC_APP_URL!;
  return [
    { url: base, lastModified: new Date(), priority: 1 },
    { url: `${base}/pricing`, priority: 0.8 },
    { url: `${base}/privacy`, priority: 0.3 },
    { url: `${base}/terms`, priority: 0.3 },
  ];
}
```

### `src/app/robots.ts`

```ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: { userAgent: "*", allow: "/", disallow: ["/dashboard", "/api"] },
    sitemap: `${process.env.NEXT_PUBLIC_APP_URL}/sitemap.xml`,
  };
}
```

### `src/app/opengraph-image.tsx`

Dynamic OG image built with `ImageResponse` from `next/og`.

### `src/app/icon.tsx` and `src/app/apple-icon.tsx`

Favicons generated at the Edge.

## Env vars

```
NEXT_PUBLIC_APP_URL=https://yourdomain.com
```

## Docs

- https://nextjs.org/docs/app/api-reference/file-conventions/metadata
