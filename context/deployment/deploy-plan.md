---
project: quote-flow
created: 2026-05-23
platform: Cloudflare Workers
deploy_flow: manual-then-workers-builds
production_branch: main
status: production-live
production_url: https://quote-flow.wojciechderlikiewicz.workers.dev
workers_dev_subdomain: wojciechderlikiewicz.workers.dev
blocker: null
---

# Pierwsze wdrożenie QuoteFlow na Cloudflare Workers

## Postęp wdrożenia (2026-05-23)

### Zrobione

- [x] Plan zapisany w tym pliku
- [x] CI trigger: `master` → `main` (`.github/workflows/ci.yml`, README, AGENTS.md, CLAUDE.md)
- [x] Worker rename: `10x-astro-starter` → `quote-flow` w `wrangler.jsonc`
- [x] `.dev.vars` utworzony z credentials Supabase
- [x] `npm run build` — OK (używa `.dev.vars`)
- [x] `npx wrangler dev` — smoke test lokalny OK
- [x] E-mail Cloudflare zweryfikowany
- [x] Subdomena konta: `wojciechderlikiewicz.workers.dev`
- [x] Runtime secrets: `SUPABASE_URL`, `SUPABASE_KEY`
- [x] Pierwszy deploy produkcyjny: **https://quote-flow.wojciechderlikiewicz.workers.dev**
- [x] Smoke test prod: `/` 200, `/auth/signin` 200, `/auth/signup` 200, `/dashboard` 302 (redirect bez sesji)

- [x] Supabase → Authentication → URL Configuration (rejestracja i logowanie na prod OK)

### Do zrobienia (human)

- [ ] Workers Builds: Connect Git → `Wojtyua/QuoteFlow`, branch `main`, build env vars (`SUPABASE_URL`, `SUPABASE_KEY`)
- [ ] GitHub Actions secrets: `SUPABASE_URL`, `SUPABASE_KEY`
- [ ] Commit + push zmian infra z lokalnego repo (CI `main`, worker `quote-flow`, deploy-plan)

---

## Stan wyjściowy

Projekt jest już gotowy pod Cloudflare Workers — nie wymaga migracji adaptera:

- [`astro.config.mjs`](../../astro.config.mjs): `output: "server"`, adapter `@astrojs/cloudflare`
- [`wrangler.jsonc`](../../wrangler.jsonc): Workers + Static Assets (`ASSETS`, `./dist`), `nodejs_compat`
- Build produkcyjny przechodzi lokalnie (`npm run build`)
- Repo: `https://github.com/Wojtyua/QuoteFlow`, gałąź produkcyjna: **`main`**
- Supabase w chmurze: credentials w `.env` / `.dev.vars` (gitignored)
- Brakuje: konfiguracja Cloudflare dashboard, pierwszy deploy

```mermaid
flowchart LR
  subgraph local [Lokalnie]
    DevVars[".dev.vars"]
    Build["npm run build"]
    WranglerDev["wrangler dev"]
  end
  subgraph cf [Cloudflare]
    RuntimeSecrets["wrangler secret put"]
    ManualDeploy["wrangler deploy"]
    WorkersBuilds["Workers Builds on main"]
  end
  subgraph supabase [Supabase Cloud]
    Auth["Auth + redirect URLs"]
  end
  DevVars --> Build --> WranglerDev
  Build --> ManualDeploy
  RuntimeSecrets --> ManualDeploy
  ManualDeploy --> Auth
  WorkersBuilds --> Auth
```

## Blokery do naprawy w repo (przed/po deployu)

### 1. CI nie działa na `main`

[`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) triggerował się na `master`, ale repo używa `main`.

**Zmiana:** `branches: [master]` → `branches: [main]` w obu triggerach. Zaktualizować wzmianki w README, AGENTS.md, CLAUDE.md.

### 2. Brak `.dev.vars` dla Wrangler

Wrangler czyta `.dev.vars` (gitignored). Bez tego `npx wrangler dev` nie widzi sekretów.

```bash
cp .env .dev.vars
```

### 3. Nazwa Workera

`wrangler.jsonc` — `"name": "quote-flow"`. URL produkcyjny: `https://quote-flow.<account>.workers.dev`.

---

## Faza A — Weryfikacja lokalna (workerd fidelity)

```bash
npm run build
npx wrangler dev
```

**Checklist weryfikacji auth:**

- `/auth/signup` → rejestracja
- `/auth/signin` → logowanie
- `/dashboard` → dostęp po zalogowaniu, redirect gdy brak sesji
- `/api/auth/signout` → wylogowanie

---

## Faza B — Cloudflare: login + sekrety runtime + ręczny deploy

1. **Login:** `npx wrangler login`
2. **Sekrety runtime:**

```bash
npx wrangler secret put SUPABASE_URL
npx wrangler secret put SUPABASE_KEY
```

3. **Pierwszy deploy:**

```bash
npm run build
npx wrangler deploy
```

4. **Zapisz URL produkcyjny** z outputu Wranglera.

5. **Smoke test produkcji** + `npx wrangler tail` podczas testu auth.

Rollback: `npx wrangler deployments list` → `npx wrangler rollback <VERSION_ID>`.

---

## Faza C — Supabase: konfiguracja pod URL produkcyjny

Supabase Dashboard → **Authentication → URL Configuration**:

| Ustawienie | Wartość |
|---|---|
| Site URL | `https://quote-flow.<account>.workers.dev` |
| Redirect URLs | ten sam URL + ewentualnie custom domain później |

---

## Faza D — Workers Builds (auto-deploy po Fazie B)

**Workers & Pages → quote-flow → Settings → Builds → Connect to Git**

| Ustawienie | Wartość |
|---|---|
| Repository | `Wojtyua/QuoteFlow` |
| Production branch | `main` |
| Build command | `npm run build` |
| Deploy command | `npx wrangler deploy` |
| Build env vars | `SUPABASE_URL`, `SUPABASE_KEY` |

Runtime secrets (`wrangler secret put`) i build env vars (Builds settings) to **osobne** konfiguracje.

---

## Faza E — GitHub Actions (CI, nie deploy)

GitHub repo → **Secrets and variables → Actions**:

- `SUPABASE_URL`
- `SUPABASE_KEY`

---

## Faza F — Weryfikacja końcowa

| Test | Oczekiwany wynik |
|---|---|
| `https://quote-flow.<account>.workers.dev` | Strona ładuje się < 1s |
| Auth flow na prod | Sign-up → sign-in → dashboard |
| Push do `main` | Nowy deployment w Cloudflare dashboard |
| GitHub PR | CI green (lint + build) |

---

## Poza scope

- Custom domain
- Workers Paid plan ($5/mo)
- Preview URL protection (Cloudflare Access)
- Migracje DB biznesowych
- Cron / background jobs

---

## Podział odpowiedzialności

| Krok | Agent | Human |
|---|---|---|
| Poprawka CI, `.dev.vars`, rename workera | tak | review |
| `wrangler dev` + test auth | tak | smoke test w przeglądarce |
| `wrangler login`, `secret put`, `deploy` | komendy | OAuth + sekrety |
| Supabase redirect URLs | instrukcja | dashboard |
| Workers Builds GitHub connect | instrukcja | GitHub App + env vars |
| GitHub repo secrets | instrukcja | Settings → Secrets |
