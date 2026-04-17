# Module: uploads-supabase

Active when `scope.uploads == "supabase-storage"`.

**Requires** `auth == "supabase"` or `db == "supabase"` (same project).

## Bucket setup

In the SQL migration:

```sql
insert into storage.buckets (id, name, public)
values ('avatars', 'avatars', false);

create policy "users upload own avatar"
  on storage.objects for insert
  with check (bucket_id = 'avatars' and auth.uid()::text = (storage.foldername(name))[1]);

create policy "users read own avatar"
  on storage.objects for select
  using (bucket_id = 'avatars' and auth.uid()::text = (storage.foldername(name))[1]);
```

## Files

### `src/lib/storage.ts`

```ts
import { createClient } from "@/lib/supabase/server";

export async function uploadAvatar(userId: string, file: File) {
  const supabase = await createClient();
  const path = `${userId}/${crypto.randomUUID()}-${file.name}`;
  const { data, error } = await supabase.storage
    .from("avatars")
    .upload(path, file);
  if (error) throw error;
  return data.path;
}
```

### `src/components/avatar-uploader.tsx`

Client component with a `type=file` input that calls a Server Action.

## Docs

- https://supabase.com/docs/guides/storage
