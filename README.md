# Referral verification site

## Setup (Node 20+)
1. Supabase: create a project. In SQL Editor, run `supabase/schema.sql` once.
2. Supabase Authentication: add your admin user (email + password, auto-confirm). Turn off new sign-ups.
3. Discord Developer Portal: New Application > OAuth2. Copy client ID and secret. Add redirect `http://localhost:3000/api/auth/callback`.
4. `cp .env.example .env.local` and fill it in. Generate the secret with `openssl rand -hex 32`. Never expose the service role key.
5. `npm install && npm run dev`
6. Sign in at `/admin/login`, open Referral Link Manager, paste your referral link and save. No link is hard-coded.

Customers use `/`; the return page is `/verify`.

## Deploy (e.g. Vercel)
Import the repo, add the same variables, set APP_URL to your https address (no trailing slash), and add `<APP_URL>/api/auth/callback` in Discord. Redeploy once after setting variables. Link changes never need a redeploy.

## Link behaviour
- Saving a new link affects new customers only. Existing sessions keep their original link.
- Disabling a link stops everyone assigned to it from opening it (they see "expired").

## Verifying referrals
A redirect or screenshot does not prove registration. Match the TikTok username, date and link against the referral records in your TikTok Pro app, then type a unique identifier for that record when approving (for example `2026-12-29 username`). Type it the same way every time: duplicates are blocked by exact text (ignoring case).

If TikTok gives you an official API or webhook for your programme: add a server route that checks TikTok's signature, matches an identifier TikTok returns, and sets referral_record and status. Do not build this from scraping. I found no official confirmation API for personal referrals.

## Before launch
- Check your TikTok Pro campaign rules allow offering discounts for sign-ups.
- Publish a short privacy notice and delete screenshots when you no longer need them.
- Admin lists show the latest 500 rows.
