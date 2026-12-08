# PêcheBoard

**Quand partir, où aller, quoi utiliser : une PWA de pêche en bateau pour le Bassin d'Arcachon.**
*A fishing companion PWA for boat anglers in the Arcachon Bay (France).*

Live: [pecheboard.vercel.app](https://pecheboard.vercel.app) · used by a small group of beta testers

## What it does
- **Fishing score (0-100) and fishing windows** for each day, combining weather, swell, tides, tidal coefficient and solunar periods.
- **Interactive tide curve**, coefficients computed locally (no paid tide API), 7-day forecast.
- **Spot map** (MapLibre GL, OpenFreeMap and IGN tiles) with spots coloured by the day's score.
- **Species guide**: which species to target today, with optimal conditions, lures and techniques.
- **AI fishing coach**: a streaming chat (Vercel AI SDK + Claude) whose system prompt is built from *live* data (tides, weather, solunar, top species for today's conditions). Per-user daily quota, sliding context window.
- **Catch journal** with conditions auto-filled, behind Supabase Auth and row-level security.
- **Push notifications** with a user-defined rule engine (wind, swell, cloud cover, hour range), sent by Supabase Edge Functions.
- **Offline-first PWA**: tides, coefficients and solunar data work without network.

## Stack
Next.js 16 (App Router) · React 19 · TypeScript (strict) · Tailwind CSS 4 · shadcn/ui · Vercel AI SDK · Claude · Supabase (Postgres, Auth, RLS, Edge Functions) · MapLibre GL · Recharts · Zustand · Vitest · Vercel

Running cost: 0 € / month (Open-Meteo, local tide and solunar computation, free tiers).

## Architecture
```
src/
  app/            routes (dashboard, carte, especes, journal, coach, moi) + API routes
  lib/scoring/    fishing score and fishing windows (unit-tested)
  lib/tides/      tide predictions and coefficient formula (unit-tested)
  lib/solunar/    sun and moon periods (unit-tested)
  lib/coach/      system prompt built from live conditions
  lib/notifications/  rule engine for alerts (unit-tested)
supabase/         SQL migrations and Edge Functions (morning / evening alerts)
```

## Run locally
```bash
npm install
cp .env.example .env.local   # Supabase + Anthropic keys
npm run dev
npm test
```

## How it was built
Built by [Baptiste Lacoste](https://www.linkedin.com/in/lacostebaptiste) with Claude Code, from a written spec ([`CLAUDE.md`](CLAUDE.md)) and sprint-by-sprint prompts ([`docs/claude-code-setup.md`](docs/claude-code-setup.md)). Contributions welcome.
