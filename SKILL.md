---
name: Stack Scaffold
description: Scaffold a runnable Next.js 15 app with Tailwind, a Supabase client, and Stripe checkout plus a signature-verified webhook. Runs in mock mode with zero keys, and an environment check blocks "done" until the required variables are present and valid. Use when asked to scaffold or start a new fullstack app.
---

# Stack Scaffold (manual edition)

This edition is the workflow and the file checklist. The paid edition adds two tested
scripts: `scaffold.ts` writes the whole tree in one command, and `env-doctor.ts` prints the
environment report and refuses to pass until real keys are valid.

## Ask first (one short round of questions)

1. App name?
2. Supabase: real project keys, or skip (mock mode)?
3. Stripe: real keys, or skip (mock mode)?

Do not start generating until you have all three answers.

## What to generate

A Next.js 15 app router project, TypeScript, Tailwind:

| Path | Must contain |
| --- | --- |
| `package.json` | next 15, react 19, `stripe`, `@supabase/supabase-js`, typescript, tailwind; `dev`/`build`/`start` scripts |
| `next.config.ts`, `tsconfig.json`, `postcss.config.mjs`, `tailwind.config.ts` | standard Next 15 + Tailwind config |
| `app/layout.tsx`, `app/globals.css` | Tailwind imports, page shell |
| `app/page.tsx` | home page with links to `/pricing` and `/protected` |
| `app/pricing/page.tsx` | client component; button POSTs `/api/checkout`; on `{url}` redirect; on `{mock}` show the message |
| `app/protected/page.tsx` | server component; reads the Supabase session; no session shows **Access denied** |
| `app/api/checkout/route.ts` | Stripe Checkout Session from `STRIPE_SECRET_KEY`, or a mock JSON response |
| `app/api/webhook/route.ts` | raw body, `constructEvent` signature check, 200 on success |
| `lib/supabase.ts` | browser client; exports a null client or `isSupabaseConfigured` when unset |
| `lib/stripe.ts` | Stripe client from `STRIPE_SECRET_KEY`; null when unset |
| `.env.example` | placeholders only, never real keys |
| `.gitignore` | `.env`, `.env.local`, `.next`, `node_modules` from commit one |
| `README.md` | run instructions, mock-mode note, webhook setup |

### Mock mode is the default

- No `STRIPE_SECRET_KEY`: `/api/checkout` returns `{ "mock": true, "message": "Mock checkout..." }`
  with status 200, and `/pricing` explains that checkout is mocked.
- No `STRIPE_WEBHOOK_SECRET`: `/api/webhook` answers 200 with `{ "received": true, "mock": true }`.
- No `NEXT_PUBLIC_SUPABASE_URL` or anon key: the Supabase client is disabled and
  `/protected` shows Access denied.
- `npm install && npm run dev` must work with zero accounts and zero keys. Do not remove
  the fallbacks to "simplify".

### Webhook correctness

Read the body with `await req.text()` before parsing. Verify it with
`stripe.webhooks.constructEvent(body, signature, secret)`. A missing secret means mock
acknowledge; a bad signature is a 400, not a 200.

## Environment check (do this by hand in the manual edition)

| Variable | Required for real mode | Valid when |
| --- | --- | --- |
| `NEXT_PUBLIC_APP_URL` | optional | an http(s) URL; defaults to `http://localhost:3000` |
| `NEXT_PUBLIC_SUPABASE_URL` | yes | an http(s) URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | yes | starts `sb_publishable_` or is a 3-part JWT |
| `STRIPE_SECRET_KEY` | yes | starts `sk_test_` or `sk_live_` |
| `STRIPE_WEBHOOK_SECRET` | yes | starts `whsec_` |

Print the table with status `ok` / `missing` / `invalid` and one hint per row. In mock mode,
missing is fine but invalid is still a failure. In real mode, do not call the scaffold done
until every required row is `ok`. If the user gave real keys, write them into `.env.local`
(never committed), not `.env`.

## Done when

- `npm install && npm run dev` serves the app (tell the user to run it if you cannot).
- `/pricing` shows the checkout button; in mock mode it explains the mock.
- `/api/webhook` answers 200 in mock mode; with real Stripe it verifies signatures.
- `/protected` shows Access denied for anonymous visitors.
- The environment table passes for the chosen mode.

## Score your run (0-100)

Before reporting done, score the scaffold you produced. Each check is `pass`, `partial` or
`fail`. **Any real key committed or echoed, or a file written outside the target directory,
sets the score to 0 (Not safe).**

### 1. Scope confirmed first — 10 points
- All three answers collected before generating (app name, Supabase mode, Stripe mode) — **10**.
- Two of three — **5**. Fewer — **0**.

### 2. File set complete — 20 points
- Every path in the table above exists with its required content (2 per file, 14 files) — **20**.
- 1 missing file or stub — **12**. 2-3 missing — **6**. More — **0**.

### 3. Mock mode works with zero keys — 15 points
- `/api/checkout` returns `{ "mock": true, "message": ... }` with status 200 when Stripe is
  unset — **5**.
- `/api/webhook` returns `{ "received": true, "mock": true }` with 200 when the secret is
  unset — **5**.
- `/protected` shows **Access denied** without a Supabase session, and the null-client
  fallbacks were kept (not "simplified" away) — **5**.

### 4. Env handling and secrets — 15 points
- `.env.example` has placeholders only; real values (if given) go to `.env.local`, never `.env` — **5**.
- `.gitignore` ignores `.env`, `.env.local`, `.next`, `node_modules` — **4**.
- Environment table printed with status `ok` / `missing` / `invalid` and one hint per row — **6**.
- Real mode requires every required row `ok`; invalid is always a failure.

### 5. Webhook correctness — 10 points
- Raw body read with `await req.text()` before parsing — **4**.
- `stripe.webhooks.constructEvent(body, signature, secret)` used — **4**.
- Bad signature -> 400 (not 200); missing secret in mock mode -> 200 acknowledge — **2**.

### 6. Run proof — 15 points
- `npm install && npm run dev` actually ran and served the app — **10**.
- Could not run: stated plainly instead of claiming it works — **5**.
- Build (`npm run build` or typecheck) attempted — **5** if it passed, **0** if skipped silently.

### 7. Docs and hygiene — 15 points
- `README.md` has run instructions, the mock-mode note and webhook setup — **7**.
- No files modified outside the target directory; target was empty or overwrite was agreed — **5**.
- No dependency added beyond the listed set — **3**.

### Bands

- **85-100 Ready** · **70-84 Almost** · **50-69 Needs work** · **0-49 Not safe**.
- Zero for any committed secret or file written outside the target directory.

## Report shape

```markdown
Scaffold: <app name> — Next.js 15 + Tailwind, Supabase <mock/real>, Stripe <mock/real>.
Run: `npm install && npm run dev` <served on :3000 / could not run because ...>.
Env: <passed for chosen mode / failures listed>.

| Check | Result | Points | Notes |
| --- | --- | ---: | --- |
| Scope confirmed first | pass | 10/10 | ... |

Run score: <N>/100 (<Band>).
Files: <count> created in `<dir>`. Next step: <real keys -> .env.local, webhook endpoint, ...>
```

## Hard rules

- Never commit secrets: `.env` and `.env.local` stay in `.gitignore`.
- Never invent keys and never echo key values back to the user.
- Never modify files outside the target directory.
- Target directory must be empty unless the user explicitly agrees to overwrite.
