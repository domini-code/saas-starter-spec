# Module: uploads-uploadthing

Active when `scope.uploads == "uploadthing"`.

## Deps

```bash
pnpm add uploadthing @uploadthing/react
```

## Env vars

```
UPLOADTHING_TOKEN=
```

## Files

### `src/app/api/uploadthing/core.ts`

```ts
import { createUploadthing, type FileRouter } from "uploadthing/next";

const f = createUploadthing();

export const ourFileRouter = {
  avatar: f({ image: { maxFileSize: "2MB" } })
    .middleware(async () => {
      // auth check here
      return { userId: "..." };
    })
    .onUploadComplete(async ({ metadata, file }) => {
      // persist URL to DB
    }),
} satisfies FileRouter;

export type OurFileRouter = typeof ourFileRouter;
```

### `src/app/api/uploadthing/route.ts`

```ts
import { createRouteHandler } from "uploadthing/next";
import { ourFileRouter } from "./core";

export const { GET, POST } = createRouteHandler({ router: ourFileRouter });
```

### `src/lib/uploadthing.ts`

Typed client helpers (`UploadButton`, `UploadDropzone`).

## Cross-integrations

- **Auth**: middleware must check `userId` and reject if there's no
  session.
- **DB**: persist `fileUrl` on the relevant table.

## Docs

- https://docs.uploadthing.com/getting-started/appdir
