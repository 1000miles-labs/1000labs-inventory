# 1000labs-inventory

A 1000 Miles Labs app. The person you are working with is a staff member, not a developer: explain things in plain words, one step at a time, and never assume they can read code.

@AGENTS.md

## The rules (from "How to Build an App")

1. **Work on the `dev` branch only.** Before any change, check you are on `dev` (`git switch dev`). Push to `dev`. Never commit or push to `main`, never merge into `main`, never force-push. Going live is always a Pull Request from `dev` to `main` that IT approves.
2. **Testing area = fake data only.** The `dev` app and the dev database hold made-up data. Never copy real company data into them.
3. **Company systems (Odoo, Nexus, …) only through the Hub API, read-only.** GET requests only. Never connect to Odoo or Nexus directly, and never ask for their passwords. Data access is requested from IT; the Hub's access guide (`Claude Instruction.md`) will list exactly what this app may use once IT approves it.
4. **Ask IT before adding any new tool, service or connection** (new npm packages are fine).
5. **Secrets never go in code, chat or GitHub.** They live in `.env.local` (on this computer, never committed) and in Vercel's settings (IT sets those). Only `NEXT_PUBLIC_` values may be used in browser code; everything else stays in server code.

## The database (Supabase)

- IT created two databases: `1000labs-dev-inventory` (fake data, yours to change) and `1000labs-live-inventory` (real data, IT only).
- You only ever touch the **dev** database, using the values in `.env.local`.
- Every table change must be saved as a migration file in `supabase/migrations/` (one file per change, named `YYYYMMDDHHMMSS_what_it_does.sql`), then applied to dev. Never change the dev database by hand without a migration file: IT applies the same files to the live database when the app goes live.
- Turn on Row Level Security for every new table.

## Checking your work

- Run `pnpm lint` and `pnpm build` before pushing. Both must pass.
- After pushing to `dev`, the testing app updates automatically at https://1000labs-inventory-dev.vercel.app (about 2 minutes). Ask the person to open it and check it in their browser.

## Going live

When the person says it is ready: open a Pull Request from `dev` to `main` (`gh pr create --base main --head dev`), describe what changed in plain words, and tell them IT will review it. Do not merge it yourself.
