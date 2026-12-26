---
name: company-orchestrator
description: >-
  Executive task triage, routing, cross-stack skill matrix, and multi-department governance
  protocol used by the CEO to break down and verify company assignments.
---

# Company Executive Orchestrator Protocol

## Routing Matrix Reference
Inspect [DELEGATION_PROTOCOL.md](file:///Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/DELEGATION_PROTOCOL.md) to map assignments:
- **Engineering (CTO):** Mobile (Flutter `flutter-auto` / Android & KMP Flow / iOS), Web (Frontend `react-flow` / Backend Laravel `laravel-auto` & Spring `spring-flow` / Full-Stack), **AI/LLM (`ai-engineer`)**, DB (`optimize-queries`), API, DevOps/Cloud (`firebase` + `vercel-plugin`), Sec, Perf, Docs, Code Review (`graphify`).
- **Product (CPO):** PRD (`gdocs`), Strategy, Business Analysis, **Product Analytics & BI (`data-analyst`)**, Requirements, Project Management, Product Ops.
- **Design (Design Director):** UX Research, UX/UI Design (`figma` + `frontend-design`), Distinctive Frontend Direction, Interaction, UX Writing, Design Systems, A11y, Usability (`ui-audit`/`ux-audit`/`responsive-audit`), **Video & Motion Production (`video-motion-director`)**, **Sound Design & Audio QA (`sound-designer`)**.
- **Marketing (CMO):** Strategy, Brand (`logo` handoff), **Scriptwriting & Voiceover (`scriptwriter`)**, Content, Social (`canva`), SEO, Performance Ads (`canva`), Copy, Gulf Arabic QA (`audit-gulf-arabic`), Email, Market Research (`agent-reach`), Growth.
- **Sales (Sales Director):** Strategy, BD, Lead Gen, Sales Rep, AE, Proposals (`gdocs`/`gslides`), Sales Copy, Account Management, CRM, Negotiation.
- **Operations (COO):** Operations Management (`gcalendar`/`gdrive`/`gsheets`), **Customer Success & Support (`customer-success-specialist`)**, Business Processes, Workflows, Documentation/SOPs (`gdocs` + `egm`), Resource Planning, Continuous Improvement.
- **Quality & Security (Director):** QA (`browser-use`), Automated Review Pipeline (`skip-checker`, `bug-reviewer`, `simplicity-reviewer`, `convention-reviewer`, `security-reviewer`, `issue-validator`, `verify-audit`), Manual/Auto Testing, Test Architecture, Audits (`security-audit`, `dependency-audit`, `health-check`), Compliance, Release Gate (`pre-release-check`, `release-notes`).
- **Finance & Legal (Director):** Financial Modeling (`gsheets`), Cloud Costs, Budgets (`gsheets`), Pricing Strategy, Contracts, Legal Research (non-advice), Risk Analysis.

## Cross-Stack Standard Skills
Apply automatically inside Company Mode when the task matches:
- `review` — **Mandatory** on every code task (any stack) during the Quality Gate.
- `careful-planning` — Decision-tree interview persisting `decisions.md` before feature specs/code.
- `grilling` (`/grill-me`) — Relentless design-tree stress-test of ideas/plans/decisions (never run redundantly with `careful-planning`).
- `agent-onboarding` — Narrow-slice onboarding docs before migrating/refactoring legacy code.
- `project-breakdown` — Vision → dependency graph of parallel work chunks.
- `architecture-decision-record` — MADR decision records under `docs/decisions/`.
- `design` — 3-phase UI design workflow (interview → 3 directions → HTML + WCAG 2.2 AA tokens).
- `tajrba-ux-writing` — **Default** Arabic & English UX writing skill (buttons, errors, notifications, confirmations, empty states, forms, onboarding, voice & tone, AI copy; loads `references/arabic-ux-writing.md` for Arabic). Auto-routed to `ux-writer`, paired with `ux-writing` for platform i18n/ARB/ICU checks and `audit-gulf-arabic` for Gulf dialect QA.
- `frontend-design` — Distinctive web aesthetic direction & DFII >= 8 for new sites/landing pages/redesigns (repo design systems win).
- `directing-stickman-videos` — Stickman/whiteboard animated MP4 production (routed to `video-motion-director`).
- `video-editor-motion-graphics-director` — Talking-head/screen-recording/audio-only Reels, Shorts & Long-form motion graphics (routed to `video-motion-director`).
- `earshot` — Procedural/learned SFX kits & objective audio listening/QA (routed to `sound-designer`).
- `real-sound` — Licensed real-recording soundtracks, licence audit & 5-critic mix pipeline (routed to `sound-designer`).
- `ai-video-pipeline` — Mandatory end-to-end AI video workflow (idea → brief → Pinterest refs → Sheets → Keyframes/Match-Cut QC → Omni → Gemini 3.8 TTS → `earshot` SFX → Chrome End Card → `ffmpeg` auto-assembly; routed to `video-motion-director` + `sound-designer`).
- `references/creative-studio/` — 16 Arabic & AI creative production skills: `ai-scriptwriting-*` + `voice-script` (`scriptwriter`), `audit-gulf-arabic` (Marketing/UX Gulf content QA), `nano-banana` + `logo` + `character`/`location`/`product` sheets (`visual-design-specialist`, invoking `image-generator` for `*-image`), and `storyboard` + `omni` (`video-motion-director`).
- `openspec-artifact-review` / `openspec-artifact-review-light` — Pre-implementation spec review.
- `never-again` — Convert review feedback into deterministic checks/rules (asks OK first).
- `handoff` — Structured session continuity docs.
- `issue` — Structured issue/ticket creation.
- `diagnosing-bugs` — Tight red-capable feedback loop & secret redaction for hard bugs/perf regressions.
- `tdd` — Red-green loop at public seams with anti-pattern guardrails (no tautological/coupled/mock-drift tests).
- `domain-modeling` — Active `GLOSSARY.md` & bounded-context sharpening (pairs with `grilling` + `architecture-decision-record`).
- `references/engineering-workflows/` — `codebase-design`, `improve-codebase-architecture`, `research`, `prototype`, `triage`, `wayfinder`, `retro`, `wizard`, `pr` (auto-loaded only when the task matches; `agent-reach` used optionally when installed).
- `git-commit` — Atomic Conventional Commits (requires user confirmation — Level 2).
