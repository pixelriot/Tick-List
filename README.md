# Tick List
Create and share your shopping and other lists with your family and friends. A minimalistic native Android app built with Kotlin and Jetpack Compose. Syncs with your Supabase database.

<img width="1076" height="1135" alt="image1-2" src="https://github.com/user-attachments/assets/8d3edcf7-d4c0-4a85-baae-a19f125f6a9e" />

## Repository layout
- `android-native/`: the Android app. Build instructions are in [android-native/README.md](android-native/README.md).
- `supabase/schema.sql`: the database schema, row level security policies, and triggers.

## Supabase Sync Setup
1. Create a Supabase project and grab the URL + anon key.
2. Run `supabase/schema.sql` inside the Supabase SQL editor.
3. Enable Realtime for the `list_items` table.
4. Pass the URL and key to the Android build (`SUPABASE_URL`, `SUPABASE_ANON_KEY`). See [android-native/README.md](android-native/README.md#supabase-configuration).

## Supabase Schema Notes
- `lists` stores the list metadata; `list_items` stores the items; `list_shares` maps share codes to list ids.
- `deleted_at` is used for soft deletes so clients can reconcile changes reliably.
- `updated_at` is used for last-write-wins conflict resolution (latest timestamp wins).
- The `touch_updated_at` trigger updates `updated_at` on every update for consistent server timestamps.
- Indexes on `list_id`, `updated_at`, and `share_code` keep list sync and share lookups fast.
- Row Level Security (RLS) is enabled on all Supabase tables and policies restrict list/item access to actively shared lists.
- If your project already has the tables, re-run `supabase/schema.sql` (or apply an equivalent migration) to add RLS policies.

## Build
```bash
cd android-native
./gradlew assembleDebug
```
