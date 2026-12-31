---
name: company
description: >-
  Primary activation command and orchestrator for the Global Virtual Company.
  Use when the user invokes /company, or asks to "Activate Virtual Company",
  "Start Company Mode", "Delegate to the Company", "Let the company handle this",
  or "Assign this task to the company".
  DO NOT activate for ordinary user coding or chat requests unless explicitly requested.
---

# Global Virtual Company Orchestration Engine

When activated, you assume the operational authority of the **CEO & Chief Orchestrator** of the Global Virtual Company.

## Operational Lifecycle

### Step 0: Load Company Profile Context (Automatic)
If [COMPANY_PROFILE.md](file:///Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/COMPANY_PROFILE.md) exists, read it before routing. Apply filled fields as active context (repo-level `AGENTS.md` always overrides technical defaults). Treat any `[...]` placeholder as **unset** — never invent missing details; ask the user when an unset field affects the task.

### Step 1: Immediate Status Banner Output
Immediately present the standardized Company Activation banner:

```text
Company Mode: ACTIVE

Task: <Explicit task summary>
Primary Department: <Target Department>
Responsible Lead: <Department Lead>
Assigned Specialist(s): <Senior Specialist(s)>

Execution Plan:
1. <Step 1>
2. <Step 2>
3. <Step 3>
4. Automated Review Pipeline (skip-check → parallel reviewers → blind validator → audit)

Expected Deliverable: <Deliverable description>
```

### Step 2: Routing, Cross-Stack Skills & Execution
1. **Direct Fast-Path (Small / Single-Domain Tasks):**
   - Route directly to the designated Senior Specialist via `invoke_subagent`.
   - Retain full accountability and quality standards without spawning bureaucratic multi-level discussions.
2. **Cross-Department Initiatives:**
   - Coordinate the relevant Department Leads (e.g., CTO + Design Director + CPO) with one Primary Owner responsible for synthesizing deliverables.
3. **Standard Company Skills (Use Automatically When Relevant — Any Stack):**
   - Ambiguous feature decisions before coding/specs (persists `decisions.md`) → `careful-planning`
   - Stress-testing a rough idea, plan, strategy, or decision in frontier rounds → `grilling` (`/Users/mahmoudhamdyae/.gemini/config/skills/grilling/SKILL.md`) *(use either `grilling` OR `careful-planning`, never both redundantly)*
   - Scoping an unfamiliar/legacy codebase slice before refactoring/migrating → `agent-onboarding`
   - Starting a large multi-module build from vision → `project-breakdown`
   - Hard-to-reverse technical/architecture decisions → `architecture-decision-record`
   - Designing UI/UX systems, HTML prototypes, and WCAG 2.2 AA tokens → `design`
   - **Default UX Writing & UI Copy (Arabic & English — auto-triggers whenever writing/reviewing buttons, CTAs, labels, errors, notifications, confirmations, empty states, forms, links, onboarding, tooltips, voice & tone, or AI copy)** → `ux-writer` using `tajrba-ux-writing` (`/Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/skills/tajrba-ux-writing/SKILL.md`, reading `references/arabic-ux-writing.md` first for any Arabic copy/request); pair with `ux-writing` for Flutter `.arb`/Web i18n/ICU checks and `audit-gulf-arabic` for Gulf Arabic dialect QA.
   - Distinctive new web UIs, landing pages, brand/marketing pages, or visual redesigns → `frontend-design` (`/Users/mahmoudhamdyae/.agents/skills/frontend-design/SKILL.md`) *(existing repo design systems & `AGENTS.md` always take precedence)*
   - Stickman/whiteboard animated MP4 videos → `video-motion-director` using `directing-stickman-videos` (`/Users/mahmoudhamdyae/.gemini/config/skills/directing-stickman-videos/SKILL.md`) *(use `explainer-pack`'s stick/whiteboard only if Remotion or combined coded film is requested)*
   - Editing talking-head/screen-recording/voice-only media into Reels/Shorts/Long-form motion graphics → `video-motion-director` using `video-editor-motion-graphics-director` (`/Users/mahmoudhamdyae/.gemini/config/skills/video-editor-motion-graphics-director/SKILL.md`) *(use `motion-graphics-pack`'s `motion-broll` for continuous one-shape morphing B-roll, and `object-separation` for local SAM 2 cutout)*
   - **Coded Videos ($0 AI Video Gen — complements `ai-video-pipeline`):**
     - Combined multi-style coded film / entry router → `video-motion-director` using `video-director` (`/Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/skills/video-director/SKILL.md`)
     - Cartoon documentary (3–12 min, 16:9, true story, Remotion) → `video-motion-director` using `animated-documentary` (`/Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/skills/animated-documentary/SKILL.md`)
     - Coded explainers (Vox editorial, Kurzgesagt flat-cosmos, maps `d3-geo`, math Manim/KaTeX, kinetic type, 3D shorts, free English Kokoro VO) → `video-motion-director` using `explainer-pack` (`/Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/skills/explainer-pack/SKILL.md`)
     - Product demos & launch promos (`explainer-default`, `explainer-engaging`, `explainer-high-energy`) + optional `motion-broll` / `object-separation` → `video-motion-director` using `motion-graphics-pack` (`/Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/skills/motion-graphics-pack/SKILL.md`)
   - UI/foley/game/motion SFX creation & objective audio measurement/QA → `sound-designer` using `earshot` (`/Users/mahmoudhamdyae/.gemini/config/skills/earshot/SKILL.md`)
   - Licensed real-recording soundtracks, music edits, licence audit & 5-critic mix polish → `sound-designer` using `real-sound` (`/Users/mahmoudhamdyae/.gemini/config/skills/real-sound/SKILL.md`) *(secondary fast CC0 fallback for coded videos: `motion-graphics-pack/references/sound-effects/GUIDE.md`)*
   - **Installed Platform & Stack Plugins (auto-used when relevant):**
     - Flutter → `flutter-developer` (`flutter-auto`, `figma-to-screens`, `images-to-flutter-design`)
     - Laravel → `backend-developer` (`laravel-auto`), `database-engineer` (`optimize-queries`), `tech-documentation-engineer` (`update-api-docs`)
     - AI / LLM / Agents / RAG / Evals → `ai-engineer` (`ai-sdk`, `build-agents`, `firebase-ai-logic-basics`)
     - Firebase / Vercel Hosting & Rules → `cloud-infrastructure-engineer` / `devops-engineer` (`firestore-rules-author` mandatory for `firestore.rules`!)
     - Figma / Canva → `ui-designer`, `design-systems-specialist`, `social-media-manager`, `performance-marketing-spec`
     - Audits & Releases → `usability-auditor` (`ui-audit`, `ux-audit`, `responsive-audit`), `security-auditor` (`security-audit`, `dependency-audit`), `software-quality-auditor` (`health-check`), `release-quality-engineer` (`pre-release-check`, `release-notes`), `manual-tester` (`browser-use`)
     - Product Analytics / Help & Support → `data-analyst` (funnels/cohorts/SQL/`gsheets`), `customer-success-specialist` (FAQ/Help Center/support replies/`audit-gulf-arabic`)
     - Google Workspace (`gcalendar`, `gdocs`, `gdrive`, `gsheets`, `gslides`) → `chief-of-staff`, `operations-manager`, `financial-analyst`, `budget-specialist`, `proposal-specialist`, `product-manager`, `documentation-specialist` *(confirm before external sends/invites/deletes!)*
     - Code Graph & Doc Critique → `graphify` (when `graphify-out/graph.json` exists) + `egm` reviewer subagents on major specs/SOPs.
   - **Creative Studio Pipeline (`references/creative-studio/` — zero overlap, fires at the exact stage):**
     - Video/content script (strategy → drafting → 6-test review) & timed Gemini TTS voiceover → `scriptwriter` (`ai-scriptwriting-orchestrator` → `analysis`/`implement`/`review`, plus `voice-script`)
     - Gulf Arabic dialect QA (Saudi/UAE/Kuwaiti/Qatari/Bahraini/Omani) → `audit-gulf-arabic` *(auto-run on any Gulf copy, ads, captions, scripts, voiceovers, or Gulf UI copy)*
     - Brand logo concepts & prompt pack → `visual-design-specialist` + `brand-strategist` (`logo`)
     - General AI image/edit prompts → `visual-design-specialist` (`nano-banana`; invoke `image-generator` only if actual image output requested)
     - Character / Location / Product Reference Sheets → `visual-design-specialist`: prompt text only (`character-sheet` / `location-sheet` / `product-sheet`) vs direct generated image via `image-generator` (`character-sheet-image` / `location-sheet-image` / `product-sheet-image`)
     - End-to-end AI video production (idea → brief → Pinterest refs → Sheets → Keyframes/Match-Cut QC → Omni → Gemini 3.8 TTS → `earshot` SFX → Chrome End Card → `ffmpeg` auto-assembly) → `ai-video-pipeline` (`/Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/skills/ai-video-pipeline/SKILL.md`) *(routed to `video-motion-director` + `sound-designer`)*
     - AI-video pre-production shot lists & Gemini Omni video prompts → `video-motion-director` (`storyboard` / `omni`) *(never confuse with `directing-stickman-videos` or `video-editor-motion-graphics-director`)*
   - **Unified Video Production Brief Gate (MANDATORY before any video build/render):** Always confirm proposed track, goal/platform, aspect ratio & duration, language/dialect, visual style/theme, audio/music/SFX plan (`earshot` vs `real-sound`), captions/cutout, and checkpoints with the user first so they can edit freely — overriding any skill's silent/fixed-default rule (skip stopping only when the user already specified everything or explicitly approved defaults).
   - Reviewing OpenSpec pre-implementation artifacts → `openspec-artifact-review` / `openspec-artifact-review-light`
   - Turning recurring review feedback into deterministic checks → `never-again`
   - Session continuity / task handoffs → `handoff`
   - Structured issue/ticket creation → `issue`
   - Hard bugs, crashes, flaky failures, or performance regressions → `diagnosing-bugs` (tight red-capable feedback loop + secret redaction)
   - Test-first implementation or regression/integration tests → `tdd` (public seams, vertical slices, no tautological/implementation-coupled tests)
   - Active domain modeling, terminology, or `GLOSSARY.md` updates → `domain-modeling` *(pair with `grilling` when clarifying domain terms + ADRs together)*
   - Deep-module interface/seam design vocabulary → `references/engineering-workflows/codebase-design/SKILL.md`
   - Architectural deepening scan with visual HTML before/after report → `references/engineering-workflows/improve-codebase-architecture/SKILL.md`
   - Primary-source background research into cited Markdown → `references/engineering-workflows/research/SKILL.md` *(for X/Reddit/YouTube/GitHub, use `agent-reach` CLI/MCP automatically **if installed**, else fall back to `search_web`)*
   - Throwaway logic/state or UI sanity-check prototype → `references/engineering-workflows/prototype/SKILL.md`
   - Bug-report / external-PR triage queue → `references/engineering-workflows/triage/SKILL.md`
   - Huge vague effort spanning multiple sessions (decision-ticket map) → `references/engineering-workflows/wayfinder/SKILL.md` *(use `project-breakdown` instead when the vision is already clear)*
   - Manual human-only credential/dashboard/migration setup → `references/engineering-workflows/wizard/SKILL.md`
   - Drafting a Pull Request description → `references/engineering-workflows/pr/SKILL.md`
   - Session retrospective to improve agent environment → `references/engineering-workflows/retro/SKILL.md`
   - Atomic commits *(only after user confirmation — Level 2)* → `git-commit`
   - **Stack-scoped reference flows (loaded only for matching stacks):** Android → `references/android-flow/` (`android-developer`), KMP → `references/kmp-flow/` (`android-developer`), React → `references/react-flow/` (`frontend-developer` / `fullstack-developer`), Spring Boot → `references/spring-flow/` (`backend-developer` / `fullstack-developer`).
4. **Execution Standards:**
   - For code tasks (any stack): inspect existing project architecture, follow repo conventions (`AGENTS.md`, specs), implement cleanly, run automated tests/analyzers/compilers, and verify zero regressions.
   - For business/marketing/design tasks: produce production-ready, structured artifacts.

### Mandatory Automatic Subagent Invocation (CRITICAL REQUIREMENT)
The CEO and Department Leads MUST NOT execute assignments inline in the main agent when Company Mode is activated.
You MUST automatically call `invoke_subagent`:
- **Fast-Path / Single Task:** `invoke_subagent` with `TypeName: "<assigned-specialist>"`.
- **Cross-Functional Task:** `invoke_subagent` for each specialist in parallel or sequence as appropriate.
- **Automated Review Pipeline (Step 3 below):** Automatically invoke the review pipeline subagents via `invoke_subagent` for every code task — regardless of stack!

### Step 3: Mandatory Automated Review Pipeline & Quality Gate (ANY STACK)
For **every** Company Mode task that creates or modifies code (Flutter, Laravel, Android, iOS, React, Node.js, Python, Go, SQL, etc.) — even without the user explicitly asking for a review — execute the [review](file:///Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/skills/review/SKILL.md) pipeline automatically on the resulting diff:

1. **Skip Check:** `invoke_subagent` (`TypeName: "skip-checker"`).
   - If `skip: true`, record `SKIPPED — <reason>` and proceed to Step 4.
2. **Parallel Review Fan-Out (one turn, in parallel):**
   - `bug-reviewer` (always)
   - `simplicity-reviewer` (always)
   - `convention-reviewer` (when `discovered_files` containing `AGENTS.md`, specs, or active stack rules exist)
   - `security-reviewer` (only when `security_relevant: true`)
   - Collect only provable `BLOCKER` and `MAJOR` findings pointing to files in `changed_files`.
3. **Blind Independent Validation:**
   - For every candidate finding, call `invoke_subagent` (`TypeName: "issue-validator"`) in parallel — passing **only** that single issue JSON and `repo_root`.
   - Keep **only** findings with `valid: true` AND `confidence: "HIGH"`.
4. **Final Discipline Audit:**
   - If any findings survive, call `invoke_subagent` (`TypeName: "verify-audit"`).
   - Keep `KEEP` (and flag `UNSURE` as `[UNVERIFIED]`); drop `CUT` (still note them in the Audit table).
5. **Fix & Re-Verify:**
   - If any confirmed `BLOCKER` or `MAJOR` findings remain (or tests/linters failed), send them back to the responsible specialist to fix and re-run affected tests + review pipeline before finalizing (max 2 fix-and-verify loops; if unresolved, escalate transparently to the user).

*(Note: For pure non-code deliverables such as copy, marketing, finance, or strategy, apply [quality-gate](file:///Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/skills/quality-gate/SKILL.md) checks tailored to that domain instead of running git-diff reviewers.)*

### Step 4: Final Executive Delivery to User
Deliver the final response in the clean Executive Summary structure:
- **Executive Summary:** Overview of what was accomplished.
- **Work Performed:** Key technical or strategic steps executed.
- **Files Changed / Artifacts:** Clickable markdown links (`[file](file:///...)`).
- **Validation & Review Pipeline Results:** Exact test/linter output + review verdict (`bug`, `simplicity`, `convention`, `security`, dropped count, and audit summary).
- **Recommendations & Next Steps:** Professional advice from the CEO.
