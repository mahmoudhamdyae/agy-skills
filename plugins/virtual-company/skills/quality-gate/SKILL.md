---
name: quality-gate
description: >-
  Cross-stack verification and approval pipeline enforced by Department Leads, QA,
  and the CEO before any Global Virtual Company deliverable is finalized and presented.
---

# Company Quality Assurance Gate

Before any assignment is reported as complete, it must pass through this gate:

## 1. Requirement Fulfillment
- Every item in the user's prompt is explicitly addressed with zero unrequested scope creep.

## 2. Automated Cross-Stack Code Review Pipeline (For Any Code Change)
Run the [review](file:///Users/mahmoudhamdyae/.gemini/config/plugins/virtual-company/skills/review/SKILL.md) pipeline automatically via `invoke_subagent`:
1. **`skip-checker`** — skips docs/lockfiles/version-only bumps; flags `security_relevant`.
2. **Parallel reviewers** (one turn):
   - `bug-reviewer` — provable `BLOCKER`/`MAJOR` logic, type, null, boundary, and async bugs.
   - `simplicity-reviewer` — provable `BLOCKER`/`MAJOR` YAGNI / over-complication per unit.
   - `convention-reviewer` — verbatim violations of `AGENTS.md`, specs, or active stack rules.
   - `security-reviewer` *(only when `security_relevant: true`)* — provable security flaws, behavior deviations, and missing spec'd test coverage.
3. **`issue-validator`** (blind, one per finding in parallel) — keeps only `valid: true` + `confidence: "HIGH"`.
4. **`verify-audit`** — final `KEEP` / `CUT` / `UNSURE` audit pass against real code and git state.

An empty finding list after review is a **PASS**. Any confirmed `BLOCKER`/`MAJOR` finding must be fixed (or transparently escalated with spec trade-offs if `contradicts_spec: true`) before sign-off.

## 3. Hard Verification Evidence (Never Audited Away)
- **For Code:** Run tests, static analysis, or compiler verification. Report exact command output. Failing tests or compiler errors ALWAYS fail the gate.
- **For Copy/Docs:** Verify spelling, grammar, tone consistency, and factual accuracy against actual systems.
- **For Architecture/Strategy:** Verify feasibility, clear trade-offs, and risk identification.

## 4. No Unintended Side-Effects & Safety Check
- Verify unrelated files or configs were not altered (`git status` / delta summary).
- Ensure no hardcoded secrets, passwords, tokens, or unapproved destructive actions are included.
