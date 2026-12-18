# Berojgar — Engineering instructions

## Product
Working name Berojgar, editable by admin. Tagline: Find Work. Earn Money. Build Your Future. Serve Indian students, freshers, freelancers, unemployed professionals, startups, small businesses and individual task providers. Build an original combination of job discovery, freelance services and micro-tasks. Mobile-first, accessible, Hindi/English, low bandwidth.

## Infrastructure
Use Next.js, TypeScript, Tailwind CSS, Supabase PostgreSQL, Auth, Storage and Realtime. Use hosting with terms permitting the intended use, such as Cloudflare-compatible hosting or eligible Vercel development projects. Resend free allowance for email; Razorpay test mode only until production approval. Never commit secrets. Document quotas and avoid paid services without approval.

## MVP
Implement worker and employer profiles, verified email, job and task posting, search/filter, applications, proposals, task status, messaging, reporting and admin moderation. Start with direct matching; defer complex payment custody and AI features. Clearly distinguish demo data from real listings. Never charge job seekers an application fee.

## Security
Enforce server-side authorization, Supabase RLS on all user tables, validation, rate limits, safe uploads, abuse reports, audit logs and privacy controls. Verify payment webhooks server-side and use idempotency. Do not claim payment escrow or production readiness without validation.

## Execution
Inspect repository first. Work in small reviewable changes. Create migrations, .env.example, setup README and seed data. Run lint, typecheck, tests and production build; report actual outcomes and blockers. Include accessible responsive UI, loading/empty/error states and no broken placeholder buttons. Do not overwrite existing work or expose credentials. Prioritize functioning end-to-end workflows over feature count.

## Launch
Pilot in one segment, recruit task providers first, measure completed jobs, repeat usage and fraud reports. Keep core access free; explore employer subscriptions and optional promoted listings after validation. Document deployment and rollback steps.
