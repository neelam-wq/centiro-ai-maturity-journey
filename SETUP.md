# Setup — Centiro AI Maturity Journey (internal, Supabase-backed)

The page stores results in Supabase and requires a Centiro (`@centiro.com`) sign-in
before anything can be submitted or viewed. Follow these steps once.

## 1. Create the Supabase project
1. Sign in at https://supabase.com and create a new project (free tier is fine).
2. Choose an **EU region** (Centiro is EU-based; keeps employee data in the EU).

## 2. Create the table and access rules
Open **SQL Editor** in the Supabase dashboard, paste this, and run it:

```sql
create extension if not exists pgcrypto;

create table if not exists public.results (
  id           uuid primary key default gen_random_uuid(),
  dept         text not null,
  name         text not null,
  payload      jsonb not null,
  submitted_by uuid default auth.uid(),
  created_at   timestamptz not null default now(),
  unique (dept, name)
);

alter table public.results enable row level security;

-- Only authenticated @centiro.com users can read all results (for the scoreboard).
create policy "centiro read" on public.results
  for select to authenticated
  using ( (auth.jwt() ->> 'email') ilike '%@centiro.com' );

-- Only authenticated @centiro.com users can insert results.
create policy "centiro insert" on public.results
  for insert to authenticated
  with check ( (auth.jwt() ->> 'email') ilike '%@centiro.com' );

-- Re-submitting the same person (dept + name) overwrites their previous result.
create policy "centiro update" on public.results
  for update to authenticated
  using      ( (auth.jwt() ->> 'email') ilike '%@centiro.com' )
  with check ( (auth.jwt() ->> 'email') ilike '%@centiro.com' );
```

## 3. Configure email sign-in (one-time code)
1. **Authentication → Providers → Email**: make sure Email is enabled.
2. **Authentication → Email Templates → Magic Link**: ensure the template includes the
   one-time code token `{{ .Token }}` so users receive a numeric code to type into the page.
   (The page uses code entry, not a magic-link redirect.)
3. Optional but recommended: **Authentication → URL Configuration / Providers** — restrict
   allowed sign-up domains to `centiro.com` if your plan supports it. Row-Level Security
   already blocks non-Centiro accounts even if they sign up.

## 4. Point the page at your project
In `index.html`, near the top of the main `<script>` (the "SUPABASE CONFIG" block), fill in:

```js
const SUPABASE_URL      = "https://YOUR-PROJECT-ref.supabase.co";
const SUPABASE_ANON_KEY = "your anon / publishable key";
```

Get both from **Project Settings → API**.

- The **anon / publishable** key is designed to live in client-side code — safe to commit.
- **NEVER** put the `service_role` key in this file or anywhere client-side.

Reload the page. You should now see the sign-in screen instead of "Storage not configured".

## 5. Leadership dashboard passcode (note)
The "Leadership dashboard" is still gated by a passcode in the page source
(`const PASSCODE`). This is **not** real access control — anyone who can load the page
can read it in the source. Every signed-in `@centiro.com` user can already reach the
scoreboard data via RLS. If you need the named scoreboard restricted to a specific
leadership group, ask to add an allow-list table + RLS policy for reads.

## Privacy / compliance
This stores employee **names + department + AI-maturity scores** (personal data).
Confirm with your data-protection / HR contact before collecting real data, and keep the
project in an EU region.
