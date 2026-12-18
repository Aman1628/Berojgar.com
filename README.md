# Berojgar — functional local MVP

A mobile-first Indian jobs and freelance marketplace. This is a development sandbox, NOT a production service or a real payment integration.

## Run locally
Install Node.js 22.13+ (Node 22.16 was used for testing). No npm dependencies are needed. Extract the ZIP or clone this repository, open a terminal in the folder, and run:

```sh
cp .env.example .env
# Edit .env: set ADMIN_EMAIL and a unique ADMIN_PASSWORD (12+ characters).
node --env-file=.env server.mjs
```
Open http://localhost:3000. On Windows, copy `.env.example` to `.env` using File Explorer or `Copy-Item .env.example .env` in PowerShell. Register employer and worker accounts using different email addresses. Use separate browser profiles or sign out between roles. Log in as admin using your configured credentials. Do not reuse the test credentials in the tests. Admin credentials are seeded only on initial creation; changing environment variables does not reset an existing password.

## Try the complete workflow
1. Employer registers and posts a job. It is pending moderation.
2. Admin signs in and publishes the listing.
3. Worker registers, searches for the job and submits a proposal.
4. Employer hires the worker and simulates funding.
5. Worker submits deliverable notes or a link.
6. Employer approves work; admin approves simulated release.
7. Worker sees sandbox earnings net of a fixed 10% simulated fee. No money is collected or transferred.

## Tests
`npm run check` validates JS syntax. `npm test` runs a real HTTP integration test against a temporary SQLite database. The test creates accounts, posts and moderates a job, applies, hires, funds, submits, approves and releases; checks unauthorized actions and duplicate operations. Browser visual and accessibility tests are not yet run.

## Architecture
- `server.mjs`: Node HTTP server, SQLite schema, session authentication, access controls, routes, state transitions, simulated ledger.
- `public/`: responsive HTML, CSS, JavaScript client.
- `tests/`: isolated HTTP integration test.
- Database created automatically at `DB_PATH`, defaults to `data/marketplace.db`.

## API
GET /api/me, /api/jobs, /api/dashboard
POST /api/register, /api/login, /api/logout, /api/profile, /api/jobs
POST /api/jobs/:id/{publish,reject,apply}
POST /api/applications/:id/hire
POST /api/contracts/:id/{fund,submit,approve,release,refund}
All mutations accept JSON; protected operations require the session cookie and correct role/ownership.

## Deployment and next steps
The initial development environment could not reach npm registry, so Next.js, TypeScript, Tailwind and Supabase were not installed. A dependency-free Node/SQLite alternative was implemented and tested instead. For local development no paid services are needed. For a private staging deployment, use a Node 22.13+ host with persistent disk, HTTPS, `COOKIE_SECURE=1`, and private access controls; do not use an ephemeral filesystem. Dockerfile included; no deployment was performed. Free commercial hosting availability has not been verified. Do not commit .env or data (see .gitignore).

Before public launch: migrate to Next.js/Supabase if desired; add verified emails, password reset, admin MFA, robust distributed rate limits, logging/monitoring, backup/restore tests, privacy and legal review, complete moderation and dispute procedures, and browser testing. Separate job recruitment from milestone freelance work. Integrate an approved marketplace payment product in sandbox first; verify signed webhooks, refunds, settlement, payout rules, reconciliation and provider approval before accepting real money. Existing simulated funding endpoints must never be used for real funds. Add KYC, configurable fees, gig listings, chat, subscriptions, AI and remaining requested features only after core verification.

## Update 0.2.0
Added /api/health, /api/stats, admin-only registered user and application lists, visible signup and employer onboarding, six non-actionable labelled examples, actual database counts. No external job feed or persistent cloud database connected. New changes require deployment and testing. Render free disk is ephemeral; do not use for real personal data or real transactions until persistent storage and security are configured.
