# Phase 4 — Iteration

## Goal

After a plan reaches `status: complete`, capture follow-up feedback as a new iteration scoped to the delta — without redoing all the upfront research.

## Trigger

```
/forge iterate "<feedback>"
```

The feedback is treated like a mini-brief, but with the prior iteration's research available as context.

## Precondition — MUST enforce

**Before any other step**, read the latest iteration's frontmatter and confirm `status: complete`. If not, **refuse** with this exact format:

```
✗ Cannot iterate — iteration-<N> status is <current-status>, not complete.

  Progress: <sections_complete>/<total_sections> sections done.
  Current phase: <derived from status — refining / executing / awaiting_review / paused / failed>.

  In-flight feedback? Use the pause + edit flow instead:
    1. /forge pause   — halts the active loop
    2. Edit .forge/plans/<slug>/iteration-<N>.md directly
       - Add requirements to un-done sections
       - Add new sections for redo work
       - Flip a completed section's [x] initial to [ ] if you want it re-run (you'll need to manually revert the prior change first)
    3. /forge continue <slug> — resumes the loop; fresh reads pick up your edits

  Want iterate anyway? Finish or explicitly fail-out the current iteration first:
    - /forge continue <slug>   (if paused or executable)
    - Complete remaining sections, or mark them [!] failed with a failure: note
```

**No exceptions.** This check is a hard gate because a half-run iteration has live evidence blockquotes, ticked boxes, and a branch in flight; spawning iteration-N+1 on top of that creates ambiguous history that the Review section cannot reconstruct honestly. If the user genuinely wants to abandon iteration-N mid-flight, they need to do so explicitly (by editing status to `failed` or completing the remaining work) — not by silent overwrite.

## Steps (only run if precondition passes)

1. Find the most recent `iteration-<N>.md` for the active plan. Search order:
   - Every worktree: `.claude/worktrees/*/.forge/plans/<slug>/iteration-*.md`.
   - Root (for `--in-place` plans): `.forge/plans/<slug>/iteration-*.md`.

   If multiple plans exist, ask the user which slug.

2. **Re-enter the worktree** (skipped if the prior iteration was `--in-place`). Read `worktree_enabled`, `worktree_path`, and `branch` from the prior iteration's frontmatter.
   - If the worktree directory still exists: `cd <worktree_path>`. Every subsequent step in this iteration runs inside it, on the existing `forge/<slug>` branch (which continues to accumulate commits across iterations).
   - If the worktree was removed but the branch still exists: recreate with `git worktree add <worktree_path> forge/<slug>` from the root.
   - If both the worktree and the branch are gone (post-merge cleanup): treat this as a new plan. Re-cut from `base_branch` — run the Phase 0 worktree-creation step with a fresh branch (`forge/<slug>-iter<N+1>` if `forge/<slug>` collides), copy forward the prior iteration's `# Research notes`, and continue.
3. Create `iteration-<N+1>.md` at root `.forge/plans/<slug>/` directory (plans live at root, not inside worktrees — same as intake.md). Copy the prior file's `# Research notes` section forward (it's still useful).
4. Frontmatter for the new iteration — carry forward worktree + mirror fields from iteration N:
   ```yaml
   iteration: <N+1>
   status: planning
   parent_iteration: <N>
   brief: |
     <feedback verbatim>
   worktree_enabled: <same as parent>
   worktree_path: <same as parent, or refreshed if recreated>
   branch: <same as parent, or refreshed if recreated>
   base_branch: <same as parent>
   # Mirror fields carry forward verbatim — iter N+1 posts on the same issue
   plan_storage: <same as parent>
   issue_number: <same as parent>
   issue_url: <same as parent>
   area_labels: <same as parent — may be refined during iter N+1's Phase 1>
   mirror_sync_state:
     last_body_sync_at: null         # reset — first sync of iter N+1 will populate
     last_comment_sync_at: null
     pending_sync_count: 0
   overlap_report: null               # reset — iter N+1's Phase 1 recomputes
   ```
5. **No skeleton commit** — plan file at root is gitignored under the new layout (same as Phase 0 intake).

5.5. **Post "Iteration N+1 starting" comment** (gated on `plan_storage: github-issue` AND `issue_number` carried forward non-null):
   ```
   gh issue comment <issue_number> --body "Iteration <N+1> starting — feedback: <brief verbatim, truncated to ~500 chars>"
   ```
   First body sync of iter N+1 happens at end of its Phase 1 (per planning.md step 6.75-6.8's normal flow — which, on an existing issue, does a body resync + posts the "Phase 1 complete — awaiting review" comment with the iter N+1 plan state; the HTML state comment's `iteration=` field updates to N+1). No-op when `plan_storage: none`.
6. Run a **scoped** Phase 1: only research files mentioned in or implied by the feedback. Don't re-explore the whole codebase. Reuse the prior `# Research notes` and append delta findings.
7. Decompose the feedback into sections, same rules as Phase 1.
8. Pause for review (same gate as Phase 1).
9. On `/forge continue`, run Phases 2 + 3 normally.

## When to start a new plan instead

If the feedback substantially changes the goal (not just polish or a fix), prefer `/forge "<new brief>"` with a new slug. Heuristic: if the new sections wouldn't share files with the prior iteration, it's a new plan.

## Don't

- Don't modify completed sections of prior iterations. Iteration N+1 may *replace* code from iteration N, but the iteration-N file is immutable history.
- Don't skip the review gate, even if the feedback is small. The gate is what keeps scope honest.
