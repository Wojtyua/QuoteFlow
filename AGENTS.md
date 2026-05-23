# Repository Guidelines

Astro 6 SSR starter with React 19 islands, Tailwind 4, Supabase auth, and shadcn/ui — deployed to Cloudflare Workers.

## Hard Rules

- All pages are server-rendered; API routes must export `const prerender = false` and use uppercase `GET`/`POST` handlers with zod input validation. See @src/pages/api/auth/signin.ts.
- Use `cn()` from @src/lib/utils for Tailwind class merging — never concatenate class strings manually.
- Use Astro components for static content; add React only when interactivity is required. No Next.js directives (`"use client"`, etc.).
- New Supabase migrations go in `supabase/migrations/` as `YYYYMMDDHHmmss_short_description.sql` with RLS enabled and granular per-role policies.
- Keep `SUPABASE_URL` and `SUPABASE_KEY` in `.env` (Node) or `.dev.vars` (Cloudflare local dev). Never commit secrets. Deeper conventions: @CLAUDE.md.

## Project Structure

- `src/pages/` — Astro pages; API endpoints under `src/pages/api/`
- `src/components/` — UI; shadcn/ui in `src/components/ui/` (`new-york` style, @components.json)
- `src/lib/` — Supabase client, helpers, services
- `src/middleware.ts` — auth; add protected paths to `PROTECTED_ROUTES`
- `context/` — product and process docs

Path alias: `@/*` → `./src/*` (@tsconfig.json).

## Build, Test, and Development Commands

- `npm run dev` — dev server (Cloudflare workerd runtime)
- `npm run build` / `npm run preview` — production build and preview
- `npm run lint` / `npm run lint:fix` — ESLint with strict type-checked rules (@eslint.config.js)
- `npm run format` — Prettier (@.prettierrc.json)
- `npx astro sync` — regenerate Astro types (also run in CI before lint)

Node.js v22.14.0 (@.nvmrc). No test runner is configured.

## Coding Style & Naming Conventions

Hooks live in `src/components/hooks/`; shared types in `src/types.ts`. Install shadcn components with `npx shadcn@latest add [name]`. Pre-commit via husky + lint-staged runs `eslint --fix` on `*.{ts,tsx,astro}` and Prettier on `*.{json,css,md}` (@package.json).

## Pull Request Guidelines

CI (@.github/workflows/ci.yml) runs `npx astro sync`, `npm run lint`, and `npm run build` on push/PR to `master`. Set `SUPABASE_URL` and `SUPABASE_KEY` as repository secrets. Commit-message convention is not yet established (no git history).

## Architecture

Full SSR via `@astrojs/cloudflare`. Auth: cookie-based Supabase SSR client (@src/lib/supabase.ts), request middleware (@src/middleware.ts). Deploy with `npx wrangler deploy` (@wrangler.jsonc). Full details: @CLAUDE.md and @README.md.
