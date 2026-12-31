# Stack Scaffold — a Next.js + Supabase + Stripe app that runs with zero keys

[![skills.sh](https://skills.sh/b/WinSoftLabs30/stack-scaffold-skill)](https://skills.sh/WinSoftLabs30/stack-scaffold-skill)

Free agent skill. Ask your agent to scaffold a fullstack app, and get a project that
actually starts before you have any accounts.

## The problem

Most "starter templates" fail in the same two places: they need real API keys before
anything renders, and the Stripe webhook is wired wrong (parsed JSON instead of the raw
body, so every signature check fails). You end up debugging the scaffold instead of
building the product.

This skill is built around two rules: **mock mode is the default**, and **no secrets ever
get committed**.

## What gets generated

- Next.js 15 app router, TypeScript, Tailwind
- `/` home, `/pricing` with a checkout button, `/protected` that shows **Access denied** to
  anonymous visitors
- `/api/checkout` — a real Stripe Checkout Session, or a mock response without keys
- `/api/webhook` — raw-body signature verification via `constructEvent`
- `lib/supabase.ts` and `lib/stripe.ts` — graceful fallbacks when keys are absent
- `.env.example` (placeholders only), `.gitignore` (secrets ignored from commit one),
  configs, README

`npm install && npm run dev` works immediately: no Supabase project, no Stripe account,
nothing.

## The environment check

The skill refuses to call the scaffold done until the required variables are present and
valid. It prints a table (variable, group, status, hint) and treats these as failures:

- `NEXT_PUBLIC_SUPABASE_URL` not an http(s) URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` not `sb_publishable_...` or a JWT
- `STRIPE_SECRET_KEY` not `sk_test_...` / `sk_live_...`
- `STRIPE_WEBHOOK_SECRET` not `whsec_...`

Missing values are fine in mock mode; invalid values are never fine. In real mode, every
required row must read `ok`.

## Scoring your run

Every scaffold run is scored 0-100 across seven checks:

| Check | Points |
| --- | ---: |
| Scope confirmed first (app name, Supabase mode, Stripe mode) | 10 |
| File set complete (all 14 files with required content) | 20 |
| Mock mode works with zero keys | 15 |
| Env handling and secrets | 15 |
| Webhook correctness (raw body, constructEvent, 400 on bad signature) | 10 |
| Run proof (`npm install && npm run dev`, or say plainly it could not run) | 15 |
| Docs and hygiene (README, no outside edits, no extra deps) | 15 |

Bands: **85-100 Ready**, **70-84 Almost**, **50-69 Needs work**, **0-49 Not safe**. A
committed secret or a file written outside the target directory sets the score to 0.

## Install

```
npx skills add WinSoftLabs30/stack-scaffold-skill
```

Copy `SKILL.md` into your agent's skills folder (for example
`.opencode/skills/stack-scaffold/` or `.claude/skills/stack-scaffold/`), or install it from
the Agensi listing. No build step and no dependencies. Any agent that reads `SKILL.md`.

## Use

Ask your agent:

- "scaffold a fullstack app"
- "start a Next.js + Supabase + Stripe project called acme"
- "give me a Stripe checkout and webhook that actually verify signatures"

It asks three questions (app name, Supabase real or mock, Stripe real or mock), generates
the tree, and checks the environment before reporting done.

## Manual edition vs paid edition

This is the manual workflow, the file checklist, the env rules and the self-score. The paid
**Stack Scaffold** edition by the same creator, WinSoftLabs, adds the two tested scripts
that do the mechanical part:

- `scaffold.ts` — writes the whole tree in one command, with overwrite safety
- `env-doctor.ts` — parses `.env`/`.env.local`, validates every variable, exits non-zero in
  real mode until it passes, and prints the report

Both are dependency-free and run as TypeScript on Node 22.6+. The paid edition is backed
by 20 tests, including a generated app that was verified with `next build`. Paid edition on Agensi: https://www.agensi.io/r/WINSOFTLABS30?to=/skills/fullstack-app-scaffold-supabase-stripe-starter ($9, one-time).

## Honest limits

- One stack: Next.js 15 app router + Supabase + Stripe. It is not a universal generator.
- It scaffolds; it does not design your product, schema or pricing.
- Mock mode is for development. Going live still means creating the Supabase project, the
  Stripe products and the webhook endpoint.
- The manual edition leans on the agent's judgment; the paid scripts make the output
  identical every run.

## License

MIT-0 — see `LICENSE`. Use it, modify it, redistribute it, no attribution needed.
