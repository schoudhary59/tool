# Toolflow — AI Tool Selection Engine + Workflow Builder

A production-ready Next.js SaaS. Users type a goal, get ranked AI tool recommendations, and step-by-step workflows to execute it.

**Live demo stack:** Next.js 16 · TypeScript · Tailwind CSS v4 · Supabase · Vercel

---

## Features

- **Goal input hero** — type any goal, get tool + workflow recommendations in <1s
- **30 AI tools seeded** — with categories, pricing, tags, ratings
- **10 curated workflows** — with per-step prompts, tools, time estimates
- **Tool directory** — filter by category, pricing, search
- **Workflow library** — filter by difficulty, tag, search
- **Google OAuth** — sign in, save tools/workflows to dashboard
- **Save feature** — bookmarks persisted in Supabase
- **User dashboard** — saved tools and workflows in one place

---

## Quick start

```bash
git clone <your-repo>
cd toolflow
npm install
cp .env.example .env.local   # fill in Supabase credentials
npm run dev                   # http://localhost:3000
```

---

## Supabase setup

1. Create a project at [supabase.com](https://supabase.com)
2. **SQL Editor → New Query** — paste and run `supabase/schema.sql`
3. **Authentication → Providers → Google** — enable and paste your Google OAuth credentials
4. Copy your project URL and keys into `.env.local`

### Google OAuth credentials (Google Cloud Console)

1. [console.cloud.google.com](https://console.cloud.google.com) → New project → APIs & Services → Credentials
2. Create **OAuth 2.0 Client ID** (Web application)
3. Authorised redirect URI: `https://<your-supabase-ref>.supabase.co/auth/v1/callback`
4. Paste Client ID + Secret into Supabase → Authentication → Providers → Google

---

## Deploy to Vercel

```bash
npm i -g vercel && vercel
```

Or: [vercel.com/new](https://vercel.com/new) → import repo → add env vars → deploy.

**Required env vars on Vercel:**

| Variable | Where to find it |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase → Settings → API |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase → Settings → API |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase → Settings → API |
| `NEXT_PUBLIC_APP_URL` | Your Vercel URL e.g. `https://toolflow.vercel.app` |

**After deploy — add these to Supabase:**

- Authentication → URL Configuration → Site URL: `https://your-app.vercel.app`
- Redirect URLs: `https://your-app.vercel.app/api/auth/callback`

---

## Project structure

```
app/
  page.tsx                  ← Homepage (hero + featured tools + workflows)
  auth/page.tsx             ← Google OAuth sign in
  dashboard/page.tsx        ← Saved tools + workflows (auth required)
  tools/page.tsx            ← Tool directory with filters
  tools/[slug]/page.tsx     ← Tool detail page
  workflows/page.tsx        ← Workflow library with filters
  workflows/[slug]/page.tsx ← Step-by-step workflow execution
  api/recommend/route.ts    ← POST: goal → ranked tools + matched workflows
  api/tools/route.ts        ← GET: tool listing with filters
  api/tools/[slug]/route.ts ← GET: single tool
  api/workflows/route.ts    ← GET: workflow listing
  api/workflows/[slug]/route.ts ← GET: single workflow
  api/save/route.ts         ← POST/DELETE/GET: save to Supabase
  api/auth/callback/route.ts ← OAuth exchange

lib/
  recommendation-engine.ts  ← Rule-based scoring (no AI API needed)
  data/tools.ts             ← 30 AI tools seed data
  data/workflows.ts         ← 10 curated workflow seed data
  supabase/client.ts        ← Browser Supabase client
  supabase/server.ts        ← Server Supabase client
  supabase/middleware.ts    ← Session refresh

components/
  HeroInput.tsx             ← Main interactive goal input
  ToolCard.tsx              ← Tool card with save button
  WorkflowCard.tsx          ← Workflow card with save button
  ui/Button.tsx, Badge.tsx, Card.tsx, StarRating.tsx, SaveButton.tsx
  layout/Navbar.tsx, NavClient.tsx, Footer.tsx

supabase/schema.sql         ← profiles, saved_items, user_activity + RLS
middleware.ts               ← Supabase session refresh on every request
```

---

## Recommendation engine

`lib/recommendation-engine.ts` — pure TypeScript, no AI API calls needed:

1. **Keyword detection** maps goal text → categories (video, writing, coding…)
2. **Scoring** ranks each tool by tag match, category match, name match, rating
3. **Workflow match** finds workflows by goal-field + tag overlap

~5ms per request. Ready to layer in a Claude/GPT re-ranking call post-MVP.

---

## Adding tools and workflows

**Tool** — add to `lib/data/tools.ts`:
```ts
{
  id: "31", name: "Tool Name", slug: "tool-name",
  description: "...", website_url: "https://...",
  pricing_model: "freemium", tags: ["writing"],
  categories: ["Writing"], skill_level: ["beginner"],
  avg_rating: 4.5, review_count: 100,
  is_featured: false, is_active: true,
  created_at: new Date().toISOString(),
}
```

**Workflow** — add to `lib/data/workflows.ts` with a `steps` array.

---

## Scripts

```bash
npm run dev    # development server
npm run build  # production build
npm run start  # production server
npm run lint   # ESLint
```
