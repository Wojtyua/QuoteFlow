---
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
---

## Why this stack

Solo freelancer building a quote-management web app in 1 week after-hours needs a battle-tested, agent-friendly starter with auth and database baked in. The 10x Astro Starter (Astro 6 + React 19 + Supabase + Cloudflare) is the recommended default for web apps in JavaScript/TypeScript and clears all four agent-friendly gates — typed, convention-based, popular in training data, and well-documented. Auth via Supabase matches the PRD's registration and login requirements (FR-001, FR-002); Cloudflare Pages delivers sub-second deploys matching the 1-second response-time NFR. Payments, realtime, AI, and background jobs are out of scope per PRD non-goals. CI runs on GitHub Actions with auto-deploy-on-merge — the starter's standard shape.
