# PushUp Squad

A mobile-friendly squad push-up tracker with Supabase authentication, invite codes, live squad leaderboards, daily logs, streaks, and achievements.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for the deployment to finish.

## Supabase requirements

The app uses the project's browser-safe publishable key. This is expected for Supabase client apps; database access must be protected by Row Level Security.

The app expects these existing database objects:
- Tables: `profiles`, `squads`, `squad_members`, `pushup_logs`
- RPC functions: `create_squad(p_name)` and `join_squad(p_code)`
- Realtime enabled for `pushup_logs` and `squad_members`

The original upload did not include `supabase-setup.sql`, so no database schema has been fabricated here. Before inviting users, verify that your SQL setup has been run and that RLS restricts data access to authenticated squad members.

After publishing, add the exact GitHub Pages URL to **Supabase → Authentication → URL Configuration → Redirect URLs** and set the Site URL.

## Android installation and APK

Once the HTTPS Pages site is live, open it in Chrome on Android and use **Install app** or **Add to Home screen**. Sign-in and squad data still require internet access.

To generate an Android APK for testing or an AAB for Google Play, enter the live PWA URL at [PWABuilder](https://www.pwabuilder.com/). Follow its signing and Digital Asset Links instructions.

## Project files

- `index.html` — app
- `manifest.webmanifest` — PWA metadata
- `sw.js` — app-shell service worker
- `icon.svg` — app icon
