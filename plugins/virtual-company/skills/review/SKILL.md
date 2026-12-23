---
name: review
description: >-
  Cross-stack diff and PR review pipeline for Antigravity and the Global Virtual Company.
  Runs skip-checker -> parallel bug/simplicity/convention (+ security when needed) reviewers
  -> independent blind issue-validator per finding -> verify-audit discipline pass.
  Reports only provable BLOCKER and MAJOR issues locally or as a GitHub PR comment review.
---

# Review (Antigravity Cross-Stack Pipeline)

Review one change across **any language or stack** and report only **provable `BLOCKER` and `MAJOR` findings**. No opinions, no style, no nits. An empty report is a good result.

This skill is **read-only** on repository code (it reports findings; callers fix them separately).

## Pipeline Agents (Global Virtual Company)

| Agent (`TypeName`) | When It Runs | Role |
|---|---|---|
| `skip-checker` | Always | Decides `skip: true|false` and `security_relevant: true|false`. |
| `bug-reviewer` | Unless skipped | Provable logic, crash, type, null, boundary, and async bugs. |
| `simplicity-reviewer` | Unless skipped | Provable YAGNI / over-complication per unit (`abstraction`, `just-in-case`, `premature-optimization`, `rare-edge-case`, `less-code`, `spec-complexity`). |
| `convention-reviewer` | Unless skipped (when `discovered_files` non-empty) | Verbatim violations of discovered project markdown rules (`AGENTS.md`, specs, contracts). |
| `security-reviewer` | Only when `security_relevant: true` | Provable security flaws, behavior deviation, and missing test coverage of spec'd behavior. |
| `issue-validator` | Once per candidate finding (parallel, blind) | Independent verification with NO full diff or sibling findings; drops anything not `valid: true` + `confidence: HIGH`. |
| `verify-audit` | Once on surviving findings | Final discipline pass (`KEEP` / `CUT` / `UNSURE`) checking actual code, git state, and quoted rules. |

Always dispatch reviewers via Antigravity's `invoke_subagent` tool (`TypeName: "<agent-name>"`, `Model: "inherit"`).

## 1. Resolve the Target

- **PR mode:** When given a PR number, `#<number>`, or GitHub PR URL:
  - Run `gh pr view <pr> --json number,url,headRefOid,baseRefName,state`.
  - `diff_command` = `gh pr diff <number>`
  - `changed_files` = `gh pr diff <number> --name-only`
  - If current `HEAD` != `headRefOid`, fetch PR head into a detached temp worktree under `mktemp -d` and remove it in cleanup.
- **Local mode (default):** Covers committed **and** uncommitted work including untracked files:
  - `repo_root` = `git rev-parse --show-toplevel`
  - Base branch: `origin/HEAD` (without `origin/`), or first existing of `main`, `master`.
  - `base` = `git merge-base HEAD <base>` (prefer `origin/<base>` when present).
  - `diff_command` = `cd <repo_root> && git diff <base>; git ls-files --others --exclude-standard -z | xargs -0 -I{} git diff --no-index /dev/null {}`
  - `changed_files` = `git diff --name-only <base>` plus `git ls-files --others --exclude-standard`.
- If `changed_files` is empty, report `Nothing to review.` and stop.
- Optional `--comment`: posts one `COMMENT` review via `gh api repos/{owner}/{repo}/pulls/<number>/reviews --method POST --input <temp>/review.json` (only after explicit user confirmation unless the user passed `--comment` directly). Never `APPROVE`, `REQUEST_CHANGES`, or merge.

## 2. Skip Check

Call `invoke_subagent` with `TypeName: "skip-checker"` passing `diff_command`, `changed_files`, and `repo_root`.
- If JSON is invalid or missing `security_relevant`, treat as `{"skip": false, "security_relevant": true}`.
- If `skip` is `true`, return `Verdict: SKIPPED — <reason>` and stop.

## 3. Discover Ground-Truth Context

Collect absolute paths into `discovered_files` (only files that exist):
- `AGENTS.md` at `repo_root` and in folders of changed files.
- `.specify/memory/constitution.md` when present.
- Relevant specs/contracts/decisions (`openspec/changes/<change>/`, `specs/<feature>/`, `contracts/`, `docs/decisions/`).
- Active stack rules (e.g., Flutter/Laravel/Android rule files when applicable to the repo).

Write a factual 5–10 line `diff_summary` (modules, types, functions touched — zero opinions).

## 4. Parallel Review Fan-Out

In **one turn**, call `invoke_subagent` in parallel for:
1. `bug-reviewer` (always)
2. `simplicity-reviewer` (always)
3. `convention-reviewer` (when `discovered_files` is non-empty)
4. `security-reviewer` (only when `security_relevant` is `true`)

Pass each: `diff_command`, `repo_root`, `changed_files`, `diff_summary`, `discovered_files`. Do NOT share your own suspicions.

Merge all `issues` arrays, keeping only items that:
- have severity `BLOCKER` or `MAJOR`,
- have a valid `file` and integer `line`,
- reference a file in `changed_files`.

Deduplicate overlapping findings on the same `file` and nearby `line` describing the same problem (keep higher severity, then clearer evidence).

## 5. Blind Independent Validation

If candidate findings remain, call `invoke_subagent` with `TypeName: "issue-validator"` **once per finding in parallel**, passing **only** that single `issue` JSON and `repo_root` (no full diff, no other findings).

Keep **only** findings returning `valid: true` AND `confidence: "HIGH"`. Record the count of dropped findings.

## 6. Final Audit Discipline Pass

If surviving findings remain, call `invoke_subagent` with `TypeName: "verify-audit"` passing the numbered findings, `changed_files`, `discovered_files`, and `repo_root`.

Apply each row from the returned audit table:
- `KEEP` → stays unchanged.
- `CUT` → removed from final findings (still shown in audit table).
- `UNSURE` → stays, prefixed with `[UNVERIFIED]`.

## 7. Report Format

```markdown
## Review: <target — branch vs base, or PR #N>

Verdict: <N blockers, M major> | No blocker or major findings | SKIPPED — <reason>
Reviewers: bug, simplicity[, convention][, security] · <K> dropped by validation

### Findings
1. **BLOCKER · bug** `path/file.ext:42` — <title>
   <explanation>
   Trigger: <trigger>

### Audit
<markdown table from verify-audit, including CUT rows>
```

Clean up any temporary PR worktree or scratch directory created during the run.
