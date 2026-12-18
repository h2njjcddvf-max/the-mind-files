# THE MIND FILES — playable foundation

A cinematic Russian-language cooperative detective-game foundation. Includes a functional dashboard, case file 001, six suspect dossiers, a searchable evidence archive with document text, investigation objectives, corkboard cards, timeline, fictional Blackwood map, seasons/episode index, activity log and local persistence. Uploaded player portraits are used as supplied.

## Run in Replit
1. Create a new Replit project and import this ZIP (or upload the project folder).
2. Replit detects the Vite app from `package.json`. Run `npm install`, then `npm run dev`.
3. Open the web preview. Select Рома or Настя in the top-right to switch the local detective view.

## Local mode vs cooperative mode
Without Supabase the app runs in local demo mode. Progress is saved in that browser's localStorage only; it is **not** shared with another device. This is intentional and clearly indicated in the UI.

To enable account login and shared state:
1. Create a Supabase project.
2. In Supabase SQL Editor, run `supabase/schema.sql`.
3. Create two Auth users (Roma and Nastya) in Supabase Dashboard. Do not share passwords in source code.
4. As project owner, insert their profile rows into `player_profiles` using the corresponding Auth user UUIDs and detective_code `ROMA` / `NASTYA`.
5. Copy `.env.example` to `.env` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
6. Restart the dev server. Both players sign in using their own accounts.

The shared state table has RLS for authenticated registered detectives and Realtime publication enabled. Private-note UI in this first build is browser-local; do not treat it as secure cross-device private storage yet. The initial board and document catalogue are a playable content foundation, not the complete 24-case release.

## Current scope / honest limitations
- Implemented: responsive dark-walnut interface; actual uploaded portraits; navigation; persistent local progress; evidence search/filter/open; six suspect dossiers; objective checklist; board card add/remove; personal local notes; timeline; fictional location map; four season index and eight-episode index; activity feed; Supabase email/password sign-in scaffold and shared-state realtime subscription/upsert.
- Not yet implemented: secure invitation flow, role-bound detective identity enforcement beyond profile allowlist, server-backed private notes, live presence/partner cursor, draggable connection lines and shared annotations, complete branching interrogations, final deduction evaluator, all 24 complete cases, full eight-episode playable arc, storage-backed evidence uploads, production deployment and security review.

## Build
`npm run build`
