# 1000labs-inventory

A 1000 Miles Labs app. The person you are working with is a staff member, not a developer: explain things in plain words, one step at a time, and never assume they can read code.

@AGENTS.md

## The rules (from "How to Build an App")

1. **Work on `main`. Every push goes live.** There is no testing branch: pushing to `main` updates the live app in about 2 minutes. So before every push, run the checks below, explain in plain words what will change, and push only when the person says yes. Never force-push and never rewrite history. IT is told about every push and reviews it afterwards.
2. **Your computer uses the dev database (fake data only).** The live app uses the live database, which only IT can reach. Never copy real company data into the dev database.
3. **Company systems (Odoo, Nexus, …) only through the Hub API, read-only.** GET requests only. Never connect to Odoo or Nexus directly, and never ask for their passwords. Data access is requested from IT; the Hub's access guide (`Claude Instruction.md`) will list exactly what this app may use once IT approves it.
4. **Ask IT before adding any new tool, service or connection** (new npm packages are fine).
5. **Secrets never go in code, chat or GitHub.** They live in `.env.local` (on this computer, never committed) and in Vercel's settings (IT sets those). Only `NEXT_PUBLIC_` values may be used in browser code; everything else stays in server code.

## The database (Supabase)

- IT created two databases: `1000labs-dev-inventory` (fake data, yours to change) and `1000labs-live-inventory` (real data, IT only).
- You only ever touch the **dev** database, using the values in `.env.local`.
- Every table change must be saved as a migration file in `supabase/migrations/` (one file per change, named `YYYYMMDDHHMMSS_what_it_does.sql`), then applied to dev. Never change the dev database by hand without a migration file.
- **A change with a new migration file must not be pushed until IT has applied it to the live database**, or the live app breaks. Commit it, then tell the person: "This change adds a database change. Send IT the file name; push once IT says it is applied."
- Turn on Row Level Security for every new table.

## Checking your work

- Run `pnpm lint` and `pnpm build` before pushing. Both must pass.
- Test on this computer first (`pnpm dev`, then http://localhost:3000) and ask the person to try it.
- After pushing to `main`, the live app updates in about 2 minutes. Ask the person to open it and check it still works. If it broke, fix it right away or undo the change with `git revert` (never force-push).

## Pushing a change

1. `pnpm lint` and `pnpm build` pass.
2. No secrets in the code (keys, passwords, database URLs): they stay in `.env.local`.
3. No new migration file waiting for IT (see above).
4. Tell the person in plain words what will change on the live app, and push only after they say yes.
5. Write a clear commit message: IT reads it in the notice it gets for every push.
