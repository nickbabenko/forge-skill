# Phase 3 — Execution

## Goal

Implement the plan one section per loop iteration. Each iteration verifies **every stated requirement** in the section (not just the Verification command) before marking the section done.

## Loop mechanics

Driven by fixed `/loop 1m`.

**Entry point:**

Execution runs inside whatever working directory the plan was created in. Under the default worktree flow, that's `.claude/worktrees/<slug>/` — which was entered at intake and has stayed active through Phase 1 and Phase 2. No new `EnterWorktree` call here; the worktree is already the current directory.

```
Skill(skill: "loop", args: "1m /forge execute-step")
```

If `worktree_enabled: false` in frontmatter (the `--in-place` intake mode), execution runs at the root on whatever branch was checked out at intake — same mechanics, just no worktree indirection.

**Subagent delegation.** Each loop iteration's parent body is narrow: spawn one or more `Agent(...)` calls (one per section in the fan-out batch, in a single message) with the (slug, iter-N, root cwd, worktree path, base branch, plan path, reference-doc pointer, per-iteration contract, mode, staging path), receive ≤2-line returns, merge staging files in section order, commit per section in section order, exit. The agent does the file reads, code edits, requirements walkthrough, and verification run; the parent does the plan-file merge and the commits (so `git log` stays in §-order). See SKILL.md → "Subagent boundary" + "Fan-out" for the full parent contract. **Everything in the per-iteration logic below describes what each agent does for its assigned §, not what the parent does.**

**Fan-out width** comes from frontmatter `fan_out.execute` (default 3). The parent computes the ready set (sections with `[ ] initial` unticked AND no unmet `Depends on:` deps) and fans out across `min(|ready set|, fan_out_width)`. Sections never run before their dependencies — the ready set check is the only sequencing primitive needed.

**Per-iteration logic** (`/forge execute-step`) — **exactly one section per iteration**:

1. **Read the plan file fresh from disk.** Not from prior conversation context.
2. Find the next section whose `[ ] initial` checkbox is unticked AND has no unmet dependencies (`Depends on: §N` where §N doesn't yet have `[x] initial`).

   If this is the **first** execution iteration (no section has `[x] initial` yet), stamp `phase_timings.execution.started_at = now` before proceeding.
3. If the section is tagged `gate: true`, exit the iteration with:
   ```
   ⏸  Section <n> "<title>" is gated.
      Review, then run `/forge continue <slug>` to resume.
      (`/clear` first if context feels heavy.)
   ```
   The loop keeps ticking but subsequent iterations read the gate and exit immediately — effectively pausing. User resumes with `/forge continue`, which edits the gate to `false` and restarts the loop.
4. **Stamp section start.** Write `started = <now>` into the section's `**Timing**.execution` row.
5. **Implement the section:**
   - Read every file in the Files list.
   - Re-read the section's `> **requirements:**` evidence blockquote from Phase 2 — this is the authoritative requirement list.
   - Make the changes.
6. **Walk the requirements checklist.** For each bullet in the `> **requirements:**` blockquote, confirm the change actually satisfies it. Not "probably satisfies" — read the edited code and trace the requirement through. If any requirement is not satisfied, do not proceed; either complete it or halt with `failure:`.
7. **Run the Verification step.** The command, URL, or assertion declared in the section.
8. **Stamp section finish.** Write `finished = <now>`, `actual_seconds = finished - started` into the same `**Timing**.execution` row. Update the `**Est vs actual**` line on the section: `exec est=<e>s · actual=<a>s · ratio=<a/e>`.
9. **Evidence blockquotes.** Append two blockquotes to the section body:
   - `> **implementation:** <outcome>` — what was changed (file:line summary), requirements walkthrough (each bullet ✓/✗ with evidence), verification output (abbreviated if long).
   - `> **timing:** started=<iso>, finished=<iso>, actual=<Ns>. Est was <Ns> → ratio <r>.` — mirrors the Timing row so the section evidence is self-contained.
10. If any requirement ✗ or verification failed:
   - Tick `[!] failed` instead of `[x] initial`.
   - Write the failure mode into a `failure:` field at the top of the section body.
   - Halt the loop. User resumes with `/forge continue` after fixing. (Timing stamps stay — a failed attempt still took time.)
11. Otherwise tick `[x] initial`.
12. Commit (source-file changes only — plan lives at root outside the worktree; see Commit hygiene):
    ```
    # cd into worktree for the commit (plan reads/writes stay at root cwd)
    cd .claude/worktrees/<slug>
    git add <each-file-from-section.Files-list>       # explicit; never `git add -A`
    git commit -m "forge: <slug> §<n> <title>"
    cd -                                                # back to root for plan work
    ```
    Commit message format is stable — downstream `git log --grep` filters depend on it. The plan file is never in `git add`: it's at root, outside the worktree's working tree, and gitignored in any case. **Under fan-out, the agent stages the source-file edits but does not run `git add` / `git commit` itself** — it lists the files-to-commit in its staging file and the parent commits in section-number order after merging the batch (so commit ordering matches plan ordering).

12.5. **Mirror sync** (gated on `plan_storage: github-issue`). From the root cwd:
   - **Drain first:** process `.forge/plans/<slug>/pending-sync.jsonl` oldest-first; stop on failure.
   - **Resync body:** `gh issue edit <issue_number> --body-file -` with the rendered plan body (section's `[x] initial` now ticked, `sections_complete` incremented).
   - **Post comment:** `gh issue comment <issue_number> --body "Execution · §<n> complete — <files>, commit <sha>."`
   - **Failure:** queue to `pending-sync.jsonl` and continue. Never halt section progress on a mirror failure.
   - **No-op** when `plan_storage: none`.

13. Update frontmatter: `sections_complete += 1`, `last_updated`.
14. **Drift check** (every 3 completed sections): compute `projected_remaining = (sum of actuals so far) × (remaining_sections / sections_complete)` and compare to `(estimated_minutes.execution − time_spent_so_far)`. If projected is >30% over estimate, append an `estimate_history` entry with `phase: execution.drift` and surface a warning in the next iteration's status print. Don't auto-pause. See `estimation.md` → "Execution drift check".
15. **Anti-batch guard:** exit the iteration regardless of whether more sections remain. The runtime fires the next iteration at the 1m tick (or ASAP if this iteration took longer than 60s). Do not implement a second section in the same iteration. External waits — a long-running build, a deploy — happen **inside** the iteration that needs them; the next section's iteration fires after the current one ends.
16. If all `initial` boxes ticked AND `refine_passes_target == 0`, write the Review section (see "Writing the Review section" below), stamp `phase_timings.execution.finished_at = now`, write `actuals.execution_minutes`, set `status: complete`, and exit.
17. If all `initial` boxes ticked AND `refine_passes_target > 0`, switch to refine-output mode (see below) and exit. The next tick picks up the polish sweep. The Review section is written at the end of refine-output, not here.

**Cadence:** fixed `/loop 1m`. Cycle time = `max(60s, work_time)`. No inter-iteration delay to tune — the runtime handles re-entry. Section size in Phase 1 still targets ≤5 min of execution work so no single iteration dominates the loop.

## Commit hygiene

**Stage only what the section changed.** Do not `git add -A` blindly — a dirty working tree (staged files from before the forge run, unrelated edits) will get bundled into the section's commit and pollute the audit trail.

Recommended pattern:
```bash
git add <files explicitly touched by this section>
git commit -m "forge: <slug> §<n> <title>"
```

If `git status` at the start of iteration shows pre-staged files that don't belong to this section, warn the user and pause — don't silently commit them. This is the failure mode where a forge commit picks up 27 unrelated files and buries the section's actual diff.

## Requirements walkthrough — why

The Verification step alone isn't enough. Example: a section with Description "remove handlePublish, keep Preview button, remove publishDraft import" and Verification "TemplatePage header shows no Publish" — the Verification passes if Publish is gone, but doesn't catch "publishDraft import still present" or "Preview button accidentally removed". The requirements walkthrough traces every Description claim to evidence in the edited code.

The `> **requirements:**` blockquote from Phase 2 is the contract. Phase 3 satisfies it item-by-item.

## Refine-output mode

A second sweep where each iteration revisits a *completed* section for polish. Applies only if `refine_passes_target > 0`.

Same subagent delegation as execute-step — the parent spawns an `Agent(...)` per loop tick; everything below is what the agent does.

Per iteration:
- Re-read the files changed by the section.
- Look for: dead code, unhandled edge cases, naming inconsistencies, missing tests (if the project has them), accessibility holes on `ui` sections.
- Apply small fixes. **Don't add scope** — anything requiring new requirements is `/forge iterate` material.
- Tick `[x] refined`. Append a `> **refined:**` evidence blockquote.
- Commit: from inside the worktree (`cd .claude/worktrees/<slug>`), `git add <section.Files-list>` then `git commit -m "forge: refine-output <slug> §<n>"`. Plan stays at root, untouched by `git add`.
- Mirror sync (if `plan_storage: github-issue`): drain `pending-sync.jsonl`, resync body (section's `[x] refined` reflected). No separate comment for refined ticks — one per-section comment per run at the `[x] initial` boundary is the budget.
- Exit. The next 1m tick fires the next refine-output iteration.

After all sections refined, write the Review section (see below), set `status: complete`.

## Writing the Review section

When the last section transitions to done (either `[x] initial` with `refine_passes_target == 0`, or `[x] refined` in refine-output mode), append a `## Review` block to the bottom of the plan file — after the last section, before EOF. Shape is defined in `plan-schema.md`. Mechanics:

1. **Estimate vs actual table.** Rows: Planning, Refinement, Execution, AI subtotal, Manual validation, Total. Pull estimates from frontmatter `estimated_minutes.*`. Pull actuals from `actuals.*_minutes`. Manual-validation actual is `—` (user fills it in later). Ratio = actual ÷ estimate, to 2 decimals.
2. **Per-section drift rows.** Iterate every section. For each, compute `ratio = execution_actual_seconds ÷ execution_estimate_seconds`. Include a row only if `ratio > 1.5` or `ratio < 0.5`. Sort desc by ratio. The **Note** column comes from the section's `> **implementation:**` blockquote — summarise in ≤12 words, do not invent (if nothing in the blockquote explains the drift, write "no explanation in evidence"). Refinement-pass drift is not included — execution is where the interesting drift lives.
3. **Changes shipped.** Run one of:
   - **Worktree mode** (`worktree_enabled: true`): `git log --stat --format='%h %s' <base_branch>..HEAD` — the full feature branch, which now includes intake, plan edits, refinement commits, and execution commits. Use the `base_branch` value from frontmatter (typically `main`). No `--grep` filter needed: everything on this branch is forge output by construction.
   - **In-place mode** (`worktree_enabled: false`): `git log --stat --format='%h %s' --grep="^forge: <slug> " <first-forge-commit>..HEAD` — keep the grep filter since the branch may have unrelated commits.

   Paste the output verbatim under the **Changes shipped** heading — do not edit or summarise. If the git log's Files set differs materially from the union of section Files fields, add a one-line note above the log: `Note: git log touched <file> which wasn't in any section's Files list.` This is how the Review earns its keep — by showing what actually shipped versus what the plan claimed.
4. **Manual validation checklist.** One unchecked box per section whose `Manual validation` field is non-`n/a`. Format: `- [ ] §<n> <title>: <manual validation text verbatim>`. Sections with `Manual validation: n/a` are skipped. The user ticks these in their own time; forge does not.

4.5. **`## Summary (as shipped)`** — append a new top-level section directly below the original `## Summary` block (NOT at the bottom of the file). Same shape as the planned Summary: 1-2 sentence opener + `**Outcome**:` line + `**Notable**:` bullets. Describes what **actually** shipped (referencing commits, actual outcomes, surprises that emerged during execution), not what was planned. The original `## Summary` is never overwritten — planned-intent and actual-outcome sit side-by-side for anyone reading the plan later. Shape:

   ```markdown
   ## Summary (as shipped)

   <1-2 sentences: what actually shipped, referencing real commit range + the forge/<slug> branch.>

   **Outcome**: <one sentence — what the reader can now do / see at the end state, referencing `#<issue_number>` when mirror on or just the commit range when off.>

   **Notable**:
   - <3-5 bullets flagging surprises that emerged during execution — drift corrections, scope trims, bonus-scope additions, verification patterns that didn't match the plan, unexpected blockers that got resolved.>
   ```

5. **PR body snippet.** Append a `### PR body snippet` subsection under `## Review` (positioned after Manual validation checklist). Fenced code block (quadruple-backtick wrapper so the inner triple-backtick markdown fence is clean) containing a copy-pasteable PR body template. Shape:

   ````markdown
   ### PR body snippet

   Copy this into your PR body:

   ```markdown
   Forge plan: #<issue_number>                    <!-- or: Forge plan: <local only — no issue mirror> -->

   Shipped:
   - §1 <title> — <files shipped>
   - §2 <title> — <files shipped>
   - …

   Manual validation pending:
   - [ ] §1 <title>: <manual validation text verbatim>
   - [ ] §2 <title>: <…>
   - …
   ```
   ````

   Opens with `Forge plan: #<issue_number>` when `plan_storage: github-issue`. Under `plan_storage: none`, opens with `Forge plan: <local only — no issue mirror>` — the section-completion + validation list still has value as paste material. The snippet is **local-only** — never mirrored to the issue (redundant with issue body).

No commit (plan is gitignored under the new layout — removed from earlier iteration, plan edits persist via disk write only).

### Final mirror sync

After writing the Review (but before exit banner), run one last sync when `plan_storage: github-issue`:

1. **Drain** `.forge/plans/<slug>/pending-sync.jsonl` oldest-first.
2. **Resync body** — now reflects the full Review including Manual validation checklist + PR body snippet. (The snippet itself IS mirrored as part of the body, yes — but a separate "copy-paste template" block in the issue body is harmless redundancy. The "local-only" rule above refers to not writing a separate comment for the snippet.)

   Correction: the PR snippet is part of the local plan body but is **not** mirrored to the issue body — its purpose is `gh pr create --body` copy-paste and the issue body already provides the shared artefact. When rendering the issue body for this final sync, strip the `### PR body snippet` subsection.

3. **Post the final comment:** `Run complete — <N>/<total> sections · <Xm> actual vs <Ym> estimate.`
4. **Failure:** queue + log, continue to exit banner. The run is successful locally even if the mirror's final sync fails.

No-op entirely when `plan_storage: none`.

## Exit

After writing the Review, print the exit banner. The worktree itself is **not** removed — the user needs it to merge, rebase, or discard at their own pace. The skill surfaces the commands but does not execute them.

**Worktree mode** (the default):
```
✓ Forge complete: <slug> iteration <N>
  <sections_complete> sections shipped in ~<actual>min (estimate was <est>min) — <ratio>x.
  Review written to <worktree_path>/.forge/plans/<slug>/iteration-<N>.md → ## Review
  Your turn: ~<mv>min of manual validation, <n> checklist items.

  Branch: forge/<slug>   Base: <base_branch>   Worktree: <worktree_path>
  To merge:    git -C <root> merge forge/<slug>              # from the root repo
  To discard:  git -C <root> worktree remove <worktree_path> && git -C <root> branch -D forge/<slug>

  When done, fill `actuals.manual_validation_minutes` in frontmatter (inside the worktree).
  To iterate: /clear && /forge iterate <slug> "<feedback>"     # re-enters this worktree on forge/<slug>
```

**In-place mode** (`worktree_enabled: false`):
```
✓ Forge complete: <slug> iteration <N>
  <sections_complete> sections shipped in ~<actual>min (estimate was <est>min) — <ratio>x.
  Review written to .forge/plans/<slug>/iteration-<N>.md → ## Review
  Your turn: ~<mv>min of manual validation, <n> checklist items.

  When done, fill `actuals.manual_validation_minutes` in frontmatter.
  To iterate: /clear && /forge iterate <slug> "<feedback>"
```

**Don't auto-merge.** Merging is a user decision — they may want to review diffs, rebase, or hold the branch until manual validation is done. The skill just surfaces the commands.

**Don't auto-remove the worktree.** A user who wants to iterate will want it still there; a user who wants to merge may want to inspect it first. Removal is their call.

## Mid-flight plan edits

The execution loop reads the plan file **fresh from disk at the start of every iteration**. That means: if the user pauses the loop (`/forge pause`), edits the plan file directly, and resumes (`/forge continue`), the next iteration picks up the edits — no restart, no cache invalidation, nothing special.

The user does this when feedback arrives mid-run. Two patterns they might use, both of which the execution loop handles without code changes:

| Pattern | What the user does | What the loop does next iteration |
| --- | --- | --- |
| Add requirements to an un-done section | Edit Requirements/Files/Verification on a section whose `[ ] initial` is still unticked | Picks up the section normally; walks the new Requirements list; verifies against the updated Verification |
| Add a new section | Insert a new section block with `[ ] initial` unticked, fill in the schema fields | Finds it during the "next un-done section" scan (respecting dependencies) and executes it |
| Redo a completed section (preferred) | Add a new section after the original that re-does the work with updated Requirements | Executes the new section; original section's history stays intact |
| Redo a completed section (alternative) | Revert the prior change manually, then flip `[x] initial` back to `[ ]` on that section | Re-executes the section with its current Requirements. The manual revert is required — the loop does not undo prior changes |

**What the loop should NOT do:** detect mid-flight plan edits and automatically re-run things. The plan is authoritative; ticks reflect history. If the user wants a completed section re-executed they flip the tick themselves (option 2 above). Silent re-runs would produce a confusing audit trail.

See SKILL.md → "In-flight feedback (pause + edit)" for the full user-facing flow.

## Don't

- **Don't batch sections** — one section per loop. Batching produces ticked boxes without applied work.
- **Don't skip the requirements walkthrough.** "Verification passed" is not sufficient — every Description claim must be traced.
- **Don't skip the evidence blockquote.** An `[x] initial` without `> **implementation:**` is a lie.
- **Don't stage unrelated files** — `git add <specific files>`, not `-A` on a dirty tree. If a dirty tree is found, pause and warn.
- **Don't skip the verification step.** If the section has none, that's a Phase 1/2 bug — pause and ask.
- **Don't add scope.** Anything not in the section's requirements is `/forge iterate` material.
- **Don't `git push`** automatically. Commits are local; the user pushes when they're satisfied.
