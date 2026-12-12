# CrateDig — STACK.md

> Music discovery app for DJs — roll dice, discover via YouTube Music, create playlists.
> Last updated: 2026-02-28

**Split-stack:** Next.js on Vercel (pages, auth, DB) + FastAPI on Render (YouTube Music ops). ytmusicapi is Python-only.

## Services & Env Vars

### Vercel (Frontend) — 5 vars

| Service | Purpose | Env Var(s) |
|---------|---------|------------|
| Google Cloud | OAuth (YouTube + login) + YouTube Data API v3 | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
| Neon | PostgreSQL (libraries, tokens, rolls) — shared with backend | `DATABASE_URL` |
| — | Cookie session signing | `SESSION_SECRET` |
| — | FastAPI backend URL | `NEXT_PUBLIC_API_URL` (`https://cratedig-api.onrender.com`) |

### Render (Backend) — 2 vars

| Var | Purpose |
|-----|---------|
| `DATABASE_URL` | Same Neon DB as frontend |
| `FRONTEND_URL` | Vercel URL (for CORS) |

**Auth:** Google OAuth directly (NO Clerk/Supabase) — YouTube OAuth IS the login, cookie-based session.

## Brand

Dark Vinyl — black #0A0A0A bg, orange #F97316 accent, Bebas Neue + JetBrains Mono.

## Gotchas

| Gotcha | Fix |
|--------|-----|
| Render free tier cold start ~50s | First request after inactivity is slow |
| asyncpg strips `sslmode`/`channel_binding` | Backend `main.py` strips these before creating pool |
| ytmusicapi needs token as temp file | `build_ytmusic()` writes to temp file, passes to YTMusic(), deletes |
| ytmusicapi `create_playlist` 401 with web OAuth | Use YouTube Data API v3 REST calls instead |
| Google OAuth redirect URIs must be explicit | Add both `localhost:3005` and `crate-dig-two.vercel.app` callbacks |
| Render GitHub App needs explicit repo access | GitHub Settings → Installations → Render → Configure |
| History save can fail silently | Always check `res.ok` on secondary fetch calls |
| `@neondatabase/serverless` tagged template only | Use `` sql`...` `` syntax, not `sql("...", [])` |

## Deployment

```bash
# Frontend (Vercel) — auto-deploys on push to master
npx next dev -p 3005 --webpack    # local dev

# Backend (Render) — auto-deploys on push to master (backend/ dir)
cd backend && uvicorn main:app --reload --port 8000    # local dev

# DB migration
npx drizzle-kit push
```

## Post-Deploy Smoke Tests

**Quick (every deploy):** Landing page renders (vinyl animation), `/roll` redirects when unauthenticated.

**Full (auth/API/backend changes):** Google OAuth flow → upload CSV → roll dice → create playlist → check `/history`.
