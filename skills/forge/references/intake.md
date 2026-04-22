# Phase 0 — Intake

## Goal

Turn a free-form brief into a stable identifier, a dedicated git worktree, a destination file inside that worktree, and a frontmatter skeleton. Detect signals that downstream phases will route on.

## Inputs

- `args.brief` (string) — the user's brief. If empty, prompt: "What do you want to forge? Give me a few lines."
- `args.flags` — parse for `--in-place` (opt out of worktree isolation; run the whole lifecycle in the root repo on the current branch). Any other flags are ignored.
- Current working directory — used to anchor the root-repo path and to find the active project.

## Steps

0. **Init `.forge/`** (root-level, idempotent). Before worktree creation:
   - `mkdir -p .forge/plans` at the root repo — creates both the top-level directory and the `plans/` subdirectory in one call.
   - If `.forge/.gitignore` doesn't exist, create it containing the single line `plans/*/pending-sync.jsonl`. This keeps retry queues local by default while leaving plan files eligible for the root repo's own gitignore rules to decide.
   - If the root `.gitignore` doesn't already ignore `.forge/` (substring match — check each line for the literal `.forge/`), append `.forge/` on its own line. Forge state is local by default; users can un-ignore deliberately if they want to commit it.
   - Runs from the **root cwd**, not a worktree — the worktree hasn't been created yet.

   This step is a no-op on re-runs: each check (file-exists, substring-match) guards against clobbering existing user edits.

1. **Slug the brief.** Lowercase, kebab-case, ≤4 words, drop articles and filler. Examples:
   - "Add a tab bar to the bottom navigation" → `tab-bar-navigation`
   - "Rename useDraftSave to useAutosaveLegacy across admin" → `rename-usedraftsave`
   - "Migrate the auth middleware off cookies" → `auth-middleware-migration`

2. **Detect iteration number.** Scan for an existing plan under this slug — first in `.claude/worktrees/<slug>/.claude/forge-plans/<slug>/` (the worktree-default case), then in `.claude/forge-plans/<slug>/` (the `--in-place` case). If found, read the highest `iteration-N.md` and use `N+1`. Otherwise `N=1`.

   If a worktree already exists at `.claude/worktrees/<slug>/` for this slug but no plan is inside it, that's stale state from a prior aborted run — pause and ask the user whether to reuse or discard. Do not silently overwrite.

3. **Detect signals.** Quick heuristics from the brief text (don't over-engineer — these are *hints* for downstream routing, not contracts):

   | Signal | Triggers |
   | --- | --- |
   | `ui` | mentions: button, page, screen, modal, layout, design, animation, colour, spacing, component, dark mode, accessibility |
   | `backend` | mentions: api, endpoint, schema, database, migration, query, route, handler |
   | `infra` | mentions: deploy, docker, ci, terraform, env, secret, kubernetes |
   | `refactor` | mentions: rename, extract, move, reorganise, dedupe, consolidate |
   | `bugfix` | mentions: fix, broken, crash, regression, doesn't work, returns wrong |

   A brief can carry multiple signals.

4. **Pick complexity.** Default `normal`. Bump to `high` if any of:
   - Brief mentions ≥3 distinct subsystems.
   - Brief includes "migrate", "rewrite", "rearchitect".
   - Brief mentions deadlines or stakeholders that imply scope pressure.
   Drop to `low` if the brief is one sentence and signals only `refactor` or `bugfix`.

5. **Detect the default branch.** Walk this ladder; stop at the first hit. Record the result as `base_branch`.
   1. `gh repo view --json defaultBranchRef -q .defaultBranchRef.name` (requires `gh` authed and a GitHub remote — the authoritative answer).
   2. `git symbolic-ref --short refs/remotes/origin/HEAD | sed 's@^origin/@@'` (local cache of the remote's HEAD; may be stale, usually correct).
   3. `git rev-parse --verify main` → `main`, else `git rev-parse --verify master` → `master`.
   4. Hard fallback: `main`. Surface a warning line so the user knows detection fell through.

   If `--in-place` was passed, skip this step and set `base_branch: null`.

6. **Create the worktree** (skipped when `--in-place`). Executed from the root repo:
   ```
   git worktree add -b forge/<slug> .claude/worktrees/<slug> <base_branch>
   ```
   This cuts branch `forge/<slug>` from `base_branch` and checks it out at `.claude/worktrees/<slug>/`. If the branch already exists (prior run), pause and ask — don't overwrite. All subsequent steps in this run happen **inside the worktree**. `cd .claude/worktrees/<slug>` or route tool calls with that as the working directory.

7. **Create plan directory + write skeleton.** Inside the worktree (or at root if `--in-place`):
   ```
   mkdir -p .claude/forge-plans/<slug>
   ```
   Write `.claude/forge-plans/<slug>/iteration-<N>.md` with frontmatter only (see `plan-schema.md`). Body is empty for now — Phase 1 fills it.

8. **Initial frontmatter values:**
   ```yaml
   slug: <slug>
   brief: |
     <user brief, verbatim>
   iteration: <N>
   status: planning
   complexity: <low|normal|high>
   signals: [<detected>]
   # No review_passes_target — the four refinement passes (organise, prioritise,
   # fact-check, requirements) are MANDATORY. Critique is mandatory for any
   # section tagged `ui`. Skipping passes is the failure mode this skill
   # was rewritten to prevent.
   refine_passes_target: <0 if low, 1 otherwise>
   worktree_enabled: <true by default, false if --in-place>
   worktree_path: <".claude/worktrees/<slug>" if enabled, else null>
   branch: <"forge/<slug>" if enabled, else null>
   base_branch: <detected default branch if enabled, else null>
   total_sections: 0      # filled in Phase 1
   sections_complete: 0
   estimated_minutes:
     planning: null       # filled at end of Phase 1
     refinement: null
     execution: null
     manual_validation: null
     total: null
   actuals:
     planning_minutes: null
     refinement_minutes: null
     execution_minutes: null
     manual_validation_minutes: null   # user-reported after running the post-run validation checklist
   phase_timings:
     planning:
       started_at: <ISO timestamp>     # set now — Phase 1 starts next
       finished_at: null
     refinement:
       started_at: null
       finished_at: null
     execution:
       started_at: null
       finished_at: null
   created_at: <ISO timestamp>
   last_updated: <ISO timestamp>
   ```

9. **Commit the skeleton.** Still inside the worktree (or at root if `--in-place`):
   ```
   git add .claude/forge-plans/<slug>/iteration-<N>.md
   git commit -m "forge: intake <slug> iter <N>"
   ```
   This plants the first commit on `forge/<slug>`. From this point, every plan edit and every code change lives on the feature branch — the base branch stays untouched until the user merges.

10. **Hand off to Phase 1.** Don't pause — Phase 1 starts immediately in the same invocation, from inside the worktree.

## Output

- A skeleton plan file at `<worktree>/.claude/forge-plans/<slug>/iteration-<N>.md` (or at the root when `--in-place`).
- A git worktree at `.claude/worktrees/<slug>/` on branch `forge/<slug>` (skipped when `--in-place`).
- Slug, iteration number, worktree path, and base branch passed forward in conversation context.

## Don't

- Don't ask the user to confirm the slug. Pick one; they can rename the folder if they hate it.
- Don't research yet. Phase 1 owns research.
- Don't estimate yet. Estimates are computed at the end of Phase 1 once sections exist.
- Don't run the worktree creation from inside another worktree — always anchor from the root repo path.
- Don't silently overwrite an existing worktree or branch for this slug. Pause and ask — that state is either a resumable prior run or something the user is deliberately holding.
