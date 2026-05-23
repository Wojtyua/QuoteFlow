---
starter_id: 10x-astro-starter
package_manager: npm
project_name: quote-flow
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-workers
  deploy_provider: cloudflare-workers-builds
  deploy_default_flow: auto-deploy-on-merge-to-main
  ci_provider: github-actions
  ci_default_flow: lint-and-build-on-pr
  bootstrapper_confidence: first-class
  path_taken: standard
  quality_override: false
  self_check_answers: null
  has_auth: true
  has_payments: false
  has_realtime: false
  has_ai: false
  has_background_jobs: false
---

## Why this stack

Solo freelancer building a quote-management web app in 1 week after-hours needs a battle-tested, agent-friendly starter with auth and database baked in. The 10x Astro Starter (Astro 6 + React 19 + Supabase + Cloudflare) is the recommended default for web apps in JavaScript/TypeScript and clears all four agent-friendly gates — typed, convention-based, popular in training data, and well-documented. Auth via Supabase matches the PRD's registration and login requirements (FR-001, FR-002); Cloudflare Workers delivers sub-second deploys matching the 1-second response-time NFR. Payments, realtime, AI, and background jobs are out of scope per PRD non-goals. **Deploy:** Cloudflare Workers Builds auto-deploys on merge to `main`. **CI:** GitHub Actions runs lint + build validation on PRs only — see `context/foundation/infrastructure.md`.
