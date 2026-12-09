# RecoverIQ

AI-powered win-back campaigns for users who sign up but never convert.

**Live project presentation:** [View RecoverIQ Portfolio](https://apugouloma-oss.github.io/RecoverIQ/)

> Live AI generation needs API credits, which are paused at the moment. The portfolio walkthrough shows the live steps, then a campaign the app generated earlier.

## The problem

Businesses spend heavily on ads to get people to sign up, but many of those users never complete a first action, and nobody follows up. The acquisition spend is wasted, and a competitor often wins the customer by default. RecoverIQ closes that gap. It helps a business work out why a group of users dropped off and gives them ready-to-send messages to bring them back.

## What it does

A four-step workflow:

1. **Business profile**: describe the business, its industry, and what counts as a "converted" user (for example, "placed first order").
2. **Segment**: choose the group to recover: registered but never converted, used once then stopped, previously active but lapsed, checkout abandoned, uninstalled, or downgraded/cancelled.
3. **Drop-off analysis**: Claude diagnoses the likely reasons the segment left, the biggest "money left on the table" insight, how urgent recovery is, and which CRM signals to check. The response streams in live.
4. **Campaign generation**: pick a tone and an optional incentive, and get an email (three subject lines plus a body), an SMS under 160 characters, a WhatsApp message, and a multi-touch plan with timing and success metrics. Campaigns are saved to a history.

## Tech stack

- **Frontend:** Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui
- **Backend:** Next.js route handlers
- **Database and auth:** Supabase (Postgres, Auth, row-level security)
- **AI:** Anthropic Claude API (Claude Sonnet 4.6), streamed to the browser with server-sent events
- **Planned integrations:** Resend (email), Twilio (SMS), Stripe (billing)

## How it works

The browser calls Next.js route handlers, which call the Claude API and stream the result back token by token. Business profiles, segments and campaigns are stored in Supabase, and row-level security policies make sure each user can only read and write their own rows. The Anthropic API key is only used on the server and is never exposed to the browser.

## Data model

`users`, `businesses`, `segments`, `campaigns` (stores the analysis and the generated copy) and `sends`. A Postgres trigger creates the user's profile row automatically when they sign up.

## Status

Working prototype, run locally.

- **Implemented:** sign-up and login, business profile, the four-step campaign builder with streamed AI analysis and generation, saved campaign history, account settings.
- **Not yet configured or tested:** email sending (Resend), SMS sending (Twilio), subscription billing (Stripe).
- **Not yet done:** production deployment.
- **Live AI generation:** needs funded API credits, which are paused right now, so the portfolio walkthrough shows a previously generated campaign.

AI-generated copy should be reviewed by a person before it is sent to real customers.

## Getting started

**Prerequisites:** Node.js 18.17 or later, a Supabase project, and an Anthropic API key with credits.

### 1. Clone and install

```bash
git clone https://github.com/YOUR-USERNAME/recoveriq.git
cd recoveriq
npm install
```

### 2. Add environment variables

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
ANTHROPIC_API_KEY=
```

`NEXT_PUBLIC_SUPABASE_ANON_KEY` takes your Supabase publishable key (`sb_publishable_...`), and `SUPABASE_SERVICE_ROLE_KEY` takes your secret key (`sb_secret_...`).

### 3. Set up the database

In the Supabase SQL editor, create the five tables described under Data model, turn on row-level security with a policy on each table so users can only access their own rows, and add the sign-up trigger. A ready-to-run `schema.sql` file is on the roadmap.

### 4. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Engineering notes

A few problems solved along the way:

- **Sign-up race condition.** New users hit a foreign-key error when saving a business profile because their profile row did not exist yet. Fixed with a `security definer` Postgres trigger on `auth.users` that creates the row at sign-up.
- **Streaming reliability.** The first version of the client-side stream reader mishandled event boundaries and swallowed API errors. It now parses events correctly, stops cleanly at the end of the stream, and shows the real error message.
- **Configuration guard.** The AI routes check for a missing or placeholder API key and return a clear error instead of failing silently.

## Roadmap

- Connect Resend and Twilio so campaigns can be sent from uploaded contact lists
- Add Stripe subscription tiers
- Deploy to Vercel
- Add a ready-to-run `schema.sql` for one-step database setup
- Sync user lists from a CRM or product database to find churned segments automatically

## About

Built by Uloma, using Claude Code as the development assistant.
