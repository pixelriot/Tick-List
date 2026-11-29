# Tick List
Create and share your shopping and other lists with your family and friends. A minimalistic native Android app built with Kotlin and Jetpack Compose. Syncs with your Supabase database.

<p>
  <img src="docs/screenshots/gruvbox-dark.png" alt="Shopping list in the Gruvbox dark theme" width="300" />
  <img src="docs/screenshots/everforest-dark.png" alt="Shopping list in the Everforest dark theme" width="300" />
</p>

## Features
- Lists with items and amounts; checked items move into a completed section.
- Share a list with a `TL` + six-digit code; shared lists sync in realtime via Supabase.
- Works offline: lists are cached on the device and shown immediately.
- Omarchy-inspired look with JetBrains Mono and six themes (Tokyo Night, Catppuccin, Gruvbox, Nord, Everforest, Kanagawa), each in dark and light.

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
