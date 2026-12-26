# Mazaj

A budgeting app for people whose income does not arrive on the first of the month.

Most budgeting apps assume a salary: a fixed amount on a fixed day, divided into categories. Freelancers and founders do not live like that. Money lands when an invoice clears, tax is owed later in one lump, and a good month has to carry a bad one. Mazaj starts from that life instead.

![The dashboard with the island open and the assistant answering](docs/screenshots/island.jpg)

## How it works

You say what you usually earn and list the bills that leave every month. What is left is split into envelopes by share rather than by fixed amount, so the envelopes grow and shrink with whatever actually arrived.

When you overspend one envelope, the app tells you which other envelope to take from, in a fixed order that never touches the tax reserve or money you owe. Tax is set aside before it is due, savings goals move their dates as you fund them, and debt is paid down on a visible schedule.

![The rebalance screen: which envelope gives first, in a fixed order](docs/screenshots/rebalance.jpg)

## The island

The header is one black pill at the top of every screen. It says the single most important thing about your money right now, picked from eight competing signals in a fixed order: money already lost, then money about to leave, then the shape of the rest of the month, then good news.

```
Groceries over by 120 DH
Rent in 2 days
180 DH free today
All good today
```

Click it, or press Command K, and the pill grows into an assistant you can ask about your money in plain words. It answers only from figures the app has already computed, and anything that would change your money is shown for confirmation first.

## Engineering

**A pure money engine.** Everything in `src/lib/budget/` is plain TypeScript with no React, no network and no DOM. It takes facts from the database and returns numbers. 123 tests pin every figure, because a change that moves a number is a change to someone's money. The same layer is what lets the app keep working offline.

**The app.** Next.js 16 App Router, React 19, TypeScript strict, Tailwind CSS v4, shadcn/ui and Framer Motion. Twelve screens, a dashboard of 19 draggable widgets built on dnd-kit, a six step onboarding that asks about your life rather than percentages, and an eight stop guided tour.

**Data.** Supabase Postgres with row level security on every table, Supabase Auth with email and Google, TanStack Query for caching, react-hook-form with Zod for every form, Recharts for the charts.

**Platforms.** Installable PWA with an offline shell (Serwist), plus Capacitor projects for iOS and Android.

**The assistant.** A server route talks to the language model, so the API key never reaches the browser. Voice input uses the browser's own speech API, with no audio upload.

## Run it locally

```bash
npm install
cp .env.example .env.local   # add your Supabase URL, anon key and model API key
npm run dev                  # http://localhost:3000
npm test                     # the 123 money engine tests
```

Database migrations live in `supabase/migrations`.
