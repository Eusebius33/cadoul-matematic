# Profa Eficientă — Waitlist

Pre-launch waitlist landing page for Profa Eficientă. Dark, "mysterious reveal"
design matching the main app's palette/typography, Romanian copy, built
mobile-first for traffic arriving from social links. Three signup paths:

- **Gratuit** — free waitlist, email only.
- **VIP** — email + phone, gated behind a real one-time **50 RON payment via
  Stripe Checkout** (with an auto-generated Stripe invoice).
- **Cancelaria de pe WhatsApp** — phone-only interest form for the teacher
  WhatsApp group, in the hero.

Every submission (free signup, confirmed VIP payment, WhatsApp request)
sends a formatted HTML notification email to the site owner.

## Stack

- **Backend:** Flask (serves the page + a small JSON API).
- **Frontend:** React, loaded via CDN (`react`/`react-dom` UMD builds) and
  written with `React.createElement` instead of JSX — so there's no Babel
  transform in the browser and no Node build step. React only mounts the two
  interactive form islands (`#waitlist-root-free`, `#waitlist-root-vip`);
  everything else is plain server-rendered HTML for fast first paint and so
  it's crawlable without executing JS.
- **Styling:** hand-authored CSS in `static/css/styles.css`, using the exact
  color tokens (`slate-950/900/800`, `cyan-500` `#06b6d4`, Outfit + Inter)
  pulled from the real app's templates, rather than the `cdn.tailwindcss.com`
  runtime compiler. That CDN script is explicitly flagged by Tailwind as not
  meant for production (it recompiles styles in-browser on every load), which
  fights the "fast-loading, mobile-first, social-traffic" requirement here. If
  you'd rather have literal Tailwind utility classes, swap in a real Tailwind
  build (`npx tailwindcss -i ... -o ...`) — the design tokens in `:root` map
  1:1 to the Tailwind scale so the visual result is identical either way.
- **Storage:** Supabase (hosted Postgres). See [Storage](#storage--supabase)
  below for why, and the trade-offs of the alternatives.
- **Payment:** Stripe Checkout (hosted, redirect-based — card data never
  touches this server) for the VIP fee, confirmed via a Stripe webhook.
- **Email:** Resend (HTTP API), for both the owner-facing "you got a new
  signup" notifications and the customer-facing invoice/receipt email. Not
  SMTP — see [Email notifications](#email-notifications--resend) for why.
- **Deploy target:** Render (free web service).

Every third-party integration (Supabase, Stripe, Resend) follows the same
pattern: fully wired and correct, but gracefully inactive — logging what it
would have done instead of crashing — until you add its real credentials.
That means the whole app runs and is testable end-to-end with zero external
accounts, and each integration goes live the moment you add its keys.

## Project structure

```
app.py                       Flask app: routes, Stripe/Supabase/Resend glue
requirements.txt
.env.example                 copy to .env for local dev
templates/index.html         page shell, SEO/OG tags, static content
templates/vip_success.html   post-payment thank-you page (Stripe redirects here)
templates/legal.html         shared Termeni/Confidențialitate template
static/css/styles.css        design tokens + all styling/animation
static/js/app.js             reveal/parallax/tilt + React form islands
static/images/                og-image.png, favicon.svg
content/testimonials.json    social-proof quotes — edit this, not the HTML
content/legal.json           Terms/Privacy copy — edit this, not the HTML
supabase/schema.sql          run once in the Supabase SQL editor
scripts/generate_og_image.py regenerates static/images/og-image.png
render.yaml                  optional Render Blueprint
.github/workflows/keepalive.yml   backup cron ping (see UptimeRobot note below)
```

## Run locally

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # leave SUPABASE_* blank for now
python3 app.py                # http://localhost:5000
```

With everything in `.env` left blank, the whole app runs in dry-run mode:
signups are appended to gitignored local `.jsonl` files instead of Supabase,
the VIP form shows a clean "payment not available yet" message instead of
calling Stripe, and notification emails are just logged to the console
(tagged `[DEV MODE - ...]`) instead of sent via Resend. Test the full flow
end-to-end before creating any of the three accounts.

## Storage — Supabase

You asked for a recommendation between a hosted form backend, Supabase, or a
serverless endpoint. Here's the trade-off, and why the build defaults to
Supabase:

| Option | Pros | Cons |
|---|---|---|
| **Supabase (chosen)** | Free tier, doesn't expire. Table Editor in the dashboard gives you a spreadsheet view of signups with zero admin UI to build. Real Postgres if you outgrow it. | Free projects **pause after ~7 days with no API activity** — mitigated here: `/health` pings Supabase too, and the keep-alive cron (below) hits `/health` every 10 minutes, so as long as the cron is running the project never goes idle long enough to pause. |
| Postgres via SQLAlchemy (your app's existing pattern) | Consistent with `models.py` in the main app. | Render's **free** Postgres expires after 90 days and must be recreated — a bad fit for a waitlist that might run longer than that. |
| Hosted form backend (Formspree etc.) | Zero backend code. | Submissions land in email/a spreadsheet, not a queryable table; hard to break down free vs. VIP counts; doesn't really use the Flask backend you asked for. |

**Setup:**

1. Create a free project at [supabase.com](https://supabase.com).
2. Project → SQL Editor → New query → paste and run `supabase/schema.sql`.
3. Project Settings → API → copy the **Project URL** and the **`service_role`
   secret key** (not the `anon`/`public` key).
4. Set them as `SUPABASE_URL` and `SUPABASE_SERVICE_KEY` (locally in `.env`,
   on Render as environment variables — see below).

The service role key only ever lives server-side in `app.py`; the browser
never sees it. Row Level Security is enabled on both tables with **no**
policies, so the `anon` key (if it ever leaked) can't read or write them
either — only the service role key, held by the backend, can.

`schema.sql` creates two tables: `waitlist_signups` (free + paid-VIP rows,
with `phone`, `stripe_session_id`, `amount_paid_ron` columns used only for
VIP) and `whatsapp_signups` (phone-only, for the "Cancelaria de pe WhatsApp"
form). If you already ran an earlier version of this file, re-running it is
safe — the new columns/table are added with `if not exists`, nothing existing
is touched.

## Payment — Stripe (VIP, 50 RON)

VIP access costs a one-time **50 RON**, collected via **Stripe Checkout**:
the browser is redirected to a Stripe-hosted payment page (card entry, 3D
Secure, and PCI compliance are entirely Stripe's problem, never touching this
server, checkout page in Romanian via `locale="ro"`), then back to
`/vip-success` for a thank-you page. Stripe also auto-generates an
**invoice** (`invoice_creation` is enabled on the Checkout Session, in
Romanian) — a genuine Stripe-issued invoice, not a fabricated one. If your
business needs full Romanian e-Factura/ANAF compliance beyond what Stripe
issues, that's a separate accounting integration outside what this build (or
Stripe alone) provides.

The actual signup is only recorded in Supabase — and both notification
emails only sent — once Stripe **confirms** payment via webhook. The
`/vip-success` redirect is just the user-facing thank-you page; it doesn't
depend on the visitor's browser successfully making it back to your site,
so a closed tab mid-redirect can't lose a paid signup.

**Invoice delivery — two independent paths, so it doesn't depend on a Stripe
Dashboard setting this app can't verify from here:**
- `send_email()` in `app.py` emails the payer directly (via the same Resend
  setup as the owner notifications) with a "Descarcă factura" button.
- `/vip-invoice/<session_id>` lets them download it straight from your site
  (also linked from `/vip-success`) — it redirects to Stripe's PDF, looked
  up live each time rather than stored, so there's no schema/DB entry for it
  and nothing to go stale.

**Setup:**

1. Create a [Stripe](https://stripe.com) account (Romania is supported).
2. Dashboard → Developers → API keys → copy the **test** secret key
   (`sk_test_...`) while you're testing. Set it as `STRIPE_SECRET_KEY`.
3. Dashboard → Developers → Webhooks → **Add endpoint** →
   `{SITE_URL}/api/stripe-webhook` → select event `checkout.session.completed`
   → copy the **Signing secret** → set as `STRIPE_WEBHOOK_SECRET`.
   (For local testing, use the [Stripe CLI](https://stripe.com/docs/stripe-cli):
   `stripe listen --forward-to localhost:5000/api/stripe-webhook` prints a
   local webhook secret you can use instead.)
4. Test the flow with Stripe's test card `4242 4242 4242 4242`, any future
   expiry date, any CVC, any postal code.
5. When ready to take real money: switch both keys to their `sk_live_...` /
   live-mode webhook equivalents. Nothing else in the code changes.

## Email notifications — Resend

Every email this app sends — the "new signup" notifications (free/WhatsApp/
VIP) and the customer-facing invoice/receipt email — goes through
**Resend's HTTP API**, not SMTP.

**Why not SMTP** (this app briefly used Gmail SMTP): Render's free web
services block outbound traffic to SMTP ports 25/465/587 entirely, as of
[a September 2025 platform change](https://render.com/changelog/free-web-services-will-no-longer-allow-outbound-traffic-to-smtp-ports).
Confirmed here the hard way — a real deployed webhook call silently failed
to send (correct code, correct credentials, worked fine from a non-Render
environment) purely because the connection itself was blocked at the
network level. There's no code fix for that; only a paid Render instance or
a transport that isn't SMTP. Resend sends over plain HTTPS, which isn't
blocked on any tier.

**Setup:**

1. Free account at [resend.com](https://resend.com) → dashboard gives you a
   working API key immediately, no domain verification needed to start
   (uses their shared `onboarding@resend.dev` sender — fine for low volume).
2. Set `RESEND_API_KEY` to that key, and `NOTIFY_EMAIL` to the inbox that
   should receive signup notifications (yours).
3. Once you're sending real volume, verify your own domain in Resend and
   point `RESEND_FROM_EMAIL` at an address on it — the shared sender is
   rate-limited and less deliverable long-term. (This project uses a
   verified domain already: `RESEND_FROM_EMAIL=Cadoul Matematic
   <facturi@webcrew.tech>` — the "Display Name <email>" format is valid.)
4. `reply_to` is set to `NOTIFY_EMAIL` on every email `send_email()` sends
   (`app.py`), regardless of the `from` address — so if `facturi@webcrew.tech`
   isn't a real inbox anyone reads, a customer hitting Reply still lands
   somewhere you'll see it instead of bouncing silently.

**Free plan limits, worth knowing before they surprise you:** 3,000
emails/month, capped at **100/day**, one verified domain, 30-day log
retention. The daily cap is the one that bites first — a burst of VIP
signups past 100 in a day means later ones fail, not queue. That failure is
safe (see below), but silent: nothing shows it to you except Resend's own
dashboard logs, so if a day's numbers look off, check there before assuming
the code is wrong. Consider paid Resend tiers once volume is real.

**Failure handling:** `send_email()` wraps the actual Resend API call in its
own try/except and only logs on failure — verified against the installed
SDK's source (`resend/request.py`): it raises on any non-200 response
(auth errors, validation errors, the 100/day cap, all of it), and that
raise is caught right there and never propagates. Concretely: a failed
send can't turn into a non-2xx response from `/api/stripe-webhook`, so it
can't trigger a Stripe retry or put a paid signup's DB record at risk —
the payment and the notification email are already decoupled failure
domains by construction.

## Deploy to Render

1. Push this repo to GitHub.
2. Render dashboard → **New +** → **Web Service** → connect the repo.
3. Runtime: Python 3. Build command: `pip install -r requirements.txt`.
   Start command: `gunicorn app:app`. Plan: **Free**.
4. Add environment variables (Settings → Environment):
   - `SITE_URL` — your Render URL once known, e.g.
     `https://profa-eficienta-waitlist.onrender.com` (used for canonical link
     + Open Graph tags; update it once Render assigns your final URL).
   - `SUPABASE_URL`, `SUPABASE_SERVICE_KEY` — from the Supabase steps above.
   - `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` — from the Stripe steps
     above (remember to point the webhook at your real Render URL, not
     localhost).
   - `RESEND_API_KEY`, `NOTIFY_EMAIL`, and optionally `RESEND_FROM_EMAIL` —
     from the Resend steps above. Remove the old `SMTP_*` vars if you had
     set them; they're no longer read.
5. Health check path: `/health` (already set in `render.yaml` if you use the
   Blueprint route instead — **New +** → **Blueprint** → point at this repo).
6. Deploy. First build takes a minute or two.

### Stopping cold starts

Render's free plan sleeps a web service after 15 minutes of no traffic; the
next visitor pays a ~30-50s wake-up cost.

**Primary fix — UptimeRobot** (or cron-job.org), not GitHub Actions: a
dedicated external pinger hitting `/health` every 5 minutes. This is
deliberately *not* the GitHub Actions workflow — real run history on this
project showed GitHub's scheduled-workflow cron landing 1-3 **hours** apart
instead of every 10 minutes, a documented GitHub limitation on low-activity
repos, not something fixable by editing the cron expression. A dedicated
uptime service doesn't have that problem.

Setup (~2 minutes, no repo secrets or code):
1. Free account at [uptimerobot.com](https://uptimerobot.com).
2. Add New Monitor → Type: HTTP(s) → URL: `{your Render URL}/health` →
   Interval: 5 minutes → Save.

That's it. Bonus: its dashboard shows uptime % and response time, and can
email/SMS you if the service ever actually goes down (not just sleeping).

**Backup — `.github/workflows/keepalive.yml`**, left in the repo as
redundancy in case the external pinger is ever paused, not as the primary
mechanism. To enable it: repo **Settings → Secrets and variables → Actions →
New repository secret**, name `RENDER_URL`, value your deployed URL (with or
without a trailing slash, both work). Given the timing unreliability above,
treat any pings it does land as a bonus, not a guarantee — Supabase pausing
protection (`/health` also touches Supabase) still benefits from whatever
runs do land, even on an inconsistent schedule.

## Editing content

- **Testimonials:** edit `content/testimonials.json`. It ships with
  bracketed placeholders (`[Nume Prenume]`, etc.) on purpose — real quotes
  should read as genuine, not be invented. Add real ones there whenever
  you have them.
- **OG preview image:** `static/images/og-image.png`, regenerate via
  `python3 scripts/generate_og_image.py` after editing the script, or replace
  the PNG directly with a real screenshot/design (keep it 1200×630).
- **Copy/headline:** `templates/index.html` — all text is plain Romanian
  copy in the markup, no i18n system on this standalone page.

## Notes on the API

All three POST routes validate server-side regardless of client-side checks,
have a hidden honeypot field (`hp_field` — deliberately not named `company`/
`website`, which browser autofill recognizes and can fill in on a real
visitor, silently dropping their signup) for basic bot resistance, and share
a simple in-memory per-IP rate limit (20 requests/minute) — good enough for
a single free-tier instance; it resets on redeploy and isn't meant to
survive a real attack.

- `POST /api/waitlist` — free tier only (`{"email", "tier": "free", "source"}`).
  A `tier: "vip"` here is rejected on purpose; VIP goes through checkout.
  Duplicate email → friendly "already on the list", not an error.
- `POST /api/vip-checkout` — `{"email", "phone", "source"}` → creates a
  Stripe Checkout Session, returns `{"url": "..."}` for the browser to
  redirect to. Nothing is recorded yet at this point.
- `POST /api/stripe-webhook` — Stripe calls this, not the browser. Verifies
  the signature, and on `checkout.session.completed` records the paid VIP
  signup and sends the notification email. This is the authoritative write.
- `POST /api/whatsapp` — `{"phone", "source"}` for the WhatsApp-group
  interest form. Phone numbers are normalized (accepts `07...`, `+407...`,
  `0040 7...`) before the uniqueness check, so formatting differences don't
  create duplicate rows.
- `GET /vip-success?session_id=...` — where Stripe redirects after payment;
  purely a thank-you page, re-verifies the session with Stripe to decide
  which message to show.
