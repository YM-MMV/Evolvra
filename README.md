# Evolvra

**A local-first goal tracker with optional private sync.**

Track goals, milestones, and progress in a workspace that works without an account. Sign in only if you want to sync across devices. Evolvra is in beta.

[Try the live demo](https://evolvra-seven.vercel.app) · [Read the security case study](docs/SECURITY_CASE_STUDY.md) · [Run locally](#run-locally)

> **Security at a glance:** When sync is enabled, PostgreSQL and Supabase Storage enforce account ownership. A two-account regression test checks that erasing one account does not remove the other account’s data. See the [test evidence](docs/SECURITY_CASE_STUDY.md#how-it-is-tested).

## What you can do

| Feature | What it gives you |
| --- | --- |
| Goal tracking | Choose numeric, weighted-milestone, consistency, or reflective tracking. |
| Actions and evidence | Plan one-off or recurring actions and attach evidence to progress. |
| Timeline and reviews | Search past activity and revisit it in daily, weekly, or monthly reviews. |
| Offline workspace | Keep working when disconnected. The installed web app supports offline use without requiring cloud sync. |
| Data ownership | Download a complete portable backup, export records separately, or erase your workspace. |

**Stack:** Next.js, TypeScript, IndexedDB, Supabase Auth and Storage, PostgreSQL, Vitest, and Playwright.

## Where your data lives

- **Device only:** Workspace records and evidence stay in the current browser’s IndexedDB. No account or database is needed.
- **Private sync:** After sign-in and an explicit choice about what to do with any existing anonymous workspace, Supabase can sync a per-account workspace snapshot. Evidence files live separately in private Storage.
- **Account isolation:** Database and Storage policies restrict access by the authenticated account. Hiding a record in the UI is not the access control.

See the [architecture](docs/ARCHITECTURE.md) for write and sync behaviour, and [recovery and data ownership](docs/RECOVERY.md) for backup, restore, and erasure.

## Run locally

Use Node.js 24 and npm 11. If you use `nvm`, run `nvm use` to pick up the repository’s pinned version.

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). You can use the local workspace without configuring Supabase.

## Enable private cross-device sync

1. Create a Supabase project.
2. Apply every file in [`supabase/migrations`](supabase/migrations) in timestamp order, or link the project and run `npx supabase@2.109.1 db push` with the release-pinned CLI.
3. Copy `.env.example` to `.env.local`.
4. Add the project URL and anonymous key from Supabase Project Settings → API.
5. Restart the app, open Customise → Sync & privacy, and request a magic sign-in link.

Only the public anonymous key belongs in the browser. Never add a service-role key to `NEXT_PUBLIC_*` variables.

## Verify the project

```bash
npm run typecheck
npm run lint
npm test
```

For the full local release checks, install the browser dependencies with `npx playwright install chromium firefox webkit` and run `npm run check`. The [CI workflow](.github/workflows/ci.yml) also starts a disposable Supabase stack and runs database and cloud browser tests that aren’t part of the basic commands above.

## Deployment

The application can be deployed through Vercel. Configure the two public Supabase environment variables separately for each environment before enabling optional workspace sync. Privacy-safe operational telemetry is off by default during beta and is enabled only when `NEXT_PUBLIC_EVOLVRA_TELEMETRY_ENABLED=true`; see the bounded collection policy in [Architecture](docs/ARCHITECTURE.md). State v3 and the revision-safe database write path require a coordinated cutover; follow the [deployment and rollback runbook](docs/DEPLOYMENT.md) rather than promoting a new client and database independently. The service worker is registered only in production builds.

## Project documentation

- [Security case study](docs/SECURITY_CASE_STUDY.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Recovery and data ownership](docs/RECOVERY.md)
- [Deployment and rollback](docs/DEPLOYMENT.md)
- [Release checklist](docs/RELEASE_CHECKLIST.md) and [release notes](docs/RELEASE_NOTES.md)
- [Project audit and next steps](docs/NEXT_STEPS.md)
