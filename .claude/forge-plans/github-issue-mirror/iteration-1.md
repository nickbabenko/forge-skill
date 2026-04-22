---
slug: github-issue-mirror
brief: |
  Add optional GitHub issue mirroring for plan files, gated by
  .claude/forge.json. When plan_storage: github-issue, forge writes
  the plan locally (gitignored if commit_plan_file: false) and mirrors
  state to a GitHub issue — body overwritten on each sync as current
  state, comments appended at pass boundaries as history. Issues carry
  a base 'forge' label plus area:* labels picked from an allowlist in
  config, inferred from the Files list. Before awaiting_review, forge
  queries open forge-labeled issues and reports overlap — file-level
  (strong, conflict) and area-level (weak, adjacency) — for the user
  to triage at the review gate. Fallback to git-only on gh failure,
  with pending writes queued to .claude/forge-plans/<slug>/pending-sync.jsonl.
  When opening a PR, inject 'Forge plan: #<issue>' into the body.
iteration: 1
status: planning
complexity: high
signals: [backend]
refine_passes_target: 1
worktree_enabled: true
worktree_path: .claude/worktrees/github-issue-mirror
branch: forge/github-issue-mirror
base_branch: main
total_sections: 0
sections_complete: 0
estimated_minutes:
  planning: null
  refinement: null
  execution: null
  manual_validation: null
  total: null
actuals:
  planning_minutes: null
  refinement_minutes: null
  execution_minutes: null
  manual_validation_minutes: null
phase_timings:
  planning:
    started_at: 2026-04-22T07:51:04Z
    finished_at: null
  refinement:
    started_at: null
    finished_at: null
  execution:
    started_at: null
    finished_at: null
created_at: 2026-04-22T07:51:04Z
last_updated: 2026-04-22T07:51:04Z
---
