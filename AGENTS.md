# Vektr: rules for AI coding agents

## Product
Vektr (formerly KOYO) is a gamified app that teaches beginners to code.
- Platforms: Android and iOS, portrait, must run well on modest phones.
- Tracks: Junior (from age 6, block coding, audio-first) and Coder (12+).
- Launch courses: Junior Coding Basics, Coder Python, Coder JavaScript.
  Other courses appear as "Coming soon".
- Free core path plus paid subscription. Review is always free.
- Junior learners mostly use their own device; parents manage consent and a PIN.

## Current decisions override older documents
The vision, PRD and UX spec may still say KOYO, Python-only, or comic-book
Afrofuturism. This file is current. Design: bright, soft, rounded, on cream.

## Design tokens
Ink #17132B, Paper #FFF8EC, Indigo #3B2DB5 (primary), Gold #F5B700 (rewards),
Teal #007F73 (correct), Coral #C93C37 (errors).
Fonts: Fredoka (headings), Nunito (body), JetBrains Mono (code).

## Stack (provisional until the architecture is approved)
Flutter (mobile), React + Vite + TypeScript (admin), Supabase (Postgres, Auth,
Storage), Firebase Cloud Messaging, PostHog.

## Repository layout
apps/mobile, apps/admin, supabase/ (migrations, functions), docs/

## How to work
1. Do one task at a time. State a short plan and wait for approval before editing.
2. Change only what the task needs. No unrequested features.
3. Ask before adding a dependency or changing the database schema.
4. Add or update tests, run them, and report the real results.
5. Lesson content comes from the backend. Never hardcode lessons in the app.
6. Keep colours, fonts and spacing in the theme, not in widgets.

## Safety rules
- Never run learner code on the main backend.
- Never commit secrets. Use environment files and keep an .env.example.
- Enable row level security on every Supabase table.
- Children: collect nothing before parental consent (except what is needed to
  request it). No ads, chat, public sharing, or personal data in analytics.
- Out of scope for launch: leaderboards, leagues, hearts, gems, friends.

## Using two tools
Cursor and Antigravity never edit the same branch at the same time.
One task = one branch. Commit before switching tools.