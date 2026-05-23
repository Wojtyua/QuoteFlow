---
project: quote-flow
researched_at: 2026-05-23
recommended_platform: Cloudflare Workers
runner_up: Netlify
context_type: mvp
tech_stack:
  language: JavaScript/TypeScript
  framework: Astro 6 + React 19
  runtime: Cloudflare Workers (workerd via @astrojs/cloudflare v13.5)
---

## Recommendation

**Deploy on Cloudflare Workers.**

QuoteFlow is already scaffolded for Cloudflare Workers (`@astrojs/cloudflare` v13.5, `wrangler.jsonc`, `output: "server"`). At 10k–100k monthly requests with stateless SSR and external Supabase, the platform stays on the **$0 free tier** for request volume; the only likely paid trigger is CPU time on full SSR pages ($5/mo Workers Paid plan). This aligns with the interview answer to minimize cost. Cloudflare scores 5/5 on agent-friendly criteria (CLI-first `wrangler`, `llms.txt` docs, deterministic deploy API, official MCP servers). **Production deploys are handled by Cloudflare Workers Builds** (GitHub integration): merge to `main` triggers `npm run build` + `npx wrangler deploy` automatically — GitHub Actions runs lint/build checks only. No adapter migration is required — Vercel and Netlify would need a rewrite and cost $9–20/mo for a commercial MVP.

## Platform Comparison

| Platform | CLI-first | Managed/Serverless | Agent-readable docs | Stable deploy API | MCP / Integration | Total |
|---|---|---|---|---|---|---|
| Cloudflare Workers | Pass | Pass | Pass | Pass | Pass | 5/5 |
| Vercel | Pass | Pass | Pass | Pass | Pass | 5/5 |
| Netlify | Partial | Pass | Pass | Partial | Pass | 3P + 2Pa |
| Fly.io | Partial | Pass | Partial | Partial | Partial | 2P + 3Pa |
| Railway | Partial | Pass | Pass | Partial | Pass | 3P + 2Pa |
| Render | Partial | Pass | Pass | Partial | Pass | 3P + 2Pa |

**Cloudflare Workers** — Full marks on all five agent-friendly criteria. `wrangler deploy`, `wrangler rollback`, and `wrangler tail` are GA. **Workers Builds** (GitHub integration) auto-deploys on merge to `main` — no GitHub Actions deploy job needed. Docs ship as `/llms.txt`, per-page markdown via `Accept: text/markdown`, and source on GitHub (`cloudflare/cloudflare-docs`). Official MCP servers at `mcp.cloudflare.com`. Project is pre-configured; zero migration cost. Free tier: 100k requests/day (~3M/mo), 10ms CPU/invocation. Likely $0 at MVP scale; $5/mo if SSR + Supabase round-trips exceed CPU limits.

**Vercel** — Also 5/5 on criteria with GA Vercel MCP and `llms.txt`. Strong Astro 6 support via `@astrojs/vercel`. Disqualified on cost for this MVP: Hobby tier is non-commercial only; Pro is $20/mo. Requires swapping `@astrojs/cloudflare` → `@astrojs/vercel`.

**Netlify** — Good agent story (GA `@netlify/mcp`, `docs.netlify.com/llms.txt`). Astro 6 supported via `@astrojs/netlify` v7 (GA). Partial on CLI-first: no dedicated rollback subcommand (dashboard/API republish only). Credit-based pricing: SSR compute can exhaust the 300-credit Free tier around 100k requests; Personal plan is $9/mo. Requires adapter swap.

**Fly.io** — Container-based PaaS with full WebSocket/persistent process support (not needed). No permanent free tier (~$3–8/mo always-on). Partial on docs (GitHub MDX, no `llms.txt`) and rollback (redeploy prior image, no dedicated command). MCP marked beta. Requires `@astrojs/node` + Dockerfile.

**Railway** — Pay-as-you-go from $5/mo Hobby. Good docs (`llms.txt`, per-page `.md`). Partial on CLI (rollback dashboard-only). Requires `@astrojs/node` adapter swap. Co-located Postgres available but unnecessary with external Supabase.

**Render** — Hobby workspace free, but Free Web Service spins down after 15 min idle (~1 min cold start), violating the sub-1s response NFR. Production always-on starts at $7/mo (Starter). Partial on CLI rollback. Requires `@astrojs/node` adapter swap.

### Shortlisted Platforms

#### 1. Cloudflare Workers (Recommended)

Pre-configured in the starter, lowest cost profile ($0–5/mo), perfect fit for stateless Astro 6 SSR with external Supabase. Only platform requiring zero adapter migration. Scores 5/5 on all agent-friendly criteria with GA MCP, `llms.txt`, and full CLI operational loop.

#### 2. Netlify

Runner-up for agent tooling (official MCP, llms.txt) and reasonable $9/mo Personal tier. Gap vs. recommendation: adapter migration cost, partial CLI rollback, and SSR compute credit model adds billing unpredictability at scale.

#### 3. Vercel

Tied Cloudflare on agent criteria (5/5) with excellent MCP and Fluid compute. Gap vs. recommendation: $20/mo minimum for commercial use, adapter swap required, and no cost advantage for a solo MVP optimizing for spend.

## Anti-Bias Cross-Check: Cloudflare Workers

### Devil's Advocate — Weaknesses

1. **CPU time limits on SSR** — Free tier allows 10ms CPU per invocation; full SSR pages with Supabase auth + data fetches can exceed this, forcing the $5/mo Workers Paid plan.
2. **Platform lock-in** — `@astrojs/cloudflare` and `cloudflare:workers` env bindings don't port without a full adapter rewrite.
3. **Legacy Pages SSR is deprecated** — Astro 6 targets Workers with Static Assets (`wrangler deploy`), not Cloudflare Pages SSR; outdated guides cause `ASSETS` binding conflicts.
4. **`nodejs_compat` is a shim** — Supabase SSR mostly works, but edge-case Node APIs can behave differently from local `astro dev`.
5. **Thin observability on free tier** — `wrangler tail` streams live logs but has no persistent log retention; harder to debug production SSR than on container platforms.

### Pre-Mortem — How This Could Fail

The team shipped QuoteFlow on Cloudflare Workers in week one — deploys were fast, costs were $0. By month three, traffic grew and every dashboard page hit Supabase twice (auth check + data fetch). SSR pages routinely exceeded the 10ms CPU cap; Cloudflare started billing $5/mo, then throttling under load. They assumed `npm run dev` matched production, but a Supabase cookie-handling bug only surfaced on Workers because `nodejs_compat` handled `Buffer` differently. When they tried to add a simple cron job for stale-brief cleanup, they discovered Workers Cron triggers require Durable Objects or an external scheduler — scope creep they hadn't planned. The developer spent a weekend migrating to Railway with `@astrojs/node` instead of building features. The root cause: they picked the platform the starter shipped with without validating CPU limits against their actual SSR + Supabase call pattern.

### Unknown Unknowns

- **`Astro.locals.runtime` removed in Astro 6** — use `import { env } from "cloudflare:workers"` for runtime secrets; old tutorials will break copy-paste workflows.
- **Secrets vs `.dev.vars` mismatch** — local dev reads `.dev.vars`; production uses `wrangler secret put`. Different files cause "works locally, 500 in prod" bugs.
- **Workers Builds env vars are dashboard-managed** — build-time secrets for Astro (`SUPABASE_URL`, `SUPABASE_KEY`) must be set in Workers Builds settings, separate from `wrangler secret put` runtime secrets.
- **Supabase region latency** — Workers execute globally by default; if Supabase is in one region and the Worker runs elsewhere, round-trip latency can blow the 1s NFR.
- **CPU billed separately from requests** — static assets are free/unlimited, but every SSR page load counts as a Worker invocation *and* consumes CPU time as a separate meter.

## Operational Story

- **Preview deploys**: Cloudflare Workers Builds (GitHub integration) creates preview versions on non-`main` branches via `npx wrangler versions upload` (default preview deploy command). Preview URLs appear in the Cloudflare dashboard and as GitHub check runs / PR comments. Enable non-production branch builds in Worker Settings → Builds. Protect preview URLs with Cloudflare Access if auth pages are exposed.
- **Production deploys**: Automatic on every push/merge to `main`. Workers Builds runs build command (`npm run build`) then deploy command (`npx wrangler deploy`). Configure in Cloudflare dashboard → Workers & Pages → [Worker] → Settings → Builds → Connect to Git. GitHub Actions (`.github/workflows/ci.yml`) handles lint + build validation on PRs only — it does not deploy.
- **Secrets**: Runtime secrets via Cloudflare dashboard or `npx wrangler secret put SUPABASE_URL` / `SUPABASE_KEY`. Build-time env vars for Workers Builds set in dashboard → Settings → Builds → Environment variables (needed for Astro's build step). Local dev uses `.dev.vars` (gitignored). GitHub Actions keeps `SUPABASE_URL` / `SUPABASE_KEY` as repository secrets for CI build validation only. Rotation: update in Cloudflare dashboard → next merge to `main` redeploys automatically.
- **Rollback**: `npx wrangler deployments list` → `npx wrangler rollback [VERSION_ID]`, or roll back to a prior version in the Cloudflare dashboard (Workers & Pages → Deployments). Typical time-to-revert: under 30 seconds. Database migrations on Supabase do not roll back automatically — plan migrations separately.
- **Approval**: Human approves initial GitHub app install, production branch binding (`main`), custom domain, and secret rotation. Agent may run local builds, `wrangler tail`, and `wrangler deployments list` unattended; production deploys happen via merge to `main` (no manual `wrangler deploy` in CI).
- **Logs**: Build logs in Cloudflare dashboard → Workers & Pages → [Worker] → Deployments, and as GitHub check runs on PRs. Runtime: `npx wrangler tail` (live stream) or `npx wrangler tail --format json`. MCP alternative: Cloudflare MCP server at `https://mcp.cloudflare.com/mcp`.

## Risk Register

| Risk | Source | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| SSR pages exceed 10ms CPU free-tier limit | Devil's advocate / Research | M | M | Profile CPU with `wrangler tail`; enable Workers Paid ($5/mo) when needed; cache auth session lookups |
| `nodejs_compat` Supabase cookie bug in prod only | Pre-mortem / Unknown unknowns | M | H | Test auth flow against `npm run build && npx wrangler dev` (workerd runtime) before first deploy; keep Supabase region close to primary users |
| Outdated Pages SSR guides cause deploy failures | Devil's advocate | L | M | Use Workers + Static Assets config already in `wrangler.jsonc`; ignore Cloudflare Pages SSR tutorials |
| Build-time vs runtime secrets misconfigured in Workers Builds | Unknown unknowns | M | H | Set `SUPABASE_URL` and `SUPABASE_KEY` in both Workers Builds env vars (build) and Worker secrets (runtime) during `/10x-implement` |
| Secrets mismatch between `.dev.vars` and production | Unknown unknowns | M | H | Document both paths in README; CI build uses same env var names as `astro.config.mjs` schema |
| Global Worker execution adds Supabase latency | Unknown unknowns | L | M | Pin Supabase project to EU (primary user region); monitor TTFB in Cloudflare observability dashboard |
| Background jobs needed later (cron, queues) | Pre-mortem | L | M | Out of MVP scope per PRD; use Supabase pg_cron or Cloudflare Queues (GA) when v2 requires it |

## Getting Started

1. **Create a Cloudflare account** and install/authenticate Wrangler (already in devDependencies v4.90): `npx wrangler login`
2. **Set local secrets** — copy `.env.example` to `.dev.vars` and fill in `SUPABASE_URL` and `SUPABASE_KEY` (Wrangler reads `.dev.vars` for local workerd runtime; `.env` is for Node-only tooling)
3. **Verify locally with workerd fidelity** — `npm run build && npx wrangler dev` (runs the production worker bundle locally; `npm run dev` uses Astro's dev server which is faster but may differ on edge-case Node APIs)
4. **Connect GitHub for auto-deploy** — in Cloudflare dashboard → Workers & Pages → [Worker] → Settings → Builds → Connect to Git. Select the repo, set production branch to `main`, build command to `npm run build`, deploy command to `npx wrangler deploy`. Add build env vars (`SUPABASE_URL`, `SUPABASE_KEY`) in Builds settings.
5. **Set runtime secrets and trigger first deploy** — `npx wrangler secret put SUPABASE_URL` and `npx wrangler secret put SUPABASE_KEY`, then merge to `main` (or push to `main`) to trigger the first Workers Builds deploy. Manual `npx wrangler deploy` remains available for one-off local deploys before Git is connected.

## Out of Scope

The following were not evaluated in this research:

- Docker image configuration
- Workers Builds GitHub connection (deferred to `/10x-implement`); GitHub Actions CI stays lint/build-only
- Production-scale architecture (multi-region, HA, DR)
