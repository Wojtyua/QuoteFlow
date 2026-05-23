---
bootstrapped_at: 2026-05-22T18:43:00Z
starter_id: 10x-astro-starter
starter_name: "10x Astro Starter (Astro + Supabase + Cloudflare)"
project_name: quote-flow
language_family: js
package_manager: npm
cwd_strategy: git-clone
bootstrapper_confidence: first-class
phase_3_status: ok
audit_command: "npm audit --json"
---

## Hand-off

```yaml
starter_id: 10x-astro-starter
package_manager: npm
project_name: quote-flow
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-pages
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: first-class
  path_taken: standard
  quality_override: false
  self_check_answers: null
  has_auth: true
  has_payments: false
  has_realtime: false
  has_ai: false
  has_background_jobs: false
```

### Why this stack

Solo freelancer building a quote-management web app in 1 week after-hours needs a battle-tested, agent-friendly starter with auth and database baked in. The 10x Astro Starter (Astro 6 + React 19 + Supabase + Cloudflare) is the recommended default for web apps in JavaScript/TypeScript and clears all four agent-friendly gates — typed, convention-based, popular in training data, and well-documented. Auth via Supabase matches the PRD's registration and login requirements (FR-001, FR-002); Cloudflare Pages delivers sub-second deploys matching the 1-second response-time NFR. Payments, realtime, AI, and background jobs are out of scope per PRD non-goals. CI runs on GitHub Actions with auto-deploy-on-merge — the starter's standard shape.

## Pre-scaffold verification

| Signal        | Value                         | Severity | Notes                                            |
| ------------- | ----------------------------- | -------- | ------------------------------------------------ |
| npm package   | not run                       | —        | cmd_template uses git clone, not an npm create CLI |
| GitHub repo   | not run                       | —        | gh CLI not installed; recency check unavailable  |

## Scaffold log

**Resolved invocation**: `git clone https://github.com/przeprogramowani/10x-astro-starter .bootstrap-scaffold && cd .bootstrap-scaffold && npm install`
**Strategy**: git-clone
**Exit code**: 0
**Files moved**: ~48 files + directories (excluding node_modules)
**Conflicts (.scaffold siblings)**: none
**.gitignore handling**: moved silently (no pre-existing .gitignore in cwd)
**.bootstrap-scaffold/.git/**: deleted before move-up
**.bootstrap-scaffold cleanup**: deleted

## Post-scaffold audit

**Tool**: `npm audit --json`
**Summary**: 0 CRITICAL, 1 HIGH, 9 MODERATE, 0 LOW
**Direct vs transitive**: 0/0/2/0 direct of total 0/1/9/0

#### HIGH findings

- **devalue** v5.6.3–5.8.0 — GHSA-77vg-94rm-hx3p: DoS via sparse array deserialization (CVSS 7.5). Transitive dependency. Fix available.

#### MODERATE findings

- **ws** v8.0.0–8.20.0 — GHSA-58qx-3vcg-4xpx: Uninitialized memory disclosure (CVSS 4.4). Transitive. Fix available.
- **yaml** v2.0.0–2.8.2 — GHSA-48c2-rrv3-qjmp: Stack overflow via deeply nested YAML (CVSS 4.3). Transitive. Fix available (requires @astrojs/check major version change).
- **@astrojs/check** — moderate via @astrojs/language-server → volar-service-yaml. Direct dependency. Fix: downgrade to 0.9.2 (semver-major).
- **@astrojs/language-server** — moderate via volar-service-yaml. Transitive.
- **@cloudflare/vite-plugin** — moderate via miniflare, wrangler, ws. Transitive. Fix available.
- **miniflare** — moderate via ws. Transitive. Fix available.
- **volar-service-yaml** — moderate via yaml-language-server. Transitive.
- **wrangler** — moderate via miniflare. Direct dependency. Fix available.
- **yaml-language-server** — moderate via yaml. Transitive.

## Hints recorded but not acted on

| Hint                    | Value              |
| ----------------------- | ------------------ |
| bootstrapper_confidence | first-class        |
| quality_override        | false              |
| path_taken              | standard           |
| self_check_answers      | null               |
| team_size               | solo               |
| deployment_target       | cloudflare-pages   |
| ci_provider             | github-actions     |
| ci_default_flow         | auto-deploy-on-merge |
| has_auth                | true               |
| has_payments            | false              |
| has_realtime            | false              |
| has_ai                  | false              |
| has_background_jobs     | false              |

## Next steps

Next: a future skill will set up agent context (CLAUDE.md, AGENTS.md). For now, your project is scaffolded and verified — happy hacking.

Useful manual steps in the meantime:
- `git init` (if you have not already) to start your own repo history.
- Review any `.scaffold` siblings the conflict policy created and decide which version of each file to keep.
- Address audit findings per your project's risk tolerance — the full breakdown is in this log.
