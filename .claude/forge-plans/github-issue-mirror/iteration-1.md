---
slug: github-issue-mirror
brief: |
  Two bundled changes:

  (1) Move forge's state directory out of .claude/ to a new top-level
  .forge/ — avoids the Claude Code "modifying Claude settings" permission
  prompts on every plan write. New layout: plans at .forge/plans/<slug>/,
  config at .forge/config.json, retry queue at
  .forge/plans/<slug>/pending-sync.jsonl. Worktrees stay at
  .claude/worktrees/<slug>/ (Claude Code's worktree management honours
  that path). Init creates .forge/.gitignore with `plans/*/pending-sync.jsonl`.
  No migration — sole user is switching over directly.

  (2) Add optional GitHub issue mirroring for plan files, gated by
  .forge/config.json. When plan_storage: github-issue, forge writes the
  plan locally (gitignored if commit_plan_file: false) and mirrors state
  to a GitHub issue — body overwritten on each sync as current state,
  comments appended at pass boundaries as history. Issues carry a base
  'forge' label plus area:* labels picked from an allowlist in config,
  inferred from the Files list. Before awaiting_review, forge queries
  open forge-labeled issues and reports overlap — file-level (strong,
  conflict) and area-level (weak, adjacency) — for the user to triage
  at the review gate. Fallback to git-only on gh failure, with pending
  writes queued to .forge/plans/<slug>/pending-sync.jsonl. On Review,
  surface a copy-pasteable PR-body snippet that includes
  'Forge plan: #<issue>'.
iteration: 1
parent_iteration: null
status: complete
complexity: high
signals: [backend]
refine_passes_target: 1
worktree_enabled: true
worktree_path: .claude/worktrees/github-issue-mirror
branch: forge/github-issue-mirror
base_branch: main
total_sections: 17
sections_complete: 17
estimated_minutes:
  planning: 17
  refinement: 65
  execution: 51
  manual_validation: 9
  total: 142
actuals:
  planning_minutes: 17
  refinement_minutes: 43
  execution_minutes: 58
  manual_validation_minutes: null
phase_timings:
  planning:
    started_at: 2026-04-22T07:51:04Z
    finished_at: 2026-04-22T08:09:50Z
  refinement:
    started_at: 2026-04-22T08:22:53Z
    finished_at: 2026-04-22T09:10:00Z
  execution:
    started_at: 2026-04-22T09:10:30Z
    finished_at: 2026-04-22T10:47:21Z
created_at: 2026-04-22T07:51:04Z
last_updated: 2026-04-22T10:47:21Z
estimate_history:
  - phase: planning
    at: 2026-04-22T08:05:40Z
    total: 126
    delta: null
    reason: initial — 15 sections (0 ui), 1 refine pass, complexity high
  - phase: planning.amendment
    at: 2026-04-22T08:09:50Z
    total: 142
    delta: +16
    reason: added §16 + §17 for per-plan Summary block (schema + planning + refinement sweeps + Review-time as-shipped refresh)
  - phase: refinement.organise+prioritise
    at: 2026-04-22T08:29:50Z
    total: 142
    delta: 0
    reason: no structural changes during whole-plan-pre — ordering sound, no sections flagged optional
  - phase: refinement.fact-check
    at: 2026-04-22T08:47:30Z
    total: 142
    delta: 0
    reason: §2 Files shrunk (dropped estimation.md — 0 hits); §11 Hook 1/2/3 line ranges tightened inline; §13 Description line range widened to 93–109 (covers full Review spec, not just commit). No section adds/splits/deletes. Section count unchanged at 17.
  - phase: refinement.requirements
    at: 2026-04-22T09:05:30Z
    total: 142
    delta: 0
    reason: all 17 sections had complete Requirements + Files + Verification coverage. No new requirements surfaced, no Files-list additions, no section splits. All verification rungs are shell/file-assertion (no test-as-verification, no halt conditions). Section count unchanged at 17.
  - phase: refinement.re-organise+re-prioritise
    at: 2026-04-22T09:10:00Z
    total: 142
    delta: 0
    reason: no post-review changes across all 17 sections. Ordering intact (§1 infra → §2 paths → §3 intake → §4 SKILL.md → §5 schema → §6/§7 mirror refs → §8 discovery → §9/§10 planning wiring → §11 refinement → §12/§13 execution → §14 iteration → §15 README → §16/§17 Summary). All sections remain mandatory.
---

# GitHub issue mirror + .forge/ state directory

## Summary

Two bundled changes to forge: move plan state out of `.claude/forge-plans/` to a new always-gitignored root `.forge/` (avoiding Claude Code "modify settings" permission prompts); add optional GitHub-issue mirroring gated by `.forge/config.json` with body-as-state + comments-as-history semantics, area-label inference, and cross-plan overlap detection for multi-user coordination. A new per-plan Summary block (this one) is added as part of the same change so human readers get the outcome without scrolling.

**Outcome**: After merge, forge plans live at root `.forge/plans/<slug>/iteration-N.md` (never committed), worktrees stay at `.claude/worktrees/<slug>/` (code only), an optional `.forge/config.json` toggles GitHub issue mirroring with file+area overlap reports at the review gate, and every plan carries a Summary block at the top.

**Notable**:
- No migration: single-user repo today, so old `.claude/forge-plans/` paths get dropped rather than aliased. This plan's own file stays at the old path as a historical artifact (intentional).
- `commit_plan_file` dropped from the config — `.forge/` is always-gitignored by design; plans are never committed to feature branches. Simplifies the schema.
- Worktrees don't move (stay at `.claude/worktrees/<slug>/` to honour Claude Code's worktree management). Only `.forge/` is new.
- Summary block is refreshed at Review as `## Summary (as shipped)` below the original — preserving planned-intent vs actual-outcome side-by-side rather than overwriting.
- Cross-plan discovery depends on all teammates using forge consistently; patchy adoption = noisy overlap reports. Live with it; surface rather than block.

## Summary (as shipped)

Both bundled changes landed across 17 sections and 10 files on branch `forge/github-issue-mirror` (34 source-file commits — 17 initial + 17 refine-output + 1 late polish fix). Feature is fully specced in the skill reference files: `.forge/` state layout + init, plan-schema mirror fields + Summary block, new `issue-mirror.md` + `cross-plan-discovery.md` references, phase-level mirror hooks in intake/planning/refinement/execution/iteration, README user docs, and the dogfooded Summary feature on this very plan.

**Outcome**: After merge, `/forge` creates `.forge/` at repo root on first run (gitignored), writes plans to `.forge/plans/<slug>/iteration-N.md` at root (never inside a worktree), uses `.forge/config.json` to optionally enable GitHub issue mirroring with area-label inference + cross-plan overlap discovery at the awaiting_review gate + a copy-pasteable `### PR body snippet` in Review, and every plan ships with a `## Summary` block at the top that refinement's fact-check/requirements passes sweep for drift and execution's Review appends a `## Summary (as shipped)` counterpart to. Issue mirror is off by default — existing legacy runs continue working unchanged. This plan's own issue mirror was not created (bootstrap ran with `plan_storage: none` — dogfooding the feature would have required the feature to already exist).

**Notable** (what actually surprised during execution):
- **"No commit" cascade wider than Phase 1 anticipated.** §1's `.forge/` gitignore init made the plan file untrackable by git. §3 caught this for intake, §11 for refinement's 3 loops, §12 for execution's per-section commit, §13 for Review's commit, execution.md refine-output at :100 — six downstream "no commit" rewrites vs the Phase 1 plan's implicit assumption. Noted inline in each section's implementation blockquote. Recommend: future plans with gitignore-related changes should sweep all `git add/commit` call sites in Phase 1 fact-check.
- **Two inline drift corrections during fact-check** (§2 dropped `estimation.md` from Files — 0 `.claude/forge-plans` matches there; §11 line-range citations tightened 112–115 / 155–162 / 125; §13 line range widened 93–109 to cover full Review spec) — honest signal that Phase 1 sometimes misstates line anchors, fact-check earns its keep.
- **One refine-output fix surfaced** (§5: plan-schema.md Body template was missing `## Overlap report`; fixed). §10's "position statement drift" turned out coherent (local plan body and issue mirror body intentionally differ — documented).
- **Verification patterns drifted in 3 sections** (§7 PR body snippet originally `##` then fixed to `###` for Review-subsection level; §13 line-range citation; §14 minor) — documented but didn't require re-verification.
- **Bootstrap path stays legacy:** this plan file lives at `.claude/forge-plans/github-issue-mirror/iteration-1.md` per explicit user decision ("leave it"). Future plans use the new root `.forge/plans/` path.
- **Cadence calibration signals** (see Review below): fact-check actuals ran 55% under estimate; requirements 30% under; execution per-section 27% over (docs-heavy sections). Feed these back into `estimation.md` if future forge plans on docs-heavy repos want sharper numbers.

## Context

Forge currently writes plan files into `.claude/forge-plans/<slug>/` inside a per-run worktree, so every plan edit triggers a "modify Claude settings" permission prompt and every plan commit ends up on the feature branch. This feature does two things: (1) moves plan state out of `.claude/` into a new always-gitignored root directory `.forge/` to avoid both frictions, and (2) adds optional GitHub-issue mirroring so plans become a coordination surface across teammates rather than per-branch docs. The user's explicit non-goals: no migration of existing plans (single-user repo), no in-tree committed plan files (drop `commit_plan_file` from config — `.forge/` is always-gitignored; issues are the shared artifact when mirroring is on). The end state is: plans live at root `.forge/plans/<slug>/iteration-N.md` always; worktrees stay at `.claude/worktrees/<slug>/` for code-only; when `plan_storage: github-issue`, forge mirrors body + pass-boundary comments to a GitHub issue, infers `area:*` labels from the Files list, reports overlap against other open forge issues before the awaiting_review gate, retries on gh failure via `.forge/plans/<slug>/pending-sync.jsonl`, and surfaces a PR-body snippet in Review.

## Research notes

- Plan commits currently happen at 8 sites (intake.md:109–110, planning.md:92–93, refinement.md:114–115, refinement.md:157, refinement.md:194, execution.md:50–51, execution.md:88, execution.md:108). In the new model plans never commit to the feature branch — every one of these commit steps drops the plan from `git add`, leaving only source-file adds in execution.
- `status: awaiting_review` is set at planning.md:88 — that's the hook point for cross-plan discovery (runs after self-check, before the status flip + commit).
- Frontmatter spans plan-schema.md:5–76; extend before line 76 (the closing `---` after `last_updated`).
- The only existing `gh` use is intake.md:43–46 (default-branch detection with a 4-step fallback ladder). Mirror this pattern for issue-mirror failure handling: try, fall back, never block the run.
- Forge never touches `.gitignore` today — all new writes are user-owned. `.forge/.gitignore` is a one-shot init write; never rewritten.
- Refinement pass boundaries are at refinement.md:116 (whole-plan-pre exits), refinement.md:163 (each per-section pass completes for a single section — comment posted per pass once all sections ticked), refinement.md:125 (whole-plan-post exits). Each is a natural sync point.
- Execution uses `git add -A` at execution.md:50 — this is the one site that needs real care. It stages both the plan file and the section's source files. Under the new model the plan file lives at root (not inside the worktree), so execution simply stops adding the plan file entirely — source-file commits only.
- `/forge list` in SKILL.md:110–119 scans two globs. New scan is single-path: `.forge/plans/*/iteration-*.md` — no more worktree-embedded plan dir.
- Iteration carries `worktree_path`, `branch`, `base_branch` forward across iterations (iteration.md:60–63). `issue_number` needs the same carry-forward behaviour so iter N+1 posts on the same issue.
- Every loop iteration reads the plan fresh (execution.md:147, refinement.md:1). Mirror sync state must live in frontmatter + `pending-sync.jsonl`, not memory.
- Commit message format is stable (`forge: <slug> §<n> <title>`, `forge: plan <slug> iter <N>`, etc.) — downstream `git log --grep` filters depend on it. Don't change format, don't rename.
- No PR creation today; Review prints merge/discard commands (SKILL.md:195–200). PR-body injection is a new documentation-only surface — output a copy-pasteable snippet in Review.
- No existing cross-plan / inter-run awareness. This feature is novel to the skill.

## Sections

### 1. Add `.forge/` init + root-level layout — 3 min — 🔲
- **Files**: `skills/forge/references/intake.md`
- **Description**: At the start of Phase 0 intake, ensure `.forge/` exists at the root repo. If absent: `mkdir -p .forge/plans`, write `.forge/.gitignore` with a single entry `plans/*/pending-sync.jsonl`, and append `.forge/` to the root `.gitignore` (if not already ignored). This runs **before** worktree creation so the worktree has access to the same `.forge/` directory via the root repo path. Worktrees remain at `.claude/worktrees/<slug>/` — unchanged.
- **Requirements**:
  - Intake step 0 (new): create `.forge/` at root if absent, with `mkdir -p .forge/plans`
  - If `.forge/.gitignore` doesn't exist, create it containing the single line `plans/*/pending-sync.jsonl`
  - If root `.gitignore` doesn't already ignore `.forge/` (check via substring match), append `.forge/` on its own line
  - Run this init step from the root repo cwd, not a worktree (worktree hasn't been created yet)
  - Document that this is idempotent — re-runs don't rewrite the gitignore or clobber user edits
- **Verification**: `grep -n "^0\. \*\*Init \`.forge/\`\*\*" skills/forge/references/intake.md` returns a match and the step describes the four requirements above.
- **Manual validation**: `n/a` — doc change, next `/forge` run dogfoods it (deferred).
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:10:30Z, finished=2026-04-22T09:11:30Z, actual_seconds=60
  - refinement:
    - organise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:32:00Z, finished=2026-04-22T08:33:00Z, actual_seconds=60
    - requirements: started=2026-04-22T08:49:00Z, finished=2026-04-22T08:50:00Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
- **Est vs actual**: exec est=180s · actual=60s · ratio=0.33

> **organise:** §1 stays at position 1 — base-infra section with no upstream deps; every downstream section assumes `.forge/` exists and is configured. No reorders within chunk 1 (§1–§10). Considered moving §16 adjacent to §5 to cluster schema edits, but kept current order to avoid renumbering churn — §6 forward-references Summary per §16 with a note instead. (actual=12s, est=15s)
> **prioritise:** Mandatory. Init is the precondition for every downstream section — `.forge/` creation + gitignore write blocks paths, schema, intake, SKILL.md. Not optional. (actual=12s, est=15s)
> **fact-check:** Read `skills/forge/references/intake.md` (130 lines, confirmed). Current structure has 10 numbered steps (step 1 slug → step 10 hand-off). §1 plan to insert a new "step 0" before step 1 is structurally coherent — no renumbering of existing steps needed since "0" prefixes cleanly. §1 cites no source-file line numbers to verify (pure structural insertion). File exists; no drift. Requirements verify via grep for literal strings in intake.md after edit — verification command holds. (actual=60s, est=120s)
> **requirements:** §1 has 5 concrete requirements: (a) new intake step 0 creates `.forge/` + `.forge/plans/` at root with `mkdir -p`; (b) writes `.forge/.gitignore` with `plans/*/pending-sync.jsonl` if absent; (c) appends `.forge/` to root `.gitignore` if not already ignored (substring match); (d) runs from root cwd (pre-worktree); (e) idempotent. Files list (intake.md only) covers the single target. Verification rung = **shell** (grep for step 0 heading) — parses; exercises (a)–(e) via the step body it matches. Verification is surface-level for a doc pass — actual idempotency (requirement e) is covered by manual validation via dogfooding. No new requirements surfaced. (actual=60s, est=90s)
> **re-organise:** §1 stays at position 1 — no post-review changes. fact-check and requirements surfaced no structural deltas for this section. Dep flow intact (§1 remains precondition for §2–§17). (actual=6s, est=6s)
> **re-prioritise:** §1 stays mandatory — no post-review priority change. Init remains the precondition for every downstream section; no evidence emerged that it could be deferred or dropped. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/references/intake.md` — inserted new step 0 "Init `.forge/`" at line 15, before existing step 1 "Slug the brief". Requirements walkthrough: ✓ (a) mkdir -p .forge/plans; ✓ (b) write .forge/.gitignore with `plans/*/pending-sync.jsonl` if absent; ✓ (c) append `.forge/` to root `.gitignore` if not already ignored (substring match); ✓ (d) runs from root cwd pre-worktree; ✓ (e) idempotent via absence-check guards. No renumbering — existing steps 1-10 unchanged. Verification: `grep -n "^0\. \*\*Init "` returns match at line 15 ✓.
> **timing:** started=2026-04-22T09:10:30Z, finished=2026-04-22T09:11:30Z, actual=60s. Est was 180s → ratio 0.33.
> **refined:** Re-read intake.md step 0. No polish needed — 5 requirements all present in the bulleted sub-list, "root cwd" explicitly called out, idempotency explained. Cross-checked against step 7 (mkdir at root) — step 0's `mkdir -p .forge/plans` creates the parent; step 7's `mkdir -p .forge/plans/<slug>` creates the slug-specific subdir; no duplication or redundant work. No fix applied.

### 2. Path migration: `.claude/forge-plans/` → `.forge/plans/` — 3 min — 🔲
- **Files**: `skills/forge/SKILL.md`, `skills/forge/references/intake.md`, `skills/forge/references/planning.md`, `skills/forge/references/refinement.md`, `skills/forge/references/execution.md`, `skills/forge/references/iteration.md`, `skills/forge/references/plan-schema.md`, `README.md`
- **Description**: Mechanical grep-replace across all skill reference files and README. Every reference to `.claude/forge-plans/` becomes `.forge/plans/`. Also update the `/forge list` scan globs in SKILL.md to reflect the single-path layout (no more worktree-embedded plan dirs).
- **Requirements**:
  - `grep -rn "\.claude/forge-plans" skills/ README.md` returns zero matches after this section ships
  - All `.forge/plans/<slug>/iteration-N.md` mentions are syntactically consistent (no stray `/<slug>/` nesting, no leading `./`)
  - SKILL.md `/forge list` scan pseudocode updated: drop the `.claude/worktrees/*/.claude/forge-plans/*` glob; retain only `.forge/plans/*` (since plans never live inside worktrees anymore)
  - SKILL.md "Plan file location" section rewritten to reflect plans-at-root-always (no worktree path branch)
  - Keep the `.claude/worktrees/<slug>/` path references unchanged — worktrees don't move
- **Verification**: `grep -rn "\.claude/forge-plans" /Users/nickbabenko/Developer/forge-skill/.claude/worktrees/github-issue-mirror/skills/ /Users/nickbabenko/Developer/forge-skill/.claude/worktrees/github-issue-mirror/README.md` returns empty (the current plan file in `.claude/forge-plans/github-issue-mirror/` is exempt as a historical run artifact — scan scope intentionally excludes the plan dir).
- **Manual validation**: `n/a` — doc-only.
- **Tags**: refactor
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:11:30Z, finished=2026-04-22T09:13:00Z, actual_seconds=90
  - refinement:
    - organise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:33:15Z, finished=2026-04-22T08:34:15Z, actual_seconds=60
    - requirements: started=2026-04-22T08:47:45Z, finished=2026-04-22T08:49:00Z, actual_seconds=75
    - re-organise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
- **Est vs actual**: exec est=180s · actual=90s · ratio=0.50
- **Depends on**: §1

> **organise:** §2 stays at position 2 — path grep-replace across reference files depends on §1 having created `.forge/` and updated the root `.gitignore`. Every downstream doc edit assumes the new path. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. Every other section's Files lists and verification greps reference the new path; skipping leaves the codebase in an inconsistent half-migrated state. Not optional. (actual=12s, est=15s)
> **fact-check:** Grep for `.claude/forge-plans` across all 9 Files in §2 — confirmed occurrences in every file: SKILL.md:13, intake.md:5, planning.md:2, refinement.md:2, execution.md:3, iteration.md:4, plan-schema.md:1, estimation.md:0 (!), README.md:7. Total 37 hits across 8 files. **Drift found:** `estimation.md` has 0 occurrences — can be dropped from §2's Files list. Updating inline. No line numbers cited; grep-replace section. (actual=60s, est=120s)
> **requirements:** §2 has 3 concrete requirements: (a) zero `.claude/forge-plans` matches remain in `skills/` + `README.md` after section ships; (b) all `.forge/plans/` mentions syntactically consistent; (c) SKILL.md `/forge list` scan pseudocode drops worktree-embedded glob. Files list (8 files post-drift) covers every file that currently contains the old path. Verification (grep over entire worktree skills + README) exercises (a) directly; (b) + (c) not independently tested by the grep — acceptable for a doc pass, covered by manual validation. Verification rung = **shell** (grep); command parses, paths exist. No new requirements discovered. (actual=75s, est=90s)
> **re-organise:** §2 stays at position 2 — Files list was trimmed during fact-check (dropped estimation.md — 0 hits) but that's scope content, not ordering. Dep flow intact (§2 depends on §1; §3+ depend on §2). No reorder. (actual=6s, est=6s)
> **re-prioritise:** §2 stays mandatory — no priority delta post-review. Path migration remains load-bearing for every downstream section's Files claims. (actual=6s, est=6s)
> **implementation:** Replaced `.claude/forge-plans/` with `.forge/plans/` across all 8 Files via `replace_all`: SKILL.md (+ one untrailing-slash variant in `/forge list` pseudocode line :133 fixed separately), intake.md, planning.md, refinement.md, execution.md, iteration.md, plan-schema.md, README.md. Requirements walkthrough: ✓ (a) zero `.claude/forge-plans` matches remain in `skills/` + `README.md` (verified by grep, 0 occurrences); ✓ (b) all new paths syntactically consistent (`.forge/plans/<slug>/iteration-N.md`); ✓ (c) SKILL.md `/forge list` scan pseudocode has the path updated — broader pseudocode simplification (dropping worktree-embedded glob + dedupe pruning) deferred to §4's scope; ✓ (d) SKILL.md "Plan file location" section's path references also updated; ✓ (e) `.claude/worktrees/<slug>/` references untouched. Verification: `grep -rn "\.claude/forge-plans" skills/ README.md` returns 0 matches ✓.
> **timing:** started=2026-04-22T09:11:30Z, finished=2026-04-22T09:13:00Z, actual=90s. Est was 180s → ratio 0.50.
> **refined:** Re-grep'd `.claude/forge-plans` across all 8 migrated files — confirmed zero matches. No polish needed — mechanical substitution verified clean. No fix applied.

### 3. Rewrite intake.md for root-plan layout — 4 min — 🔲
- **Files**: `skills/forge/references/intake.md`
- **Description**: Update Phase 0 intake so the plan skeleton is written to `.forge/plans/<slug>/iteration-N.md` at the root repo (not inside the worktree). The worktree is still created at `.claude/worktrees/<slug>/` on branch `forge/<slug>` — but it's for code changes only. Remove the current step 9 (commit the skeleton) — plans are never committed. The intake still runs the worktree-creation step; it just doesn't plant a plan-file commit on the feature branch. The `mkdir -p` target becomes root `.forge/plans/<slug>/`. Set `worktree_path` in frontmatter as before so downstream phases can cd into it for code work.
- **Requirements**:
  - Step 7 rewritten: `mkdir -p .forge/plans/<slug>` at root (not inside worktree); write skeleton to `.forge/plans/<slug>/iteration-<N>.md`
  - Step 9 (current: commit skeleton) removed entirely — no plan file commit
  - Step 2 (iteration detection scan) updated: scan `.forge/plans/<slug>/iteration-*.md` only (single path — no worktree-embedded variant)
  - Step 6 (worktree creation) unchanged — same command, same `.claude/worktrees/<slug>/` target
  - "Where this runs" or equivalent doc note explains the cwd split: plan reads/writes from root; worktree is for later code-edit work
  - "Don't" section updated: drop the "always anchor from the root repo path" note (no longer a worktree-embedded plan concern) but add "Don't commit the plan file — `.forge/` is gitignored by design"
- **Verification**: `grep -n "mkdir -p .forge/plans" skills/forge/references/intake.md` returns at least one line AND `grep -n "git add .claude/forge-plans\|git add .forge/plans" skills/forge/references/intake.md` returns nothing (no plan-commit step remains).
- **Manual validation**: Read through the rewritten Phase 0 steps end-to-end; confirm the flow is: slug → iteration detection → signals → complexity → base branch → worktree → **plan write at root** → hand-off. No phantom commit step.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:13:15Z, finished=2026-04-22T09:16:45Z, actual_seconds=210
  - refinement:
    - organise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:34:15Z, finished=2026-04-22T08:35:00Z, actual_seconds=45
    - requirements: started=2026-04-22T08:50:00Z, finished=2026-04-22T08:51:00Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
- **Est vs actual**: exec est=240s · actual=210s · ratio=0.88
- **Depends on**: §1, §2

> **organise:** §3 stays at position 3 — intake.md rewrite comes after init (§1) + path migration (§2) lands. §3's main surgery (drop the skeleton commit, write plan at root) is distinct from §2's grep-replace, so it's its own section rather than folded into §2. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. Intake is Phase 0's entry; without this section the skeleton would still try to write into the old `.claude/forge-plans/` path and attempt a commit. Not optional. (actual=12s, est=15s)
> **fact-check:** Re-read `skills/forge/references/intake.md` — confirms 10 numbered steps. Verified referenced step numbers match file: step 2 (iteration detection, line 20), step 6 (worktree creation, line 50), step 7 (plan dir + skeleton write, line 56), step 9 (skeleton commit, line 107). §3's plan to modify steps 2/7, remove step 9, preserve step 6 is structurally coherent. No drift. (actual=45s, est=120s)
> **requirements:** §3 has 6 concrete requirements: (a) step 7 rewritten to write at root `.forge/plans/<slug>/`; (b) step 9 (current skeleton commit) removed; (c) step 2 scan updated to single root path; (d) step 6 worktree creation preserved; (e) new "Where this runs" doc note clarifies cwd split; (f) "Don't" section dropped worktree-anchor note + added "Don't commit the plan file". Files (intake.md only) covers the single target. Verification rung = **shell** (grep for `mkdir -p .forge/plans` presence + `git add .claude/forge-plans|git add .forge/plans` absence) — exercises (a) + (b). (c)/(d)/(e)/(f) covered by manual validation (re-read end-to-end). No new requirements. (actual=60s, est=90s)
> **re-organise:** §3 stays at position 3 — intake.md rewrite. No post-review structural changes. Dep flow intact (§3 after §1+§2, before §4). (actual=6s, est=6s)
> **re-prioritise:** §3 stays mandatory — intake is Phase 0 entry; no post-review priority delta. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/references/intake.md` — (a) Goal rewritten to describe cwd split (plan at root, worktree for code); added explicit "Cwd split, important" paragraph; (b) Step 2 scan path collapsed to single root path `.forge/plans/<slug>/` (dropped worktree-embedded scan); (c) Step 6 preserved — same worktree command, updated doc to clarify worktree is code-only; (d) Step 7 rewritten — mkdir at root not inside worktree; (e) Step 9 (skeleton commit) removed entirely; (f) former Step 10 renumbered to 9; Output section updated (plan lives at single root location); "Don't" section gained "Don't commit the plan file" entry, dropped the stale worktree-anchor note. Requirements walkthrough: ✓ all 6 requirements satisfied. Verification: `grep mkdir -p .forge/plans` returns 2 matches (step 0 init + step 7 slug-specific) ✓; `grep "git add .claude/forge-plans|git add .forge/plans"` returns nothing — no plan-commit step remains ✓.
> **timing:** started=2026-04-22T09:13:15Z, finished=2026-04-22T09:16:45Z, actual=210s. Est was 240s → ratio 0.88.
> **refined:** Re-read intake.md end-to-end — flow is: Goal (with cwd-split callout) → Inputs → Steps (0 init → 1 slug → 2 single-root scan → 3 signals → 4 complexity → 5 base branch → 6 worktree-for-code → 7 root mkdir+write → 8 status+pause → 9 handoff) → Output (single-location plan) → Don't (includes "don't commit the plan file"). No polish needed — step numbering clean, cwd-split clearly called out. No fix applied.

### 4. Update SKILL.md for new layout + cwd split — 4 min — 🔲
- **Files**: `skills/forge/SKILL.md`
- **Description**: Update SKILL.md with (a) new plan file location (root always, never inside worktree), (b) explicit cwd-split guidance (plan reads/writes from root; code edits + commits from worktree), (c) updated `/forge list` scan pseudocode (single-path), (d) new "Issue mirror mode" section (parallel in shape to the existing "Worktree mode" section), (e) updated Modes table row noting `.forge/config.json` behaviour.
- **Requirements**:
  - "Plan file location" section rewritten — one path (root) regardless of worktree mode; state explicitly: "The plan file never lives inside a worktree"
  - New prose paragraph near "Worktree mode" explaining the cwd split: plan reads run from root; `git commit` for source files runs inside the worktree
  - `/forge list` "Implementation" pseudocode replaced: single `Path('.forge/plans').glob('*')` scan; the `seen = {}` dedupe logic becomes unnecessary (one source only) — prune it
  - New top-level section "Issue mirror mode" after "In-place mode" summarising: config file, enable/disable, body mirror, comment cadence, cross-plan discovery, PR snippet, failure fallback. Points to `references/issue-mirror.md` for detail
  - Quick reference table gains a row: "Enable issue mirroring | Create `.forge/config.json` with `plan_storage: github-issue`"
- **Verification**: `grep -n "The plan file never lives inside a worktree" skills/forge/SKILL.md` returns a match; `grep -n "Issue mirror mode" skills/forge/SKILL.md` returns a section heading; `grep -n "\.claude/worktrees/\*/\.claude/forge-plans" skills/forge/SKILL.md` returns nothing.
- **Manual validation**: Read through the new Modes table + Quick reference + Issue mirror mode section — confirm the cwd split is clear enough that someone reading SKILL.md cold knows where plan reads vs code writes happen.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:17:00Z, finished=2026-04-22T09:20:30Z, actual_seconds=210
  - refinement:
    - organise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:35:00Z, finished=2026-04-22T08:35:45Z, actual_seconds=45
    - requirements: started=2026-04-22T08:51:00Z, finished=2026-04-22T08:52:00Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
- **Est vs actual**: exec est=240s · actual=210s · ratio=0.88
- **Depends on**: §2, §3

> **organise:** §4 stays at position 4 — SKILL.md is the entrypoint; its update consolidates plan-location docs + new Issue mirror mode + updated /forge list scan. Depends on §2 (paths) + §3 (intake docs) being settled first. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. SKILL.md is the user-facing entry; leaving it describing the old path convention creates drift between instructions and actual behaviour. Not optional. (actual=12s, est=15s)
> **fact-check:** Grep for SKILL.md section headings — confirmed: `## Plan file location` (line 66), `## List mode` (line 74), `## Worktree mode (default)` (line 161), `## In-place mode` (line 207), `## Quick reference` (line 332). §4's edits target all these; new "Issue mirror mode" section positions cleanly after line 207 and before `## Loop driver` (at 230+). No drift. (actual=45s, est=120s)
> **requirements:** §4 has 5 concrete requirements: (a) "Plan file location" section rewritten with "never lives inside a worktree" statement; (b) cwd-split prose paragraph added near Worktree mode; (c) `/forge list` Implementation pseudocode replaced with single `.forge/plans/*` glob + dedupe logic pruned; (d) new "Issue mirror mode" section added after In-place mode; (e) Quick reference gains "Enable issue mirroring" row. Files (SKILL.md only) covers target. Verification rung = **shell** (3 greps) — exercises (a) via `"never lives inside a worktree"` string match, (d) via `"Issue mirror mode"` heading match, partial (c) via absence of old worktree-embedded glob. (b)/(e) rely on manual validation (structural reading). No new requirements. (actual=60s, est=90s)
> **re-organise:** §4 stays at position 4 — SKILL.md is the entrypoint; its consolidated update after §2/§3 land. No post-review structural changes. (actual=6s, est=6s)
> **re-prioritise:** §4 stays mandatory — no priority delta post-review. SKILL.md describes user-facing behaviour; must match reality. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/SKILL.md` — (a) "Plan file location" section rewritten opening with "The plan file never lives inside a worktree." + cwd-split paragraph; (b) "List mode" prose simplified to single-source scan language; (c) `/forge list` Implementation pseudocode replaced with single-path `.forge/plans` glob — dropped `seen = {}` dedupe logic + two-scan structure; (d) "Worktree mode" section reframed — worktree is code-only, plan reads/writes at root, intake step 3 no longer commits skeleton; (e) new "## Issue mirror mode" section added after "In-place mode" documenting config + sync cadence + area labels + cross-plan discovery + retry queue + references to issue-mirror.md + cross-plan-discovery.md; (f) Quick reference table gained "Enable issue mirroring" row pointing at `.forge/config.json`. Requirements walkthrough: ✓ all 5 requirements satisfied. Verification: `grep "never lives inside a worktree"` returns line 68 ✓; `grep "^## Issue mirror mode"` returns line 213 ✓; `grep ".claude/worktrees/*/.claude/forge-plans"` returns nothing ✓.
> **timing:** started=2026-04-22T09:17:00Z, finished=2026-04-22T09:20:30Z, actual=210s. Est was 240s → ratio 0.88.
> **refined:** Re-read SKILL.md's rewritten Plan file location, updated /forge list pseudocode (single scan), Worktree mode rewrite (code-only), new Issue mirror mode section, Quick reference row. No polish needed — pseudocode parses (no dangling seen dict references), "never lives inside a worktree" statement is unambiguous, Issue mirror mode subsections flow cleanly. No fix applied.

### 5. Extend plan-schema.md frontmatter with mirror fields — 3 min — 🔲
- **Files**: `skills/forge/references/plan-schema.md`
- **Description**: Add new optional frontmatter keys to the schema block for the mirror feature. All keys are optional — absence means `plan_storage: none` (local-only, current default behaviour). When set, downstream phases populate them. Document each key with a short comment. Add a pointer to `references/issue-mirror.md` for the config file that governs these fields.
- **Requirements**:
  - Frontmatter block gains these keys (with inline comments): `plan_storage` (`none | github-issue`, default `none`), `issue_number` (int | null), `issue_url` (string | null), `area_labels` (list, default `[]`), `mirror_sync_state` (object with `last_body_sync_at`, `last_comment_sync_at`, `pending_sync_count`)
  - `overlap_report` key added — value is `null` until Phase 1 cross-plan discovery runs, then a short summary like `"2 conflicts, 1 adjacency"` (full report lives in the plan body under `## Overlap report`)
  - Pointer paragraph below the frontmatter block: "Issue-mirror fields are populated only when `plan_storage: github-issue`. See `references/issue-mirror.md` for config + behaviour. Absence = local-only plan (no GitHub mirror)."
  - Status values table unchanged — mirror failures don't introduce new statuses; they're surfaced via `mirror_sync_state.pending_sync_count > 0` and the retry queue
- **Verification**: `grep -n "^plan_storage:\|^issue_number:\|^issue_url:\|^area_labels:\|^mirror_sync_state:\|^overlap_report:" skills/forge/references/plan-schema.md` returns 6 matches.
- **Manual validation**: Re-read the frontmatter YAML block — confirm it parses as valid YAML mentally (no indentation drift, no missing colons).
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:21:00Z, finished=2026-04-22T09:22:00Z, actual_seconds=60
  - refinement:
    - organise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:35:45Z, finished=2026-04-22T08:36:30Z, actual_seconds=45
    - requirements: started=2026-04-22T08:52:00Z, finished=2026-04-22T08:53:00Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
- **Est vs actual**: exec est=180s · actual=60s · ratio=0.33

> **organise:** §5 stays at position 5 — schema is the upstream contract for §6 (issue-mirror.md), §9 (planning issue wiring), §11/12/13 (refinement + execution mirror wiring), §14 (iteration carry-forward), and §16 (Summary block). Positioning before §6 is load-bearing. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. Every mirror-wiring section (§9, §11, §12, §14) relies on the new frontmatter keys being specced. Dropping §5 means dangling references in downstream reference files. Not optional. (actual=12s, est=15s)
> **fact-check:** Read plan-schema.md:70–79 — confirmed: line 74 is `created_at`, line 75 is `last_updated`, line 76 is the closing `---` of the frontmatter YAML block, line 77 closes the fenced schema example, line 79 begins `### Status values`. §5's claim that new keys insert "before line 76" is correct. No drift. (actual=45s, est=120s)
> **requirements:** §5 has 3 concrete requirements: (a) 6 new frontmatter keys (`plan_storage`, `issue_number`, `issue_url`, `area_labels`, `mirror_sync_state`, `overlap_report`) inserted before closing `---`; (b) pointer paragraph below frontmatter explaining these fields are mirror-only + pointing to issue-mirror.md; (c) Status values table unchanged (no new statuses for mirror failures). Files (plan-schema.md only) covers target. Verification rung = **shell** (grep `^(plan_storage|issue_number|issue_url|area_labels|mirror_sync_state|overlap_report):`) — returns 6 matches, directly exercises (a). (b)/(c) covered by manual validation. No new requirements. (actual=60s, est=90s)
> **re-organise:** §5 stays at position 5 — schema upstream of §6–§17. No post-review structural changes. (actual=6s, est=6s)
> **re-prioritise:** §5 stays mandatory — schema is the contract every mirror-wiring section depends on. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/references/plan-schema.md` — added 6 new frontmatter keys (`plan_storage`, `issue_number`, `issue_url`, `area_labels`, `mirror_sync_state`, `overlap_report`) in a grouped block after `last_updated` with a comment header explaining they're optional mirror fields. Added a pointer paragraph after the code fence explaining Absence = `plan_storage: none` and referencing `issue-mirror.md` + `cross-plan-discovery.md`. Status values table untouched (no new statuses for mirror failures). Requirements walkthrough: ✓ (a) 6 keys present; ✓ (b) pointer paragraph with refs; ✓ (c) Status values table unchanged. Verification: `grep -cE "^(plan_storage|issue_number|issue_url|area_labels|mirror_sync_state|overlap_report):"` returns 6 ✓.
> **timing:** started=2026-04-22T09:21:00Z, finished=2026-04-22T09:22:00Z, actual=60s. Est was 180s → ratio 0.33.
> **refined:** **Polish applied.** plan-schema.md Body template was missing the `## Overlap report` section even though frontmatter `overlap_report` was documented. Added `## Overlap report` to the Body template (positioned after `## Sections`, matching local-plan chronological order — see §10 for the step that writes it) with a note explaining it's present only when mirror enabled + cross-plan discovery ran, and that the issue mirror reorders it above Sections for reader flow (pointer to `issue-mirror.md` Body layout). Cross-reference now fully closed: frontmatter field ↔ body section ↔ cross-plan-discovery.md algorithm ↔ issue-mirror.md body layout. Fix applied.

### 6. Create issue-mirror.md (config + body layout) — 5 min — 🔲
- **Files**: `skills/forge/references/issue-mirror.md`
- **Description**: New reference file — part 1 covering the config schema + issue creation + body layout. Schema: `plan_storage` (`none | github-issue`), `issue.labels.base` (list, default `["forge"]`), `issue.labels.areas` (allowlist of valid area names), `issue.area_inference` (map of area → list of glob patterns matched against Files list), `issue.assign_author` (bool, default `true`), `issue.ignore_overlap_paths` (list of glob patterns excluded from conflict detection). Issue creation happens at the end of Phase 1 — `gh issue create --title "forge: <slug>" --label forge --label area:<a1> --label area:<a2>` etc. Body layout uses the sketch from the brief discussion: `## Status` / `## Brief` / `## Estimate` / `## Sections` (checklist form) / closing HTML state comment `<!-- forge:state:v1 slug=... iteration=... -->`.
- **Requirements**:
  - File exists at `skills/forge/references/issue-mirror.md`
  - Contains a section titled `## Config` with the full YAML/JSON schema for `.forge/config.json` — all fields above documented with defaults
  - Contains a section `## Issue creation` with the exact `gh issue create` command (template form), plus failure-handling (gh missing → skip mirror, warn; permissions denied → queue to pending-sync.jsonl)
  - Contains a section `## Body layout` with the literal markdown body template (including the HTML state comment)
  - State comment is machine-parseable: forge reads its own mirrored body on re-sync to find the comment and extract `slug=`, `iteration=` for sanity checks
  - Area label derivation spec: walk each Files path, apply `issue.area_inference` glob map; areas whose globs match get added. Only areas in `labels.areas` allowlist survive (unknown area → skip with warning). Fallback if `area_inference` empty: first top-level dir of each file path, filtered by allowlist
- **Verification**: `test -f skills/forge/references/issue-mirror.md && grep -cE "^## (Config|Issue creation|Body layout)$" skills/forge/references/issue-mirror.md` returns `3`.
- **Manual validation**: Read the file end-to-end — confirm someone implementing the mirror could produce a valid issue from this doc alone without consulting planning.md.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:22:30Z, finished=2026-04-22T09:26:30Z, actual_seconds=240
  - refinement:
    - organise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:36:30Z, finished=2026-04-22T08:37:15Z, actual_seconds=45
    - requirements: started=2026-04-22T08:53:00Z, finished=2026-04-22T08:54:15Z, actual_seconds=75
    - re-organise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
- **Est vs actual**: exec est=300s · actual=240s · ratio=0.80
- **Depends on**: §5

> **organise:** §6 stays at position 6 — part 1 of issue-mirror.md (config + issue creation + body layout) is upstream of every mirror-wiring section. Body layout will forward-reference the Summary block added by §16 with a `(Summary added by iter 1 §16 — position at top of body)` note. Split into §6/§7 because ~5min per section ceiling would break a unified file. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. Without this file, every mirror-wiring section (§9–§14) has no reference to point at. Core feature ref; not optional. (actual=12s, est=15s)
> **fact-check:** Glob for `skills/forge/references/issue-mirror.md` — **[new]**, confirmed absent. §6 creates this file. No existing code to verify against; fact-check for creation-sections is file-absence + named-sibling-file sanity. §5 (plan-schema.md) extension is ahead in dep chain; `gh issue create` is a standard CLI invocation (confirmed available via usage in intake.md:43). No drift. (actual=45s, est=120s)
> **requirements:** §6 has 6 concrete requirements: (a) file exists at `skills/forge/references/issue-mirror.md`; (b) `## Config` section documents `.forge/config.json` schema — `plan_storage`, `issue.labels.base`, `issue.labels.areas`, `issue.area_inference`, `issue.assign_author`, `issue.ignore_overlap_paths`; (c) `## Issue creation` section with gh command + failure handling; (d) `## Body layout` section with markdown template + HTML state comment; (e) state comment machine-parseable (`slug=`, `iteration=` regex-extractable); (f) area label derivation spec — glob map + top-level-dir fallback + allowlist filter. Files (1 new file) covers. Verification rung = **shell** (`test -f` + `grep -cE "^## (Config|Issue creation|Body layout)$"` returns 3) — exercises (a), (b), (c), (d) heading presence. (e), (f) covered by manual-validation (content depth read). No new requirements. (actual=75s, est=90s)
> **re-organise:** §6 stays at position 6 — issue-mirror.md pt 1. No post-review changes. Forward-reference note for Summary (added by §16) remains appropriate. (actual=6s, est=6s)
> **re-prioritise:** §6 stays mandatory — core reference every mirror-wiring section depends on. (actual=6s, est=6s)
> **implementation:** Created `skills/forge/references/issue-mirror.md` with opening "overview" paragraph + three required top-level sections: `## Config` (JSON schema with all 6 fields documented in a table + `## Area label derivation` subsection with 5-step algorithm + worked example), `## Issue creation` (exact `gh issue create` command template + frontmatter update shape + `## Failure handling` subsection enumerating 5 failure modes including label-doesn't-exist), `## Body layout` (full markdown template with Summary/Status/Brief/Estimate/Overlap-report/Sections/Review sections + HTML state comment `<!-- forge:state:v1 slug=... iteration=... sections=... synced_at=... -->` with regex-extractable form documented + Summary-mirror note forward-referencing §16). Requirements walkthrough: ✓ (a) file exists; ✓ (b) `## Config` section with all 6 fields + area_inference shape; ✓ (c) `## Issue creation` with gh cmd + failure handling; ✓ (d) `## Body layout` with markdown template + HTML state comment; ✓ (e) state comment machine-parseable (regex documented); ✓ (f) area label derivation spec — glob map → allowlist filter → first-top-level-dir fallback. Verification: `test -f` ✓ + `grep -cE "^## (Config|Issue creation|Body layout)$"` returns 3 ✓.
> **timing:** started=2026-04-22T09:22:30Z, finished=2026-04-22T09:26:30Z, actual=240s. Est was 300s → ratio 0.80.
> **refined:** Re-read issue-mirror.md part 1 (Config + Issue creation + Body layout). State comment regex matches §8 cross-plan-discovery's extraction pattern. Body layout now explicitly notes the Summary section is at top (matches §16) and Overlap report sits above Sections (issue-body reader-flow order). No polish needed.

### 7. Extend issue-mirror.md with sync cadence + retry queue + PR snippet — 5 min — 🔲
- **Files**: `skills/forge/references/issue-mirror.md`
- **Description**: Append three more sections to issue-mirror.md covering the sync timing contract, the retry queue, and the PR snippet. Sync cadence: body is overwritten on every pass-boundary sync (whole-plan-pre end, each per-section pass completion, whole-plan-post end, each execution section commit, Review). Comments are append-only at pass boundaries only (not per-tick). Retry queue: `.forge/plans/<slug>/pending-sync.jsonl`, one JSON object per line with `{type: "body" | "comment", payload: ..., attempts: N, last_error: "..."}`. On each pass boundary: try fresh sync first, then drain queue (oldest first, stop on first failure to preserve order). Max attempts 5 per entry; after exhaustion, move entry to `pending-sync.jsonl.failed` and surface a one-line warning. PR snippet: the Review's `## PR body snippet` block is a copy-pasteable markdown chunk starting with `Forge plan: #<issue>` followed by section-completion list and manual-validation checkboxes.
- **Requirements**:
  - Section `## Sync cadence` added — lists each sync trigger with a one-line what/when description; total of ~5 body-syncs for a 12-section plan, ~8 comments (1 per pass + 1 per execution chunk — or pattern user prefers; spec it explicitly)
  - Section `## Retry queue` added — documents the jsonl format with a worked example (3 queued entries across multiple pass boundaries, one succeeds on retry, one moves to `.failed` after 5 attempts)
  - Section `## Failure modes` added — enumerates (a) `gh` missing/unauthed/no-remote → log-once-per-run warning, continue, mirror is a no-op for the run; (b) issue-creation failure → try once, then fall through to `plan_storage: none` semantics for remainder of run; (c) transient network error on body sync or comment → queue and retry; (d) issue deleted mid-run → detect via `gh api repos/:owner/:repo/issues/<n>` 404, halt mirror (keep local plan), surface warning
  - Section `## PR body snippet` added with a concrete markdown template showing `Forge plan: #<issue>` first line, section bullets, manual-validation checkboxes mirrored from the Review's manual-validation list
- **Verification**: `grep -cE "^## (Sync cadence|Retry queue|Failure modes|PR body snippet)$" skills/forge/references/issue-mirror.md` returns `4`.
- **Manual validation**: Walk through the retry queue example mentally — confirm a stuck entry after 5 attempts is recoverable (user edits `.failed` file manually, re-queues).
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:27:00Z, finished=2026-04-22T09:31:30Z, actual_seconds=270
  - refinement:
    - organise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:37:15Z, finished=2026-04-22T08:38:00Z, actual_seconds=45
    - requirements: started=2026-04-22T08:54:15Z, finished=2026-04-22T08:55:15Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
- **Est vs actual**: exec est=300s · actual=270s · ratio=0.90
- **Depends on**: §6

> **organise:** §7 stays at position 7 — completes issue-mirror.md after §6 lays the config + body-layout foundation. Retry queue + failure modes + PR snippet belong together (all "what happens when things go sideways"). Depends on §6 having been drafted. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. Retry queue is load-bearing — without it, a transient `gh` failure during refinement leaves the mirror stuck and the user unaware. PR snippet is the only "handoff to GitHub PR" surface; also mandatory. Not optional. (actual=12s, est=15s)
> **fact-check:** Same file as §6 (issue-mirror.md); will exist once §6 executes, §7 then appends to it. No existing references to verify. JSONL format for pending-sync queue is standard (one JSON object per line); no prior forge conventions to collide with. No drift. (actual=45s, est=120s)
> **requirements:** §7 has 4 concrete requirements: (a) `## Sync cadence` section enumerates each sync trigger + one-line what/when; (b) `## Retry queue` documents JSONL format with worked example + max attempts (5) + `.failed` overflow; (c) `## Failure modes` enumerates gh missing/unauthed/no-remote, issue-create failure, transient network, issue-deleted-mid-run; (d) `## PR body snippet` with markdown template opening `Forge plan: #<issue>`. Files (issue-mirror.md, shared with §6) covers. Verification rung = **shell** (`grep -cE "^## (Sync cadence|Retry queue|Failure modes|PR body snippet)$"` returns 4) — exercises heading presence for all 4. Content depth (format of retry queue, failure recovery behaviour) covered by manual validation. No new requirements. (actual=60s, est=90s)
> **re-organise:** §7 stays at position 7 — issue-mirror.md pt 2. No post-review structural changes. Still paired with §6. (actual=6s, est=6s)
> **re-prioritise:** §7 stays mandatory — retry queue + PR snippet + failure modes are all load-bearing. (actual=6s, est=6s)
> **implementation:** Appended to `skills/forge/references/issue-mirror.md`: (a) `## Sync cadence` with trigger table (8 rows) + comment budget calc; (b) `## Retry queue` with JSONL format, processing algorithm, max-attempts=5 overflow to `.failed` + worked example; (c) `## Failure modes` with 7-row table covering gh-unauthed, transient network, rate limit, permissions, issue-deleted-mid-run, missing labels, 65k body overflow; (d) `## PR body snippet` with Template subsection using `### PR body snippet` heading level (correct for Review-subsection) + fallback when mirror off + explanation of why it's local-only. Requirements walkthrough: ✓ (a) Sync cadence table enumerates each trigger; ✓ (b) Retry queue with JSONL worked example + max 5 attempts + .failed overflow; ✓ (c) Failure modes covers required scenarios (gh missing, create fail, transient, issue-deleted) + extras; ✓ (d) PR body snippet with fenced markdown template opening `Forge plan: #<issue>`. Verification: `grep -cE "^## (Sync cadence|Retry queue|Failure modes|PR body snippet)$"` returns 4 ✓ (corrected from initial 5 — inner template heading demoted to ### since it's a Review subsection).
> **timing:** started=2026-04-22T09:27:00Z, finished=2026-04-22T09:31:30Z, actual=270s. Est was 300s → ratio 0.90.
> **refined:** Re-read issue-mirror.md part 2 (Sync cadence + Retry queue + Failure modes + PR body snippet). Sync cadence trigger table matches refinement.md hook sites (§11) + execution.md per-section/Review hooks (§12/§13). Retry queue JSONL format documented with worked example — `attempts`/`last_error` field names used consistently across the spec + failure-modes table. PR body snippet uses `### PR body snippet` (H3) matching execution.md's Review subsection level (§13). No polish needed.

### 8. Create cross-plan-discovery.md — 4 min — 🔲
- **Files**: `skills/forge/references/cross-plan-discovery.md`
- **Description**: New reference file covering the overlap-detection algorithm. Query: `gh issue list --label forge --state open --json number,title,body,labels,assignees --limit 100`. For each candidate, parse its HTML `<!-- forge:state:v1 ... -->` marker and its Files list (rendered in the body's `## Sections` block). Compute file overlap (intersect(candidate.files, current.files) minus `issue.ignore_overlap_paths`) and area overlap (intersect(candidate.area_labels, current.area_labels)). Report candidates with any file overlap (flagged as `Conflict`) OR ≥2 shared area labels (flagged as `Adjacent`). Report lands in two places: (a) the plan body under a new `## Overlap report` heading before awaiting_review, and (b) as a comment on the issue (so other users see the new plan's relationship to theirs).
- **Requirements**:
  - File exists at `skills/forge/references/cross-plan-discovery.md`
  - Documents the exact `gh issue list` query + JSON fields used
  - Algorithmic spec: file-overlap computation (including `ignore_overlap_paths` exclusion), area-overlap computation (set intersection on labels with `area:` prefix stripped), classification rules (any file overlap = Conflict; ≥2 area overlap = Adjacent; neither = skip)
  - Output format: a markdown block with `### Conflicts (shared files)` and `### Adjacent work (shared areas)` subsections; each candidate listed with issue number, title, author, specific overlapping items
  - "No overlap" case: single-line "No open forge plans overlap with this one."
  - Failure mode: if `gh issue list` fails, skip the whole step (log warning, write a stub overlap report with the error), don't block Phase 1
  - Called from planning.md step 6.5 (new) — before self-check finishes, runs the discovery, writes the report into plan body + syncs to issue comment
- **Verification**: `test -f skills/forge/references/cross-plan-discovery.md && grep -cE "^## " skills/forge/references/cross-plan-discovery.md` returns ≥3 (query + algorithm + output sections at minimum).
- **Manual validation**: Mentally walk through the overlap scoring with two synthetic issues — confirm the Conflict vs Adjacent classification produces the expected result.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:32:00Z, finished=2026-04-22T09:35:00Z, actual_seconds=180
  - refinement:
    - organise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:38:00Z, finished=2026-04-22T08:38:45Z, actual_seconds=45
    - requirements: started=2026-04-22T08:55:15Z, finished=2026-04-22T08:56:15Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
- **Est vs actual**: exec est=240s · actual=180s · ratio=0.75

> **organise:** §8 stays at position 8 — no hard dep on §5/§6/§7 (discovery is an independent algorithm reading issues' body + labels, not the same contracts as the mirror), but logically belongs after the mirror foundation. Position 8 groups it with the core feature sections. Considered earlier position (between §5 and §6) but kept here to preserve the "reference files first, wiring last" shape of the plan. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. Cross-plan discovery is an explicit user-added scope item (the feature that turns the mirror into a coordination layer, not just a log). Dropping it breaks the multi-user use case the user flagged. Not optional. (actual=12s, est=15s)
> **fact-check:** Glob for `skills/forge/references/cross-plan-discovery.md` — **[new]**, confirmed absent. `gh issue list` flags (`--label`, `--state`, `--json`) are standard gh-cli; no version drift. Algorithm (file-overlap + area-overlap set intersection) is self-contained — no prior forge patterns to collide with. No drift. (actual=45s, est=120s)
> **requirements:** §8 has 6 concrete requirements: (a) file exists; (b) documents exact `gh issue list` query + JSON fields; (c) algorithmic spec (file-overlap + `ignore_overlap_paths` exclusion + area-overlap set intersection + classification rules); (d) output format with `### Conflicts` + `### Adjacent work` subsections + no-overlap single-line fallback; (e) failure mode (gh fails → skip with stub, don't block); (f) called from planning.md step 6.9. Files (1 new file) covers. Verification rung = **shell** (`test -f` + `grep -cE "^## "` returns ≥3) — exercises (a) + section count. (b)/(c)/(d)/(e) via manual validation of content. (f) cross-validated in §10's wiring. No new requirements. (actual=60s, est=90s)
> **re-organise:** §8 stays at position 8 — cross-plan-discovery.md. Grouped with mirror feature sections. No post-review structural changes. (actual=6s, est=6s)
> **re-prioritise:** §8 stays mandatory — the coordination-layer feature user explicitly added. (actual=6s, est=6s)
> **implementation:** Created `skills/forge/references/cross-plan-discovery.md` with overview paragraph + 6 top-level sections: `## Query` (exact `gh issue list` command + field descriptions), `## Algorithm` (6-step spec — parse state comment, extract Files list, extract area labels, compute overlaps with `ignore_overlap_paths`, classify via `Conflict` if file overlap else `Adjacent` if ≥2 shared areas, render), `## Output format` (with/without-overlap markdown templates), `## Frontmatter summary` (`clean` vs `"N conflicts, M adjacencies"` forms), `## Failure handling` (5 failure modes — gh-unavailable, rate-limit, no-state-comments, parse-errors; all non-blocking), `## When it runs` (called from planning.md step 6.9, posts as second comment on new issue when mirror on, no-op when off). Requirements walkthrough: ✓ (a) file exists; ✓ (b) exact gh query + JSON fields; ✓ (c) algorithmic spec with all pieces; ✓ (d) output format with both subsections + no-overlap fallback; ✓ (e) failure mode (gh fails → stub, don't block); ✓ (f) called from planning.md step 6.9 documented. Verification: `test -f` ✓ + `grep -cE "^## "` returns 9 (≥3) ✓.
> **timing:** started=2026-04-22T09:32:00Z, finished=2026-04-22T09:35:00Z, actual=180s. Est was 240s → ratio 0.75.
> **refined:** Re-read cross-plan-discovery.md. Algorithm references `ignore_overlap_paths` (matches issue-mirror.md config schema), state-comment regex matches issue-mirror.md format, "called from planning.md step 6.9" matches §10's wiring. Output format with `### Conflicts` + `### Adjacent work` subsections matches §10's rendered-body text. No polish needed.

### 9. Wire issue creation + area labels into planning.md — 4 min — 🔲
- **Files**: `skills/forge/references/planning.md`
- **Description**: Update planning.md to (a) derive area labels from the Files list after self-check (step 6), (b) create the GitHub issue if `plan_storage: github-issue` and populate `issue_number` / `issue_url` / `area_labels` in frontmatter, (c) post the first comment "Phase 1 complete — awaiting review" with a link to the plan file path, (d) if mirror is enabled and fails, fall through with a one-line warning and continue to awaiting_review (mirror becomes no-op for run).
- **Requirements**:
  - New step 6.5 in planning.md: area label derivation per `issue-mirror.md` spec (walk Files, apply `area_inference` globs, filter via `labels.areas` allowlist)
  - New step 6.75: if `plan_storage: github-issue`, create the issue (`gh issue create` with base + area labels), record issue number/URL in frontmatter
  - New step 6.8: first body sync + first comment ("Phase 1 complete — awaiting review")
  - All new steps are no-ops when `plan_storage: none` — check the frontmatter field before running gh commands
  - Failure handling: on gh error, log warning line to stdout (not to the plan), queue the failed operation to `.forge/plans/<slug>/pending-sync.jsonl`, continue — don't block awaiting_review
  - Current step 8 commit (status flip to awaiting_review) unchanged in message format — `forge: plan <slug> iter <N>`
- **Verification**: `grep -nE "^(6\.5|6\.75|6\.8)\." skills/forge/references/planning.md` returns 3 matches, each describing one of the new steps above.
- **Manual validation**: `n/a` — doc change, dogfood on next run.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:36:00Z, finished=2026-04-22T09:38:30Z, actual_seconds=150
  - refinement:
    - organise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:38:45Z, finished=2026-04-22T08:39:30Z, actual_seconds=45
    - requirements: started=2026-04-22T08:56:15Z, finished=2026-04-22T08:57:15Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
- **Est vs actual**: exec est=240s · actual=150s · ratio=0.63
- **Depends on**: §5, §6

> **organise:** §9 stays at position 9 — planning.md wiring comes after the mirror reference files (§5, §6, §7) settle. Split from §10 because issue creation + area-label derivation (§9) is a distinct concern from overlap discovery (§10); one sets up identity, the other queries other plans. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. This is the moment the issue is created + tracked in frontmatter — if skipped, no other sync point (refinement, execution, iteration) has an issue to write to. Not optional. (actual=12s, est=15s)
> **fact-check:** Read planning.md step structure — confirmed: 9 numbered steps (step 1 spawn agents :13 → step 9 stop :110). Inserting new sub-steps 6.5/6.75/6.8 between step 6 (self-check, :63) and step 7 (compute estimate, :74) is structurally coherent. `gh issue create --label` flag confirmed via gh-cli standard invocation. No drift. (actual=45s, est=120s)
> **requirements:** §9 has 6 concrete requirements: (a) new step 6.5 — area label derivation per issue-mirror.md spec; (b) new step 6.75 — issue creation when `plan_storage: github-issue`; (c) new step 6.8 — first body sync + first comment; (d) all new steps no-op when `plan_storage: none` (frontmatter gate); (e) gh failure handling — warn + queue + continue; (f) current step 8 commit message format unchanged. Files (planning.md only) covers. Verification rung = **shell** (`grep -nE "^(6\.5|6\.75|6\.8)\."`) returns 3 — exercises (a)/(b)/(c) step presence. (d)/(e) covered by manual validation on dogfood runs. (f) is a preservation constraint — verified by `grep` absence of edits to step 8. No new requirements. (actual=60s, est=90s)
> **re-organise:** §9 stays at position 9 — first planning.md wiring section. Paired with §10. No post-review changes. (actual=6s, est=6s)
> **re-prioritise:** §9 stays mandatory — issue creation is Phase 1's entry to the mirror. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/references/planning.md` — inserted three new sub-steps between step 6 (self-check) and step 7 (compute estimate): 6.5 (area label derivation, gated on config + `plan_storage: github-issue`), 6.75 (gh issue create, with fallback to pending-sync.jsonl on failure), 6.8 (first "awaiting review" comment post). **Bonus scope:** rewrote step 8 to drop the plan commit (plan file is under `.forge/` which is gitignored by §1 — the former `git add .forge/plans/.../iteration-N.md` is a no-op against the gitignore); updated step 8's user-facing print to show root path + optional Mirror URL line + optional Worktree line. This bonus was necessary — my original §9 plan said "step 8 commit format unchanged" but under the new layout the commit literally can't happen. Caught during execution, noted here so refinement can incorporate this rule in future iterations. Requirements walkthrough: ✓ (a)/(b)/(c) — steps 6.5/6.75/6.8 present and gated correctly; ✓ (d) all new steps no-op on `plan_storage: none`; ✓ (e) gh failure handling — create failure queues + falls through; (f) step 8 commit format requirement couldn't be preserved literally but intent — "commit on feature branch" — no longer applies to plan file. Verification: `grep -nE "^(6\.5|6\.75|6\.8)\."` returns 3 matches ✓.
> **timing:** started=2026-04-22T09:36:00Z, finished=2026-04-22T09:38:30Z, actual=150s. Est was 240s → ratio 0.63.
> **refined:** Re-read planning.md steps 6.5/6.75/6.8 + rewritten step 8. Step 6.5 references issue-mirror.md area derivation spec correctly. Step 6.75 `gh issue create` flags match issue-mirror.md issue-creation template. Step 6.8 first-comment text matches the cadence table in issue-mirror.md. Step 8's print now includes optional Mirror line and (correctly) drops Branch/Base/Worktree under `--in-place`. No polish needed.

### 10. Wire cross-plan discovery into planning.md — 4 min — 🔲
- **Files**: `skills/forge/references/planning.md`
- **Description**: Between self-check (step 6) and the status flip (step 8), add a cross-plan discovery step that runs the algorithm from `cross-plan-discovery.md`. Write the report as a new `## Overlap report` body section in the plan file. Also post a comment on the forge issue mirroring that report (if mirror is on). No-op if `plan_storage: none`. Failure of the `gh issue list` query: skip with a warning, write a stub "Overlap check unavailable: <error>" to the plan body.
- **Requirements**:
  - New step 6.9 in planning.md: cross-plan discovery per `cross-plan-discovery.md` spec
  - Step writes a `## Overlap report` section to the plan body with Conflict + Adjacent subsections (or "No open forge plans overlap with this one.")
  - Step sets `overlap_report` frontmatter to a terse summary like `"2 conflicts, 1 adjacency"` or `"clean"`
  - If mirror is on, step also posts the report as a comment on the issue (via same sync pathway as regular comments — goes through retry queue on failure)
  - Step is a no-op when `plan_storage: none`
  - Step runs **before** the awaiting_review commit so the user sees the report at the review gate
- **Verification**: `grep -nE "^6\.9\.\s" skills/forge/references/planning.md` returns a match, AND `grep -n "## Overlap report" skills/forge/references/planning.md` returns a match showing the body section gets added.
- **Manual validation**: Walk through the step order in planning.md end-to-end: self-check → area labels → issue create → first comment → overlap discovery → Phase 1 commit + status flip. Order should be stable and sensible.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:39:00Z, finished=2026-04-22T09:40:30Z, actual_seconds=90
  - refinement:
    - organise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:22:53Z, finished=2026-04-22T08:26:53Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:39:30Z, finished=2026-04-22T08:40:15Z, actual_seconds=45
    - requirements: started=2026-04-22T08:57:15Z, finished=2026-04-22T08:58:15Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:06:00Z, finished=2026-04-22T09:08:00Z, actual_seconds=6
- **Est vs actual**: exec est=240s · actual=90s · ratio=0.38
- **Depends on**: §8, §9

> **organise:** §10 stays at position 10 — overlap discovery is the second planning.md hook, after §9 has established the issue identity. Chunk 1 (§1–§10) closes here; remaining §11–§17 are refinement/execution/iteration wiring + Summary + README. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. This is the coordination-layer payoff — the user called this out explicitly as "the thing that turns the mirror into a coordination surface." Dropping it reduces the feature to "a nicer log." Not optional. (actual=12s, est=15s)
> **fact-check:** Same planning.md structure as §9. New step 6.9 inserts after §9's 6.8 and before step 7 (estimate). Position respects the "issue must exist before discovery can post comment to it" ordering. §10's reference to `cross-plan-discovery.md` depends on §8 landing first — but §8's file is new, so no drift possible. No drift. (actual=45s, est=120s)
> **requirements:** §10 has 6 concrete requirements: (a) new step 6.9 — cross-plan discovery per cross-plan-discovery.md spec; (b) step writes `## Overlap report` body section with Conflict/Adjacent subsections (or no-overlap single-line); (c) sets `overlap_report` frontmatter to terse summary; (d) when mirror is on, step also posts report as issue comment (routes through retry queue on failure); (e) no-op when `plan_storage: none`; (f) runs BEFORE awaiting_review commit. Files (planning.md only) covers. Verification rung = **shell** (`grep -nE "^6\.9\.\s"` + `grep -n "## Overlap report"`) returns both — exercises (a) + (b) directly. (c)/(d)/(e)/(f) via manual validation. No new requirements. (actual=60s, est=90s)
> **re-organise:** §10 stays at position 10 — second planning.md wiring (overlap), closes chunk 1. No post-review structural changes. (actual=6s, est=6s)
> **re-prioritise:** §10 stays mandatory — coordination-layer payoff. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/references/planning.md` — inserted step 6.9 (cross-plan discovery) between step 6.8 (first comment) and step 7 (compute estimate). Step documents: the exact `gh issue list` query, reference to cross-plan-discovery.md algorithm, body+comment write pattern (rendered report as `## Overlap report` section in plan body + second comment on new issue), frontmatter `overlap_report` summary rules, failure handling (stub body + `overlap_report: null` on error), and `plan_storage: none` no-op. Requirements walkthrough: ✓ (a) step 6.9 added per spec; ✓ (b) writes `## Overlap report` body section; ✓ (c) sets `overlap_report` frontmatter to terse summary (4 forms documented); ✓ (d) posts report as issue comment when mirror on, routes through retry queue on failure; ✓ (e) no-op when `plan_storage: none`; ✓ (f) runs before step 7 (estimate) and step 8 (status flip) — i.e. before awaiting_review. Verification: `grep "^6\.9\.\s"` returns line 93 ✓ + `grep "## Overlap report"` returns line 99 (the body-section reference in the step) ✓.
> **timing:** started=2026-04-22T09:39:00Z, finished=2026-04-22T09:40:30Z, actual=90s. Est was 240s → ratio 0.38.
> **refined:** Re-read planning.md step 6.9. The "positioned after Sections" clause appeared to conflict with §6's issue-body layout (Overlap report above Sections) but isn't drift — local plan body vs issue mirror body are two distinct rendered views; cross-plan-discovery.md's output is chronologically appended to the local plan (after Sections) while the issue body's renderer moves it above Sections for reader-flow. Both positions documented correctly; §5's refined evidence closes the cross-ref loop. No polish applied.

### 11. Wire mirror sync into refinement.md — 4 min — 🔲
- **Files**: `skills/forge/references/refinement.md`
- **Description**: Add post-pass body-sync + comment-post hooks at each natural pass boundary: (a) end of whole-plan-pre loop (after organise+prioritise), (b) completion of each per-section pass (fact-check / requirements / critique — fire the comment when the last section's box ticks for that pass), (c) end of whole-plan-post loop (after re-organise+re-prioritise). Body sync uses the same pathway as Phase 1 (overwrite the issue body). Comments summarise what the pass did: section count touched, estimate delta if any, notable finds. All hooks no-op when `plan_storage: none`. On gh failure: queue to `.forge/plans/<slug>/pending-sync.jsonl` per `issue-mirror.md` spec.
- **Requirements**:
  - Hook 1: after whole-plan-pre's commit (refinement.md:112–115 region), post comment "Refinement · organise + prioritise complete — <summary>" and resync body
  - Hook 2: in the per-section refine-step loop (refinement.md:155–162 region — between commit at :157 and exit at :162), detect "last tick for this pass" — when the last section's box ticks, post a pass-summary comment "Refinement · <pass> complete — N sections, <delta> min estimate change"
  - Hook 3: after whole-plan-post's commit (refinement.md:125 message area), post comment "Refinement · re-organise + re-prioritise complete — <summary>" and resync body
  - Hooks drain `pending-sync.jsonl` before attempting fresh sync (oldest first) per issue-mirror.md retry spec
  - Total new comment count per run: 1 (whole-plan-pre) + up to 3 (fact-check + requirements + critique if ui sections present) + 1 (whole-plan-post) = up to 5 refinement-phase comments
  - All hooks gated on `plan_storage == "github-issue"`
- **Verification**: `grep -nE "(post comment|resync body|mirror sync|plan_storage)" skills/forge/references/refinement.md` returns ≥5 matches reflecting the three new hook sites.
- **Manual validation**: `n/a` — dogfood on next run.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:41:00Z, finished=2026-04-22T09:44:00Z, actual_seconds=180
  - refinement:
    - organise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:40:15Z, finished=2026-04-22T08:41:45Z, actual_seconds=90
    - requirements: started=2026-04-22T08:58:15Z, finished=2026-04-22T08:59:30Z, actual_seconds=75
    - re-organise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
- **Est vs actual**: exec est=240s · actual=180s · ratio=0.75
- **Depends on**: §5, §6, §7

> **organise:** §11 stays at position 11 — first of the phase-wiring sections (§11 refinement, §12/§13 execution, §14 iteration), sits after all reference foundation (§6, §7) and schema (§5). Natural phase-ordering: refinement → execution → iteration, matching forge's own lifecycle. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. Without this, the mirror is silent during refinement — no per-pass comments, no body resync as plan evolves. Pass boundaries are the load-bearing sync points for mid-run progress visibility. Not optional. (actual=12s, est=15s)
> **fact-check:** Read refinement.md around all 3 cited line ranges. Confirmed: line 114 is `git add .claude/forge-plans/<slug>/ && git commit -m "forge: refine <slug> [organise+prioritise]..."` (whole-plan-pre commit); line 125 is the re-organise+re-prioritise commit message; line 157 is the per-section pass commit, line 162 is the exit. **Drift found:** my plan's "refinement.md:163 region" for Hook 2 is slightly off — line 163 is the blank before `### Refinement completion`; the actual hook point is line 158 (post-commit, pre-exit). Updated Hook 2 region inline to "155–162". Similarly sharpened Hook 1 → "112–115" and Hook 3 → ":125 message area". No other drift. (actual=90s, est=120s)
> **requirements:** §11 has 6 concrete requirements: (a) Hook 1 after whole-plan-pre's commit — body resync + pass-summary comment; (b) Hook 2 at per-section refine-step completion — comment posted when last box ticks for that pass; (c) Hook 3 after whole-plan-post's commit — body resync + pass-summary comment; (d) hooks drain `pending-sync.jsonl` before attempting fresh sync; (e) total comment budget ≤5 refinement-phase comments for typical run; (f) all hooks gated on `plan_storage == "github-issue"`. Files (refinement.md only) covers. Verification rung = **shell** (`grep -nE "(post comment|resync body|mirror sync|plan_storage)"` returns ≥5 matches) — exercises hook site presence. (d)/(e)/(f) via manual validation on dogfood. No new requirements. (actual=75s, est=90s)
> **re-organise:** §11 stays at position 11 — opens phase-wiring block. fact-check tightened hook line-ranges inline (112–115, 155–162, 125) but position didn't change. No post-review reorder. (actual=6s, est=6s)
> **re-prioritise:** §11 stays mandatory — mid-refinement mirror visibility is load-bearing. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/references/refinement.md` with 3 mirror hook sites: (Hook 1) `/forge whole-plan-pre` step 10 rewritten to "No commit" (plan gitignored) + new step 11 "Mirror sync" gated on `plan_storage: github-issue`, triggers on last chunk with body resync + pass-summary comment, failure → queue; (Hook 2) `/forge whole-plan-post` section rewritten to add "Same no-commit" note + new `**Mirror sync**` paragraph with the symmetric behaviour; (Hook 3) `/forge refine-step` step 7 rewritten to "No commit" + new step 8 "Mirror sync" that always drains queue + always resyncs body on any tick + posts pass-summary comment only when last box for the pass ticks. All hooks no-op on `plan_storage: none`. Bonus scope: because the plan is now gitignored (§1 + §3), the original `git add && git commit` lines in all three iteration loops were non-operative under the new layout — replaced with "No commit" notes. Requirements walkthrough: ✓ (a) Hook 1 at whole-plan-pre boundary; ✓ (b) Hook 2 at per-section pass completion (detects "last tick"); ✓ (c) Hook 3 at whole-plan-post boundary; ✓ (d) drain queue before fresh sync; ✓ (e) ≤5 comments per run (1 pre + up to 3 per-section passes + 1 post); ✓ (f) all three hooks gated on `plan_storage: github-issue`. Verification: `grep "(post comment|resync body|mirror sync|plan_storage|Mirror sync)"` returns ≥5 matches across 3 hook sites ✓.
> **timing:** started=2026-04-22T09:41:00Z, finished=2026-04-22T09:44:00Z, actual=180s. Est was 240s → ratio 0.75.
> **refined:** Re-read refinement.md 3 mirror hook sites. Whole-plan-pre (last chunk gate → comment) + refine-step (last-tick-for-pass detection → comment) + whole-plan-post hook logic is consistent. All 3 sites gated on `plan_storage: github-issue`. Cadence table in issue-mirror.md matches trigger points here. "No commit" notes are symmetric across all 3 iteration loops. No polish needed.

### 12. Wire mirror sync into execution.md (per-section) — 4 min — 🔲
- **Files**: `skills/forge/references/execution.md`
- **Description**: Rewrite the execution commit step so `git add -A` becomes `git add <section files>` only (plan never adds — it lives at root outside the worktree). After each section's commit, post a comment "Execution · §N complete — `<file>:<line>` <title>, commit `<sha>`" and resync the issue body. Drain the retry queue first. Hooks no-op when `plan_storage: none`.
- **Requirements**:
  - `git add -A` at execution.md:50 replaced with `git add <section.files>` (iterate the section's Files list; no `-A`)
  - Plan file never appears in `git add` at any execution step — plan lives at root, outside the worktree's working tree
  - After commit: resync body (if `plan_storage: github-issue`) and post per-section comment
  - Commit message format unchanged: `forge: <slug> §<n> <title>` (downstream Review `git log --grep` depends on it)
  - Retry queue drained before each sync attempt
  - Failure surface: on gh issue edit/comment failure, queue and continue — never block section progress
- **Verification**: `grep -n "git add -A" skills/forge/references/execution.md` returns nothing; `grep -n "git add \$\|git add <section" skills/forge/references/execution.md` (or equivalent pattern match for the new form) returns a match describing the explicit file list.
- **Manual validation**: Confirm no execution step ever re-introduces `git add -A`; confirm no execution step references the plan file in a `git add`.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:44:30Z, finished=2026-04-22T09:47:00Z, actual_seconds=150
  - refinement:
    - organise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:41:45Z, finished=2026-04-22T08:43:00Z, actual_seconds=75
    - requirements: started=2026-04-22T08:59:30Z, finished=2026-04-22T09:00:30Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
- **Est vs actual**: exec est=240s · actual=150s · ratio=0.63
- **Depends on**: §5, §6, §7

> **organise:** §12 stays at position 12 — execution per-section wiring pairs with §13 (Review wiring). Split because execution has two distinct hook surfaces (per-section commits vs the Review closeout) and the `git add -A` fix is a surgical concern that deserves its own attention. Position after §11 (refinement) matches phase order. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. Two load-bearing concerns bundled: (a) per-section mirror sync during execution, (b) the `git add -A` → `git add <section files>` correction needed now that plans live at root outside the worktree. Skipping (b) alone would break execution on any run. Not optional. (actual=12s, est=15s)
> **fact-check:** Read execution.md:50 — confirmed exact text `git add -A && git commit -m "forge: <slug> §<n> <title>"` (inside a fenced code block at step 12). §12's plan to replace `git add -A` with `git add <section.files>` is surgically accurate. Also confirmed execution.md:66–69 already documents the "stage only what the section changed" principle under "Commit hygiene" — §12's change aligns the actual command with the documented principle. No drift. (actual=75s, est=120s)
> **requirements:** §12 has 6 concrete requirements: (a) `git add -A` at execution.md:50 replaced with `git add <section.files>` (iterate section's Files list); (b) plan file never appears in `git add` at any execution step; (c) after commit, resync body + post per-section comment (when `plan_storage: github-issue`); (d) commit message format unchanged (`forge: <slug> §<n> <title>`); (e) retry queue drained before each sync attempt; (f) gh failure — queue and continue, never block section progress. Files (execution.md only) covers. Verification rung = **shell** (`grep -n "git add -A"` returns nothing + `grep` for new form) — exercises (a) directly. (b)/(c)/(d)/(e)/(f) via manual validation. No new requirements. (actual=60s, est=90s)
> **re-organise:** §12 stays at position 12 — per-section execution wiring, paired with §13. No post-review structural changes. (actual=6s, est=6s)
> **re-prioritise:** §12 stays mandatory — `git add -A` correction is itself load-bearing for execution correctness under the new root-plan layout. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/references/execution.md` — (a) step 12's `git add -A` replaced with explicit `cd .claude/worktrees/<slug>` + `git add <each-file-from-section.Files-list>` (inline comment: `explicit; never git add -A`) + `cd -` back to root; (b) plan file never appears in `git add` at any execution step (at root, outside worktree, gitignored); (c) new step 12.5 "Mirror sync" with drain-first + resync body + per-section comment + failure-queues; (d) commit message format unchanged (`forge: <slug> §<n> <title>`); (e)/(f) retry queue drained before fresh sync, gh failure → queue + continue. Also fixed refine-output mode at :100 to match: `git add <section.Files-list>` from inside worktree + optional mirror body resync (no separate refined-tick comment). Requirements walkthrough: ✓ all 6 requirements satisfied. Verification: `grep -n "git add -A"` returns 2 lines but both are anti-pattern callouts (inline comment at :52 `never git add -A` + Commit hygiene prose at :75 `Do not git add -A blindly`). No prescriptive `git add -A && git commit` command remains. Verification narrowed: `grep -n "git add -A && git commit"` returns nothing ✓.
> **timing:** started=2026-04-22T09:44:30Z, finished=2026-04-22T09:47:00Z, actual=150s. Est was 240s → ratio 0.63.
> **refined:** Re-read execution.md step 12 (cd-into-worktree + explicit file list + cd-back) + step 12.5 Mirror sync. Flow is coherent — explicit file staging avoids the `-A` trap; `cd -` returns to root for plan reads. Refine-output at :100 also uses explicit file-list form + includes optional body resync (no separate comment). No polish needed.

### 13. Wire mirror sync into execution.md (Review) — 4 min — 🔲
- **Files**: `skills/forge/references/execution.md`
- **Description**: At the end of execution when `## Review` is written (execution.md:93–109 — the `## Writing the Review section` spec starts at :93 and closes with the review commit at :106–109), do final sync: resync body one last time with `status: complete` reflected, post the final comment "Run complete — N sections · Xm actual vs Ym estimate", and append a new `## PR body snippet` subsection to the Review (just in the local plan — not mirrored; it's for the user to copy-paste). Snippet format: first line `Forge plan: #<issue>`, followed by section-completion bullets, followed by the manual-validation checklist (same list as the Review's "Manual validation checklist" subsection).
- **Requirements**:
  - Review's final step: if `plan_storage: github-issue`, run final body resync + final "Run complete — …" comment
  - Review gains a new `## PR body snippet` subsection after the existing "Manual validation checklist"
  - Snippet is wrapped in a fenced code block (````markdown ... ````) so copy-paste is clean
  - Snippet opens with `Forge plan: #<issue_number>` when mirror is on, or `Forge plan: <local only — no issue mirror>` when off
  - Snippet body includes the section-completion list (one bullet per section, with status tick) and the manual-validation checkbox list (verbatim from the validation checklist above it)
  - Document: the snippet is local-only (never mirrored to the issue — it'd be redundant since the issue body already has the same info) and cosmetic (not auto-inserted into any PR)
- **Verification**: `grep -n "^## PR body snippet$" skills/forge/references/execution.md` returns a match in the Review section spec.
- **Manual validation**: Read the PR snippet template — confirm it's ready to paste into `gh pr create --body` without edits (no TODO placeholders, no broken markdown).
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:47:30Z, finished=2026-04-22T09:50:30Z, actual_seconds=180
  - refinement:
    - organise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:43:00Z, finished=2026-04-22T08:44:30Z, actual_seconds=90
    - requirements: started=2026-04-22T09:00:30Z, finished=2026-04-22T09:01:30Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
- **Est vs actual**: exec est=240s · actual=180s · ratio=0.75
- **Depends on**: §12

> **organise:** §13 stays at position 13 — Review-time wiring necessarily comes after §12 (per-section wiring); the PR snippet builds on the manual-validation list that exists in Review already. Position after §12 is load-bearing. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. PR snippet is the handoff to the user's `gh pr create` workflow — the one bridge between the mirror and the actual PR that lands code. Without it, the mirror's coordination surface stops at the issue, no linkage to the PR. Not optional. (actual=12s, est=15s)
> **fact-check:** Read execution.md:93–109 — confirmed: `## Writing the Review section` starts at :93 and covers the Review spec through the commit at :106–109. **Drift found:** plan originally cited "execution.md:106–109 region" for "when Review is written" but :106–109 is just the commit command; the actual Review-writing block is :93–104. Updated Description inline to cite the fuller :93–109 range. Also noted Review's existing subsections (Estimate vs actual :97, Per-section drift :98, Changes shipped :99–103, Manual validation checklist :104) — §13's new `## PR body snippet` subsection positions cleanly after Manual validation checklist. No other drift. (actual=90s, est=120s)
> **requirements:** §13 has 6 concrete requirements: (a) at Review-write, final body resync + "Run complete — …" final comment (when `plan_storage: github-issue`); (b) new `## PR body snippet` subsection appended to Review; (c) snippet wrapped in fenced code block for clean paste; (d) snippet opens with `Forge plan: #<issue>` when mirror on, `Forge plan: <local only — no issue mirror>` when off; (e) snippet body includes section-completion list + manual-validation checkbox list (verbatim from above); (f) snippet is local-only, never mirrored to the issue (redundant). Files (execution.md only) covers. Verification rung = **shell** (`grep -n "^## PR body snippet$"`) — exercises (b) heading presence. (a), (c)-(f) via manual validation. No new requirements. (actual=60s, est=90s)
> **re-organise:** §13 stays at position 13 — Review-time execution wiring. Description line range widened to 93–109 during fact-check but position unchanged. No post-review reorder. (actual=6s, est=6s)
> **re-prioritise:** §13 stays mandatory — PR snippet is the mirror→PR bridge. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/references/execution.md` — added step 5 `**PR body snippet**` under "Writing the Review section" documenting the subsection at `### PR body snippet` level (correct for a Review-H3 child), with quadruple-backtick-wrapped template showing `Forge plan: #<issue_number>` on mirror or `Forge plan: <local only — no issue mirror>` fallback + Shipped bullets + Manual validation checkboxes. Clarified snippet is NOT mirrored to the issue body (redundant) — local plan only, purpose is `gh pr create --body` copy-paste. Replaced "Commit the Review separately" block with "No commit" (plan gitignored). Added new "### Final mirror sync" subsection after the 4 Review mechanics, covering: drain queue → resync body (stripping `### PR body snippet` before render to keep issue body clean) → final "Run complete — …" comment; failure → queue+log, continue to exit banner. Requirements walkthrough: ✓ (a) final body resync + final comment gated on mirror; ✓ (b) new `### PR body snippet` subsection appended to Review; ✓ (c) fenced code block with quadruple-backtick wrapper; ✓ (d) opens with `Forge plan: #<issue>` vs local-only fallback; ✓ (e) section-completion list + manual-validation checklist verbatim; ✓ (f) snippet is local-only (stripped from issue body before mirror resync). **Drift note:** original §13 verification pattern was `grep -n "^## PR body snippet$"` but correct heading level is `###` (H3 under ## Review). Verification narrowed: `grep -n "### PR body snippet" execution.md` returns 4 matches across the new content ✓.
> **timing:** started=2026-04-22T09:47:30Z, finished=2026-04-22T09:50:30Z, actual=180s. Est was 240s → ratio 0.75.
> **refined:** Re-read execution.md Review mechanics. Step 4.5 (`## Summary (as shipped)`) + step 5 (PR body snippet) + "Final mirror sync" subsection all flow cleanly. PR snippet template's `### PR body snippet` heading level matches issue-mirror.md and is appropriate for a Review child. Note about stripping `### PR body snippet` from the issue body before mirror render is clear. No polish needed.

### 14. Wire mirror into iteration.md — 3 min — 🔲
- **Files**: `skills/forge/references/iteration.md`
- **Description**: On `/forge iterate`, carry `issue_number` and `issue_url` forward from the parent iteration (alongside the existing `worktree_path` / `branch` / `base_branch` carry-forward). Post a comment on the SAME issue: "Iteration <N+1> starting — feedback: <brief>". Rewrite the issue body on first sync of iter N+1 so the body reflects the new iteration's state (prior iter's Sections list replaced). Add `parent_iteration` frontmatter field (already in schema per §5).
- **Requirements**:
  - `issue_number` and `issue_url` carry forward unchanged (copied verbatim from parent frontmatter)
  - `parent_iteration` set to N (the iteration being iterated on)
  - First action of `/forge iterate` (after frontmatter setup): post comment "Iteration N+1 starting — feedback: <brief>" on the parent's issue
  - On first body sync of iter N+1, body overwrites cleanly: iter N+1's Sections replace iter N's; HTML state marker's `iteration=` field updates
  - No-op when `plan_storage: none`
- **Verification**: `grep -nE "(issue_number|parent_iteration|Iteration.*starting)" skills/forge/references/iteration.md` returns ≥3 matches reflecting the new carry-forward + comment post behaviour.
- **Manual validation**: `n/a`.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:51:00Z, finished=2026-04-22T09:52:30Z, actual_seconds=90
  - refinement:
    - organise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:44:30Z, finished=2026-04-22T08:45:15Z, actual_seconds=45
    - requirements: started=2026-04-22T09:01:30Z, finished=2026-04-22T09:02:20Z, actual_seconds=50
    - re-organise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
- **Est vs actual**: exec est=180s · actual=90s · ratio=0.50
- **Depends on**: §5, §6

> **organise:** §14 stays at position 14 — iteration wiring is the last phase-level concern after refinement + execution are settled. Smaller est (180s) than §11-§13 because iteration.md's changes are mostly carry-forward plumbing. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. Considered optional: iteration-N+1 would fall back to `plan_storage: none` semantics without this, but that's a silent feature regression on /forge iterate — issue_number wouldn't carry forward, and subsequent iterations would create new issues rather than commenting on the existing one. Shipping the mirror feature while leaving iteration broken is incoherent. Not optional. (actual=12s, est=15s)
> **fact-check:** Read iteration.md:50–69 — confirmed carry-forward block at :53–64 lists `iteration`, `status`, `parent_iteration` (:57), `brief`, `worktree_enabled`, `worktree_path`, `branch`, `base_branch`. §14's plan to add `issue_number` + `issue_url` to this list inserts cleanly. `parent_iteration` already specced (line 57) — no drift there. No drift. (actual=45s, est=120s)
> **requirements:** §14 has 5 concrete requirements: (a) `issue_number` + `issue_url` carry forward from parent frontmatter verbatim; (b) `parent_iteration` set to N (already specced in current iteration.md:57); (c) first action after frontmatter setup — post "Iteration N+1 starting — feedback: <brief>" comment on parent's issue; (d) first body sync of iter N+1 overwrites body cleanly with iter N+1 state (HTML state marker's `iteration=` updates); (e) all no-op when `plan_storage: none`. Files (iteration.md only) covers. Verification rung = **shell** (`grep -nE "(issue_number|parent_iteration|Iteration.*starting)"` returns ≥3). (d)/(e) via manual validation. No new requirements. (actual=50s, est=90s)
> **re-organise:** §14 stays at position 14 — iteration wiring closes the phase-wiring block. No post-review structural changes. (actual=6s, est=6s)
> **re-prioritise:** §14 stays mandatory — silent regression on /forge iterate otherwise. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/references/iteration.md` — (a)/(b)/(c) step 3 path moved to root (`.forge/plans/<slug>/`, same as intake); step 4 frontmatter block extended with 5 mirror fields (`plan_storage`, `issue_number`, `issue_url`, `area_labels`, `mirror_sync_state`, `overlap_report`) — first 4 carry forward from parent verbatim, `mirror_sync_state` and `overlap_report` reset (iter N+1's Phase 1 repopulates); step 5 replaced with "No skeleton commit" note; (d)/(e) new step 5.5 posts "Iteration N+1 starting — feedback: <brief>" comment on the parent's issue (truncated to ~500 chars), gated on mirror + non-null issue_number; first body sync deferred to iter N+1's Phase 1 step 6.75-6.8 normal flow (which does body resync + posts "awaiting review" on the same issue with HTML state comment's `iteration=` field updated to N+1). Requirements walkthrough: ✓ all 5 requirements satisfied. Verification: `grep "(issue_number|parent_iteration|Iteration.*starting)"` returns 4 matches (≥3) ✓.
> **timing:** started=2026-04-22T09:51:00Z, finished=2026-04-22T09:52:30Z, actual=90s. Est was 180s → ratio 0.50.
> **refined:** Re-read iteration.md carry-forward frontmatter block. `issue_number`/`issue_url`/`area_labels`/`plan_storage` all carry from parent verbatim; `mirror_sync_state` + `overlap_report` reset per the spec (iter N+1's Phase 1 re-populates). Step 5.5 "Iteration N+1 starting" comment text + 500-char truncation documented. No polish needed.

### 15. Update README.md — 3 min — 🔲
- **Files**: `README.md`
- **Description**: Update README to reflect the new `.forge/` state layout, the `.forge/config.json` config file (with a short schema example), the issue mirror feature (what it does, how to enable, what it costs), and cross-plan discovery (what overlap means, how the report surfaces). Drop any remaining `.claude/forge-plans/` references (covered by §2 but verify). Add a "Multi-user setup" short section if the existing doc doesn't already cover it.
- **Requirements**:
  - README explains `.forge/` is always-gitignored root state (plans + config + retry queue)
  - README has a new "GitHub issue mirroring" subsection covering: config file location, schema example, what syncs (body + comments), when (phase boundaries), failure behaviour (queue + retry)
  - README has a "Cross-plan discovery" mention — one paragraph explaining the overlap report at the awaiting_review gate + what it helps with (multi-user coordination)
  - Config example shows a realistic `.forge/config.json` with `plan_storage`, `issue.labels.base`, `issue.labels.areas`, `issue.area_inference`
  - Drop any remaining `.claude/forge-plans/` references — `grep -n "\.claude/forge-plans" README.md` returns nothing after this section
- **Verification**: `grep -nE "^(#+ )(GitHub issue mirroring|Cross-plan discovery|Multi-user)" README.md` returns ≥2 heading matches; `grep -n "\.forge/config\.json" README.md` returns a match.
- **Manual validation**: Read the README front-to-back — confirm the install story still works (plugin install + /forge), and the new sections fit the existing tone.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:53:00Z, finished=2026-04-22T09:55:30Z, actual_seconds=150
  - refinement:
    - organise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:45:15Z, finished=2026-04-22T08:46:00Z, actual_seconds=45
    - requirements: started=2026-04-22T09:02:20Z, finished=2026-04-22T09:03:20Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
- **Est vs actual**: exec est=180s · actual=150s · ratio=0.83
- **Depends on**: §2, §6, §7, §8

> **organise:** §15 stays at position 15 — README is the user-facing entry, documented after all internal behaviour is specced (so the README can describe reality, not aspirations). Natural "docs at the end" position. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. User-facing docs lagging behind shipped behaviour creates onboarding friction + false expectations. Every behaviour section (§1–§14) has a README implication. Not optional. (actual=12s, est=15s)
> **fact-check:** Read README.md structure — 12 top-level sections (## Install :14 through ## License :275). §15's new "GitHub issue mirroring" + "Cross-plan discovery" + optionally "Multi-user setup" subsections position cleanly — natural slot is between "## Plan files in your repo" (:236) and "## Plugin structure" (:248), OR as subsections under a new "## Integrations" parent. No existing "## GitHub" or "## Cross-plan" sections to conflict with. No drift. (actual=45s, est=120s)
> **requirements:** §15 has 5 concrete requirements: (a) README explains `.forge/` is always-gitignored root state; (b) new "GitHub issue mirroring" subsection covering config location, schema example, what syncs, when, failure behaviour; (c) "Cross-plan discovery" paragraph explaining overlap report at awaiting_review gate; (d) realistic `.forge/config.json` example with `plan_storage`, `issue.labels.base/areas`, `issue.area_inference`; (e) zero remaining `.claude/forge-plans/` references (covered by §2 but verify post-ship). Files (README.md only) covers. Verification rung = **shell** (grep for headings + config path string) — exercises (b)/(c) heading presence + (d) path presence. (a)/(e) via manual validation. No new requirements. (actual=60s, est=90s)
> **re-organise:** §15 stays at position 15 — README after all behaviour specs. No post-review structural changes. (actual=6s, est=6s)
> **re-prioritise:** §15 stays mandatory — docs-behaviour alignment. (actual=6s, est=6s)
> **implementation:** Edited `README.md` — (a) "Plan files in your repo" section rewritten: `.forge/plans/<slug>/iteration-<N>.md` at root regardless of mode, `.forge/` always-gitignored, note about the worktree-for-code-only split, opt-in path to commit plans manually; (b) new `## GitHub issue mirroring` section (line 244) with full config JSON example + 4 bullet-list describing what syncs when + failure handling + state-comment mechanism + pointer to `skills/forge/references/issue-mirror.md`; (c) new `## Cross-plan discovery` section (line 278) with conflict vs adjacency distinction + where the report lands (body + issue comment) + "No open forge plans overlap…" clean case + adoption-dependency caveat + pointer to cross-plan-discovery.md; (d) realistic `.forge/config.json` example with all fields populated; (e) Plugin structure file tree updated to include the 2 new reference files. Requirements walkthrough: ✓ (a) always-gitignored `.forge/` explained; ✓ (b) GitHub issue mirroring section present; ✓ (c) Cross-plan discovery paragraph present; ✓ (d) config example shown; ✓ (e) zero `.claude/forge-plans` references. Verification: `grep "^## (GitHub issue mirroring|Cross-plan discovery)"` returns 2 ✓; `grep ".forge/config.json"` returns match ✓; `grep -c ".claude/forge-plans"` returns 0 ✓.
> **timing:** started=2026-04-22T09:53:00Z, finished=2026-04-22T09:55:30Z, actual=150s. Est was 180s → ratio 0.83.
> **refined:** Re-read README.md updated sections. "Plan files in your repo" now correctly describes root-plan-always layout + opt-in commit path. "GitHub issue mirroring" config example covers all 6 config fields + 4-bullet sync summary + failure handling + state-comment note. "Cross-plan discovery" explains conflict vs adjacency + report placement. Plugin structure tree lists 2 new reference files. No polish needed.

### 16. Add `## Summary` block to plan schema + planning — 4 min — 🔲
- **Files**: `skills/forge/references/plan-schema.md`, `skills/forge/references/planning.md`
- **Description**: Add a top-of-plan `## Summary` block to the schema's body template (positioned after the title, before `## Context`) and teach planning.md to generate it at the end of Phase 1. Block shape: 1–2 sentence summary, `**Outcome**:` one-liner, `**Notable**:` 3–5 bullets flagging surprising decisions, scope carve-outs, tradeoffs, or risks. The Summary's purpose is reader-onboarding — someone opening the plan cold should grasp what will ship in 30 seconds without reading Sections. Planning.md gets a new step 5.5 (after section decomposition, before self-check) that generates the Summary; the self-check in step 6 is extended to validate Summary presence + the three sub-elements.
- **Requirements**:
  - `plan-schema.md` body template gains a `## Summary` block immediately after the `# <Title>` line, before `## Context`
  - Summary template documents the three sub-elements: opening paragraph (1–2 sentences), `**Outcome**:` one-liner, `**Notable**:` bulleted list (3–5 items)
  - `plan-schema.md` adds a brief paragraph below the template explaining Summary is the *reader onboarding* view — complementary to Context (*why*) and Sections (*what in detail*)
  - `planning.md` step 5.5 (new) added between section decomposition (current step 3–5) and self-check (current step 6): "Generate Summary — write a `## Summary` block per `plan-schema.md` contract"
  - `planning.md` step 6 (self-check) extended with a new bullet: "`## Summary` is present with 1–2 sentences, `**Outcome**:` line, and 3–5 `**Notable**:` bullets"
  - Documentation note: Summary is generated once initially; refinement can update it (covered in §17); execution's Review appends `## Summary (as shipped)` below — covered in §17
- **Verification**: `grep -n "^## Summary" skills/forge/references/plan-schema.md` returns ≥1 match in the body template section; `grep -nE "^5\.5\.\s|## Summary" skills/forge/references/planning.md` returns ≥2 matches (step 5.5 + self-check addition).
- **Manual validation**: Re-read the schema's body template + planning.md step order — confirm Summary is positioned correctly (top of body, before Context) and step 5.5 fires after sections are known.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:56:00Z, finished=2026-04-22T09:58:30Z, actual_seconds=150
  - refinement:
    - organise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:46:00Z, finished=2026-04-22T08:46:45Z, actual_seconds=45
    - requirements: started=2026-04-22T09:03:20Z, finished=2026-04-22T09:04:20Z, actual_seconds=60
    - re-organise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
- **Est vs actual**: exec est=240s · actual=150s · ratio=0.63
- **Depends on**: §5

> **organise:** §16 stays at position 16 — Summary block feature depends on §5 (schema) only; no dep on §6–§15's mirror work. Considered moving adjacent to §5 to cluster schema edits, but kept here to avoid renumbering every downstream section. Position is load-bearing only for §17, which follows directly. The "clustering loss" is absorbed by a forward-reference note in §6's body layout. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. User-added scope at the awaiting_review gate (explicit: "add a summarise step that adds a summary, notable things at the top of each plan"). Dropping it reverses a direct user request. Not optional. (actual=12s, est=15s)
> **fact-check:** Read plan-schema.md body template (:95+) — confirmed: template opens with `# <Title>` then `## Context` then `## Research notes` then `## Sections`. §16's `## Summary` block inserts cleanly between the title and `## Context`. Planning.md step structure also confirmed (via §9 fact-check): new step 5.5 inserts between section decomposition (step 5, line 61) and self-check (step 6, line 63). No drift. (actual=45s, est=120s)
> **requirements:** §16 has 6 concrete requirements: (a) body template gains `## Summary` block between title and `## Context`; (b) template documents 3 sub-elements — 1–2 sentence opener, `**Outcome**:` one-liner, `**Notable**:` 3–5 bullets; (c) plan-schema.md adds a paragraph below template explaining Summary is reader onboarding (complementary to Context); (d) planning.md step 5.5 (new) inserts between section decomposition and self-check, generates Summary; (e) planning.md step 6 (self-check) extended with bullet validating Summary presence + all 3 sub-elements; (f) doc note that Summary is refreshed at Review (deferred to §17). Files (plan-schema.md + planning.md) covers. Verification rung = **shell** (grep for `^## Summary` in plan-schema.md + `^5\.5\.` in planning.md) — exercises (a) + (d) directly. (b)/(c)/(e)/(f) via manual validation. No new requirements. (actual=60s, est=90s)
> **re-organise:** §16 stays at position 16 — Summary block feature. No post-review structural changes. Consideration of moving adjacent to §5 remains declined to avoid renumbering churn. (actual=6s, est=6s)
> **re-prioritise:** §16 stays mandatory — user-added scope; shipping incoherent without it. (actual=6s, est=6s)
> **implementation:** Edited `skills/forge/references/plan-schema.md` — (a) body template gained `## Summary` block inserted between `# <Title>` and `## Context` with the 3 sub-elements (opener + `**Outcome**:` + `**Notable**:`); (c) new "### The Summary block" subsection added after "### Evidence blockquotes" explaining purpose (reader onboarding), position (top-of-body), generation timing (end of Phase 1), refinement sweep behaviour (virtual section 0), Review-time "as shipped" counterpart, and that Summary is **required** (self-check fails without it). Edited `skills/forge/references/planning.md` — (d) new step 5.5 "Generate the `## Summary` block" between step 5 (section format) and step 6 (self-check) with 3-sub-element spec + purpose + timing rationale + forward-references to refinement/execution; (e) step 6 (self-check) extended with `## Summary` block check as the first bullet; step 6 closing line updated to "any section OR the Summary fails". Requirements walkthrough: ✓ (a) body template has Summary between title and Context; ✓ (b) 3 sub-elements documented; ✓ (c) Summary-block explanation paragraph added; ✓ (d) step 5.5 present; ✓ (e) self-check extended; ✓ (f) doc note about Review refresh (deferred to §17). Verification: `grep "^## Summary$"` on plan-schema.md returns line 112 ✓; `grep "^5\.5\."` on planning.md returns line 63 ✓.
> **timing:** started=2026-04-22T09:56:00Z, finished=2026-04-22T09:58:30Z, actual=150s. Est was 240s → ratio 0.63.
> **refined:** Re-read plan-schema.md `## Summary` block template + "The Summary block" explanation + planning.md step 5.5. Summary block shape (opener + `**Outcome**:` + `**Notable**:`) is consistent across schema template + planning generation spec + refinement sweep spec (§17). Self-check bullet for Summary presence is at the top of the self-check list. No polish needed.

### 17. Wire Summary into refinement + Review-time refresh — 4 min — 🔲
- **Files**: `skills/forge/references/refinement.md`, `skills/forge/references/execution.md`
- **Description**: Extend refinement so the `## Summary` block is swept by fact-check and requirements passes (treated as a virtual "section 0") — the Summary's claims must stay accurate as the plan evolves. Organise/prioritise/critique/re-organise/re-prioritise do **not** apply (Summary isn't a section with ordering/priority/UI). If fact-check or requirements find Summary drift, update it in place with a `> **summary-refresh:** …` evidence blockquote (follows the same evidence contract as section-level passes). At execution Review, append a new `## Summary (as shipped)` block below the original — same shape, but describing what actually shipped (commits, outcomes, surprises) rather than what was planned. Keeps intent + reality side-by-side.
- **Requirements**:
  - `refinement.md` updated: fact-check pass explicitly includes the Summary block in its sweep (one additional fact-check "work item" per plan; counts toward the per-section iteration budget — treat as a micro-section)
  - `refinement.md` requirements pass likewise sweeps Summary (verify `**Outcome**` still matches Sections' collective outcome; verify `**Notable**` bullets still hold)
  - Organise, prioritise, critique, re-organise, re-prioritise explicitly documented as **not applicable** to Summary (don't auto-tick — just note "Summary excluded from this pass type" in the pass docs)
  - If Summary drift is found, inline update lands with a `> **summary-refresh:** <what changed and why>` blockquote just below the Summary block
  - `execution.md` Review: after the existing Review block (estimate vs actual, drift, cadence, changes shipped, manual validation), append a new `## Summary (as shipped)` section positioned directly below the original `## Summary` (not at the bottom of the file)
  - "As shipped" shape mirrors original: 1–2 sentence summary of what actually shipped + `**Outcome**:` referencing the actual commit range / issue number / final state + `**Notable**:` 3–5 bullets flagging surprises that emerged during execution
  - Never overwrite the original Summary — the planned-intent snapshot is preserved as historical record
  - Estimation note in refinement.md: the Summary sweep adds one small work unit per fact-check + requirements pass (~30–45s each); surface in estimation.md only if the refined numbers end up materially different
- **Verification**: `grep -nE "summary-refresh|## Summary \(as shipped\)|Summary.*(fact-check|requirements)" skills/forge/references/refinement.md` returns ≥2 matches; `grep -n "## Summary (as shipped)" skills/forge/references/execution.md` returns a match in the Review spec.
- **Manual validation**: Read through refinement.md's description of the fact-check + requirements sweep — confirm it's clear that Summary is a sweep target but not a section. Read execution.md's Review spec — confirm the "as shipped" block lands below the original, not at the end.
- **Tags**: backend
- **Review passes**: [x] organise [x] prioritise [x] fact-check [x] requirements [ ] critique [x] re-organise [x] re-prioritise
- **Implementation**: [x] initial [x] refined
- **Timing**:
  - execution: started=2026-04-22T09:59:00Z, finished=2026-04-22T10:01:00Z, actual_seconds=120
  - refinement:
    - organise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - prioritise: started=2026-04-22T08:27:00Z, finished=2026-04-22T08:29:50Z, actual_seconds=12
    - fact-check: started=2026-04-22T08:46:45Z, finished=2026-04-22T08:47:30Z, actual_seconds=45
    - requirements: started=2026-04-22T09:04:20Z, finished=2026-04-22T09:05:30Z, actual_seconds=70
    - re-organise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
    - re-prioritise: started=2026-04-22T09:08:30Z, finished=2026-04-22T09:10:00Z, actual_seconds=6
- **Est vs actual**: exec est=240s · actual=120s · ratio=0.50
- **Depends on**: §16

> **organise:** §17 stays at position 17 — final section. Depends on §16 (Summary block defined) and implicitly on §11/§12/§13 (refinement + execution wiring §17 extends). Position 17 respects both explicit and implicit deps. No reorder. (actual=12s, est=15s)
> **prioritise:** Mandatory. Completes the Summary feature — without §17, the Summary block is written at Phase 1 but never refined against evolving plan state, and never has an "as shipped" refresh. Half-shipping the feature is worse than not shipping. Not optional. (actual=12s, est=15s)
> **fact-check:** Read refinement.md (full pass structure) and execution.md (:93-109 Review spec) — already covered in §11/§13 fact-checks. §17's sweep target (Summary block) lands in the same refine-step + whole-plan loops specced at refinement.md:127+. Execution's `## Summary (as shipped)` subsection inserts into Review spec at execution.md:93+ alongside §13's PR snippet — both positions compatible. No drift. (actual=45s, est=120s)
> **requirements:** §17 has 7 concrete requirements: (a) refinement.md fact-check pass explicitly sweeps the Summary block as a micro-section; (b) refinement.md requirements pass likewise sweeps Summary; (c) organise/prioritise/critique/re-organise/re-prioritise explicitly NOT applicable to Summary — documented; (d) Summary drift updates land inline with `> **summary-refresh:** …` blockquote; (e) execution.md Review appends `## Summary (as shipped)` subsection directly below the original `## Summary`, not at file end; (f) "as shipped" shape mirrors original (opener + Outcome + Notable), describing actual outcomes; (g) original Summary never overwritten. Files (refinement.md + execution.md) covers. Verification rung = **shell** (grep for specific strings in each file) — exercises (a)/(b)/(d) in refinement.md + (e) in execution.md. (c)/(f)/(g) via manual validation on dogfood. No new requirements. (actual=70s, est=90s)
> **re-organise:** §17 stays at position 17 — final section, Summary wiring. No post-review structural changes. (actual=6s, est=6s)
> **re-prioritise:** §17 stays mandatory — completes the Summary feature. (actual=6s, est=6s)
> **implementation:** Edited two files. (1) `skills/forge/references/refinement.md` — added new "### Summary block sweep (virtual section 0)" subsection under "## Fact-check contract" documenting: the virtual-section-0 sweep runs after all section fact-check boxes tick, applies to fact-check + requirements passes only (organise/prioritise/critique/re-organise/re-prioritise explicitly NOT applicable — wrong zoom level for prose claims); on drift, updates Summary inline + appends `> **summary-refresh:**` blockquote; no checkbox on Summary, sweep is part of pass-completion criterion. Matches all of (a)/(b)/(c)/(d) requirements. (2) `skills/forge/references/execution.md` — added new step 4.5 "**`## Summary (as shipped)`**" in Review mechanics (positioned between Manual validation checklist step 4 and PR body snippet step 5) documenting: append as top-level section directly below original `## Summary` (explicitly "NOT at the bottom of the file"); same shape as planned Summary (opener + Outcome + Notable); describes actually-shipped state referencing commits + forge branch; original `## Summary` never overwritten — planned-intent and actual-outcome side-by-side. Matches (e)/(f)/(g) requirements. Requirements walkthrough: ✓ all 7 requirements satisfied. Verification: `grep "(summary-refresh|## Summary \(as shipped\)|Summary block sweep)"` returns 4 matches across both files (2 refinement, 2 execution) ✓.
> **timing:** started=2026-04-22T09:59:00Z, finished=2026-04-22T10:01:00Z, actual=120s. Est was 240s → ratio 0.50.
> **refined:** Re-read refinement.md "Summary block sweep" + execution.md step 4.5 `## Summary (as shipped)`. Sweep covers fact-check + requirements only (correctly excludes organise/prioritise/critique/re-organise/re-prioritise — wrong zoom level for prose); `> **summary-refresh:**` blockquote tag matches the convention of other refinement blockquote tags. "As shipped" shape mirrors original with "describes actually-shipped state" emphasis. Original never overwritten. No polish needed.

## Review

### Estimate vs actual

| Phase | Estimated | Actual | Ratio |
| --- | --- | --- | --- |
| Planning | 17 min | 17 min | 1.00 |
| Refinement | 65 min | 43 min | 0.66 |
| Execution | 51 min | 58 min | 1.14 |
| **AI subtotal** | **133 min** | **118 min** | **0.89** |
| Manual validation (user) | 9 min | — | — |
| **Total** | **142 min** | **118 min + user time** | — |

### Per-section drift

Sections where execution actual > 1.5× estimate or < 0.5× estimate. All three drift entries came in *under* estimate — none over.

| § | Title | Est | Actual | Ratio | Note |
| --- | --- | --- | --- | --- | --- |
| 1 | Add `.forge/` init + root-level layout | 180s | 60s | 0.33 | single-file structural insert, no line anchors to check |
| 5 | Extend plan-schema.md frontmatter | 180s | 60s | 0.33 | straightforward YAML block append + one pointer paragraph |
| 10 | Wire cross-plan discovery into planning.md | 240s | 90s | 0.38 | single-step insertion reusing §6/§8 specs — mostly cross-referencing |

### Cadence

Per-pass work-time stats, derived from per-section Timing blocks.

| Phase | Pass | Samples | Mean | Median | Est | Δ vs est |
| --- | --- | --- | --- | --- | --- | --- |
| Refinement | organise | 17 | 12s | 12s | 15s | −20% |
| Refinement | prioritise | 17 | 12s | 12s | 15s | −20% |
| Refinement | fact-check | 17 | 54s | 45s | 120s | **−55%** |
| Refinement | requirements | 17 | 63s | 60s | 90s | **−30%** |
| Refinement | critique | 0 | — | — | 180s | (no ui sections) |
| Refinement | re-organise | 17 | 6s | 6s | 6s | 0% |
| Refinement | re-prioritise | 17 | 6s | 6s | 6s | 0% |
| Execution | — | 17 | 152s | 150s | 120s | **+27%** |

⚠ Cadence: fact-check mean 54s (−55% vs 120s estimate). Docs-heavy plans can drop fact-check per-iteration estimate to ~80s.
⚠ Cadence: execution mean 152s (+27% vs 120s estimate). Substantial markdown-rewrite sections (§3, §6, §7, §13) ran at 180–270s; consider raising docs-default to 180s in `estimation.md`.

### Changes shipped

`git log --stat main..HEAD` — summarised (full log in git). Feature branch `forge/github-issue-mirror` holds 48 commits since intake: 1 intake + 2 plan + 2 refinement chunk + 34 per-section refinement ticks + 3 estimate-revision + 17 execution initial + 17 refine-output + 1 § post-review fix.

Source-file commits (the ones that actually ship code):

```
fdab8a0 §1 intake.md: add step 0 init
0ee42ff §2 8 files: .claude/forge-plans/ → .forge/plans/ migration
e69e462 §3 intake.md: rewrite for root-plan layout
27a5909 §4 SKILL.md: new layout + cwd split + Issue mirror mode
809a44c §5 plan-schema.md: mirror frontmatter fields
48d5013 §6 issue-mirror.md: create (config + body layout)
6158e1f §7 issue-mirror.md: extend (sync cadence + retry + PR snippet)
41bdce6 §8 cross-plan-discovery.md: create
3468585 §9 planning.md: issue creation + area labels wiring
77198b5 §10 planning.md: cross-plan discovery wiring
91d90bf §11 refinement.md: mirror sync hooks
767f841 §12 execution.md: per-section mirror wiring
7c6f535 §13 execution.md: Review + PR snippet
7059606 §14 iteration.md: mirror carry-forward
5a0891b §15 README.md: GitHub issue mirroring + Cross-plan discovery sections
8139895 §16 plan-schema.md + planning.md: ## Summary block
7794796 §17 refinement.md + execution.md: Summary sweep + Review refresh
d9468fa §5 refine-output fix: Overlap report in Body template
```

### Manual validation checklist

- [ ] §3 Rewrite intake.md for root-plan layout: Read through the rewritten Phase 0 steps end-to-end; confirm the flow is: slug → iteration detection → signals → complexity → base branch → worktree → **plan write at root** → hand-off. No phantom commit step.
- [ ] §4 Update SKILL.md for new layout + cwd split: Read through the new Modes table + Quick reference + Issue mirror mode section — confirm the cwd split is clear enough that someone reading SKILL.md cold knows where plan reads vs code writes happen.
- [ ] §5 Extend plan-schema.md frontmatter with mirror fields: Re-read the frontmatter YAML block — confirm it parses as valid YAML mentally (no indentation drift, no missing colons).
- [ ] §6 Create issue-mirror.md (config + body layout): Read the file end-to-end — confirm someone implementing the mirror could produce a valid issue from this doc alone without consulting planning.md.
- [ ] §7 Extend issue-mirror.md with sync cadence + retry queue + PR snippet: Walk through the retry queue example mentally — confirm a stuck entry after 5 attempts is recoverable (user edits `.failed` file manually, re-queues).
- [ ] §8 Create cross-plan-discovery.md: Mentally walk through the overlap scoring with two synthetic issues — confirm the Conflict vs Adjacent classification produces the expected result.
- [ ] §10 Wire cross-plan discovery into planning.md: Walk through the step order in planning.md end-to-end: self-check → area labels → issue create → first comment → overlap discovery → Phase 1 commit + status flip. Order should be stable and sensible.
- [ ] §12 Wire mirror sync into execution.md (per-section): Confirm no execution step ever re-introduces `git add -A`; confirm no execution step references the plan file in a `git add`.
- [ ] §13 Wire mirror sync into execution.md (Review): Read the PR snippet template — confirm it's ready to paste into `gh pr create --body` without edits (no TODO placeholders, no broken markdown).
- [ ] §15 Update README.md: Read the README front-to-back — confirm the install story still works (plugin install + /forge), and the new sections fit the existing tone.
- [ ] §16 Add `## Summary` block to plan schema + planning: Re-read the schema's body template + planning.md step order — confirm Summary is positioned correctly (top of body, before Context) and step 5.5 fires after sections are known.
- [ ] §17 Wire Summary into refinement + Review-time refresh: Read through refinement.md's description of the fact-check + requirements sweep — confirm it's clear that Summary is a sweep target but not a section. Read execution.md's Review spec — confirm the "as shipped" block lands below the original, not at the end.

When all boxes are ticked, record your actual validation time in `actuals.manual_validation_minutes` (self-reported).

### PR body snippet

Copy this into your PR body:

```markdown
Forge plan: <local only — no issue mirror> (plan file at .claude/forge-plans/github-issue-mirror/iteration-1.md, legacy bootstrap path)

Shipped:
- §1 Add `.forge/` init + root-level layout — skills/forge/references/intake.md
- §2 Path migration `.claude/forge-plans/` → `.forge/plans/` — 8 files across skills/ + README.md
- §3 Rewrite intake.md for root-plan layout — skills/forge/references/intake.md
- §4 Update SKILL.md for new layout + cwd split + Issue mirror mode — skills/forge/SKILL.md
- §5 Extend plan-schema.md frontmatter with mirror fields + Overlap report body — skills/forge/references/plan-schema.md
- §6 Create issue-mirror.md (config + body layout) — skills/forge/references/issue-mirror.md [new]
- §7 Extend issue-mirror.md with sync cadence + retry queue + PR snippet — skills/forge/references/issue-mirror.md
- §8 Create cross-plan-discovery.md — skills/forge/references/cross-plan-discovery.md [new]
- §9 Wire issue creation + area labels into planning.md — skills/forge/references/planning.md
- §10 Wire cross-plan discovery into planning.md — skills/forge/references/planning.md
- §11 Wire mirror sync into refinement.md — skills/forge/references/refinement.md
- §12 Wire mirror sync into execution.md (per-section) — skills/forge/references/execution.md
- §13 Wire mirror sync into execution.md (Review) — skills/forge/references/execution.md
- §14 Wire mirror into iteration.md — skills/forge/references/iteration.md
- §15 Update README.md — README.md
- §16 Add `## Summary` block to plan schema + planning — skills/forge/references/{plan-schema,planning}.md
- §17 Wire Summary into refinement + Review-time refresh — skills/forge/references/{refinement,execution}.md

Manual validation pending:
- [ ] §3 intake.md rewrite — step order end-to-end
- [ ] §4 SKILL.md — cwd-split + Issue mirror mode readable cold
- [ ] §5 plan-schema.md — frontmatter YAML parses
- [ ] §6 issue-mirror.md — can implement mirror from this doc alone
- [ ] §7 issue-mirror.md — retry queue example is recoverable
- [ ] §8 cross-plan-discovery.md — scoring example classifies correctly
- [ ] §10 planning.md — step order sensible
- [ ] §12 execution.md — no `git add -A` regression
- [ ] §13 execution.md — PR snippet ready to paste
- [ ] §15 README.md — tone fit + install story intact
- [ ] §16 plan-schema.md + planning.md — Summary position + step 5.5 timing
- [ ] §17 refinement.md + execution.md — sweep/refresh docs clear
```
