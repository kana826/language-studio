Language Studio cloud-sync package (v5.2 based)

Upload the CONTENTS of language_studio_pwa/ to the root of your existing GitHub Pages repository, replacing the previous files. Keep the icons folder.

The package includes Supabase sign-up/sign-in/sign-out and sync. The configured Supabase URL and publishable key are included in index.html. Do not add or share a Supabase secret/service-role key.

On each device, sign in with the same account and tap Sync now if needed. Local vocabulary and cloud vocabulary are merged by language + word/phrase. Study progress and excluded state are merged; same-day study-minute values use the larger value to avoid duplicate accumulation. JSON backup/restore remains available.

Your existing Supabase table and row-level security (RLS) policies for public.language_studio_data must already be set up. Confirm that access is restricted to the authenticated user's own user_id.

If deployment looks stale, close/reopen the app or refresh the GitHub Pages site. Export a JSON backup from the current app before replacing files.
