# Helpmate

HelpMate is a full-stack AI creation studio that blends multi‑modal generation tools (chat, code, image, video, and music) with subscription billing, usage metering, and a polished, responsive UI. It is built on the Next.js App Router stack with Clerk authentication, Prisma/MySQL persistence, and Stripe-powered monetization.

## Table of Contents
- [Overview](#overview)
- [Feature Highlights](#feature-highlights)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Database & Prisma](#database--prisma)
- [Running & Testing](#running--testing)
- [Stripe Webhooks](#stripe-webhooks)
- [Contributing](#contributing)

## Overview
Inside the authenticated dashboard users can:
- Chat with a GPT‑4‑class assistant, generate code snippets, and brainstorm ideas.
- Create high-resolution imagery (Stable Diffusion 3.5 via Replicate), render short video clips, and synthesize background music.
- Track remaining free credits and upgrade to Helpmate Pro for unlimited generations via Stripe checkout.

The public landing page showcases the product story, testimonials, tech stack, and clear CTAs to onboard new users.

## Feature Highlights
- **Multi-modal AI workspace** – Five dedicated tools (`conversation`, `code`, `image`, `video`, `music`) share a consistent UI shell and validation layer.
- **Usage metering with free tier** – API calls are counted per user and capped via `UserApiLimit`, encouraging upgrades once the free quota is exhausted.
- **Clerk authentication & middleware** – App and API routes are gated automatically, with the landing page and webhooks exposed publicly.
- **Stripe subscriptions** – Checkout, billing portal, and webhook handlers keep `UserSubscription` records in sync for Helpmate Pro.
- **Responsive, accessible UI** – Built with Tailwind CSS, shadcn/ui components, Radix primitives, and Lucide icons for a cohesive experience.

## Tech Stack
| Layer | Technology |
| --- | --- |
| Framework | Next.js 14 (App Router), React 18, TypeScript |
| Styling | Tailwind CSS, shadcn/ui, Radix UI, clsx/tailwind-merge |
| Auth | Clerk (middleware + client hooks) |
| AI Providers | RapidAPI (GPT-4 Turbo chat), Replicate (Stable Diffusion 3.5), OpenAI SDK (optional) |
| Backend | Next.js Route Handlers, Prisma ORM, MySQL |
| Payments | Stripe Checkout, Billing Portal, Webhooks |
| Tooling | Prisma Client, React Hook Form + Zod, Axios, Zustand, React Hot Toast |

## Project Structure
```
Helpmate-main/
├── app/                      # Next.js App Router
│   ├── (landing)             # Public marketing site
│   ├── (dashbord)            # Authenticated dashboard + tool routes
│   └── api/                  # Route handlers (AI tools, Stripe, webhooks)
├── components/               # UI, layout, landing blocks, modals
├── hooks/                    # Client-side state (e.g., Pro modal)
├── lib/                      # Prisma, Stripe, utility helpers, rate limits
├── prisma/                   # Prisma schema
├── public/                   # Static assets (logos, API badges)
├── constants.ts              # Shared config (tool list, limits)
├── middleware.ts             # Clerk-powered route protection
└── package.json              # Scripts & dependencies
```

## Getting Started
### Prerequisites
- Node.js 18.17+ (Next.js 14 requirement)
- npm 9+ (or pnpm/yarn if you prefer)
- A MySQL database (PlanetScale, Neon, Railway, local, etc.)
- Stripe account with a test product, Clerk tenant, Replicate API token, and RapidAPI GPT key

### Installation
```bash
git clone https://github.com/<you>/Helpmate-main.git
cd Helpmate-main/Helpmate-main
npm install
cp .env.example .env    # create if it does not exist
```

## Environment Variables
Create a `.env` file in the project root and populate the following keys (remove quotes):

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_APP_URL` | Base URL used for Stripe return links (e.g., `http://localhost:3000`) |
| `DATABASE_URL` | Prisma connection string for MySQL |
| `DIRECT_URL` | Direct connection URL for Prisma migrations (optional but recommended) |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `CLERK_SECRET_KEY` | Clerk secret key for server-side SDK |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL` / `NEXT_PUBLIC_CLERK_SIGN_UP_URL` | Custom auth routes (optional) |
| `REPLICATE_API_TOKEN` | Token for Stable Diffusion runs |
| `RAPID_API_KEY` | RapidAPI key for GPT-4 Turbo completions (update the conversation route to read from this) |
| `STRIPE_API_KEY` | Secret key for Stripe SDK |
| `STRIPE_WEBHOOK_SECRET` | Signing secret from `stripe listen` |

> Tip: keep `.env` out of version control—`.gitignore` already excludes it.

## Database & Prisma
1. Update `prisma/schema.prisma` if needed (defaults to MySQL).
2. Create the schema in your database:
   ```bash
   npx prisma db push
   ```
3. Generate the Prisma client (also runs automatically after install):
   ```bash
   npx prisma generate
   ```

## Running & Testing
- Start the development server:
  ```bash
  npm run dev
  ```
- Production build:
  ```bash
  npm run build && npm run start
  ```
- Linting:
  ```bash
  npm run lint
  ```

## Stripe Webhooks
In one terminal:
```bash
stripe listen --forward-to localhost:3000/api/webhook
```
Copy the displayed `whsec_***` value into `STRIPE_WEBHOOK_SECRET`. This keeps `UserSubscription` rows in sync with Stripe events.

## Contributing
1. Fork and create a feature branch.
2. Keep PRs focused—include screenshots or Looms for UI changes.
3. Run `npm run lint` and ensure Prisma migrations are committed when schema changes.

## License
This project currently has no explicit license. Add one (MIT, Apache-2.0, etc.) before distributing binaries or accepting outside contributions.
