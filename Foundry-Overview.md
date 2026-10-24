# Foundry — content submissions

**Status**: ✅ Live (route group in the SvelteKit web app)
**Technology**: SvelteKit 3 + Svelte 5 runes (server-side RBAC via the .NET API)
**Location**: `web/client/src/routes/(foundry)/`

## Overview

Foundry is the community content surface: signed-in players submit new content (enemies, items,
quests, and the other content types), vote on each other's submissions, and Curators review,
approve, or reject them before anything reaches the live content database. It was originally a
separate Blazor Server application (`RealmFoundry`); it now ships as the `(foundry)` route group of
the single SvelteKit app, and the Blazor project has been deleted.

## Routes

| Route | Purpose |
|---|---|
| `/foundry` | Landing page and content-type grid |
| `/foundry/submissions` | Submission list with filters and vote counts |
| `/foundry/submissions/[id]` | Submission detail, voting, and the Curator review panel |
| `/foundry/new` | Schema-driven submission form |
| `/foundry/content` | Content browser over the live catalog |
| `/foundry/languages` | Language browser and the phoneme/grapheme builder |
| `/foundry/notifications` | Review results and moderation notices |

## Access control

- Every route lives under a `+layout.server.ts` that redirects anonymous visitors to `/login`.
- RBAC comes from the .NET API: the SvelteKit server mints a short-lived game token and calls
  `GET /api/account/profile`; roles and permissions are resolved by
  [`access.ts`](https://github.com/kungraseri/RealmEngine/blob/main/web/client/src/lib/server/access.ts).
- Curator-only actions require the `content.review` permission; editing live content requires
  `content.manage`.

## Running it locally

```bash
# from the repository root
docker compose up -d postgres server      # Postgres + .NET API
cd web && npm install && npm run dev      # SvelteKit on http://localhost:5173
```

Then sign in and open <http://localhost:5173/foundry>.

## Related

- `web/client/src/routes/(foundry)/` — pages and form actions
- [`web/client/src/lib/server/foundry-api.ts`](https://github.com/kungraseri/RealmEngine/blob/main/web/client/src/lib/server/foundry-api.ts) — typed API client
- [`Veldrath.Server/Features/Foundry`](https://github.com/kungraseri/RealmEngine/tree/main/Veldrath.Server/Features/Foundry) — submission, vote, and review endpoints
- [`plans/sveltekit-migration.md`](https://github.com/kungraseri/RealmEngine/blob/main/plans/sveltekit-migration.md) — why Foundry moved into the web app
