# Phase 1 — Planning

## Goal

Produce a researched, sectioned plan that's ready to execute. Each section must be sized so a single `/loop` iteration can complete it (≤5 min wall clock).

## Where this runs

Phase 1 runs inside the worktree Phase 0 created (`.claude/worktrees/<slug>/`, on branch `forge/<slug>` cut from `base_branch`). All reads (codebase exploration), writes (plan body), and commits happen in that worktree. The base branch is not touched. Under `--in-place`, this step runs at the root on the current branch instead.

## Steps

1. **Spawn Explore agents in parallel.** Number of agents = `min(3, distinct_signals)`:
   - 1 signal → 1 agent.
   - 2 signals → 2 agents (one per signal area).
   - 3+ signals → 3 agents (group related signals into one agent if needed).

   Each agent gets:
   - The brief verbatim.
   - The signal it owns (e.g. "focus on UI"; "focus on backend/schema").
   - Instruction: identify existing patterns to reuse, files to touch, gotchas. Report file paths with line numbers.

2. **Synthesise findings into the plan body.** Append to the plan file (after frontmatter):

   ```markdown
   # <Title derived from brief>

   ## Context
   <2–4 sentences: why this change, what problem it solves, what success looks like.>

   ## Research notes
   - <Key finding from agent 1, with file:line refs.>
   - <Key finding from agent 2.>
   - <Existing utilities/patterns to reuse.>
   - <Gotchas / things to avoid.>

   ## Sections
   <Sections go here, see below.>
   ```

3. **Decompose into sections.** Each section is a unit of work that:
   - Touches a small, named set of files.
   - Has a single observable outcome.
   - Can plausibly finish in ≤5 minutes of execution work.
   - **Has a concrete Verification step**, picked by walking the ranked ladder in `references/verification-modes.md`: shell → file assertion → unit test → http/curl → integration test → browser (MCP) → simulator (MCP) → e2e → manual. Pick the first rung that actually covers the section's outcome; don't skip upward for aesthetics. If the section falls out the bottom without matching a Must-be-manual case, it's underscoped — split or reshape.
   - **Has a Requirements bullet list** — concrete claims the execution loop will walk through item by item.
   - **Has a Manual validation step** — one line describing what the user (not the AI) must click/see/hit after the section ships to trust it. If the section's Verification is already `manual` (rung 9), the Manual validation field must match the Verification's 5-field contract (*what / where / pass / est / why*) from `verification-modes.md`. Otherwise a one-liner suffices (e.g. "open /tabs, confirm 5 icons visible, tap each"). Use `n/a` only when the section is pure internal refactor with type-check-only meaningful confirmation. This field feeds the post-run validation checklist and the `manual_validation` estimate — see `estimation.md`.

   At the end of this step, ensure `phase_timings.planning.started_at` is already set (Phase 0 stamped it at intake). Planning phase actual minutes are measured from that stamp to the finish-stamp in step 7.

   If a section feels >5 min, split it. Common split patterns:
   - Schema change → migration → consumers.
   - New component → wire it in → style it.
   - Add API → add types → wire UI.

4. **Tag each section.** Tags drive downstream routing:
   - `ui` — triggers mandatory `/critique` during refinement (see `critique.md`).
   - `backend`, `infra`, `refactor`, `bugfix` — informational, used in calibration.
   - `gate: true` — forces a user pause before this section's execution.

5. **Section format:** see `plan-schema.md`. Every section must include Files, Description, **Requirements**, Verification, **Manual validation**, Tags, Review passes checklist, Implementation checklist, and an empty **Timing** block (loops populate it). A section missing Requirements or Manual validation is a Phase 1 bug — Phase 2 will halt on it.

5.5. **Generate the `## Summary` block.** Write a `## Summary` section at the top of the plan body (positioned after the title, before `## Context`). Per `plan-schema.md` → "The Summary block", the block has three sub-elements:

   - **Opening paragraph** (1-2 sentences) — what's shipping, what the user gets.
   - **`**Outcome**:`** line — one sentence describing the end state a reader should expect.
   - **`**Notable**:`** list — 3-5 bullets flagging surprising decisions, scope carve-outs, tradeoffs, or risks that matter before a reader dives into Sections.

   Purpose is reader onboarding — a teammate opening the plan cold should grasp the shipping outcome in 30 seconds. Generate the Summary *after* section decomposition (steps 3-5) so the Outcome can reference real sections; generate it *before* self-check (step 6) so the self-check validates its presence. The Summary is refreshed during refinement's fact-check + requirements passes (virtual "section 0" sweeps — see `refinement.md`) and gets a `## Summary (as shipped)` counterpart appended at Phase 3 Review (see `execution.md`).

6. **Self-check before handoff.** Before setting `status: awaiting_review`, scan every section **and the Summary block** and confirm:
   - `## Summary` block present with 1-2 sentence opener + `**Outcome**:` line + 3-5 `**Notable**:` bullets (plan-schema.md § The Summary block).
   - Files list is non-empty (or explicitly tagged "verification only" for audit-style sections).
   - Description is present and non-narrative (imperative, concrete).
   - Requirements has ≥1 bullet.
   - Verification names a rung from `verification-modes.md` and is runnable as-written (shell command, file assertion, test path, curl, MCP action, or — if rung 9 — carries all 5 manual-contract fields).
   - Manual validation is present (or explicitly `n/a` with a justification); if Verification is rung 9, Manual validation must mirror the 5-field contract.
   - Timing block is present and empty (all `null`) — loops fill it.
   - Dependencies resolve (every §N reference points at a real preceding section).

   If any section or the Summary fails the self-check, fix it before handoff. This is the Phase 1.5 guard.

6.5. **Derive area labels.** Skip if `.forge/config.json` absent or `plan_storage: none`. Otherwise walk every Files path across every section, apply `issue.area_inference` globs from the config (with first-top-level-dir fallback when the glob map is empty), then filter through `issue.labels.areas` allowlist. Unknown areas dropped silently with a log line. Write the resulting set to `area_labels` in frontmatter. See `references/issue-mirror.md` → "Area label derivation" for the full spec.

6.75. **Create the GitHub issue** (gated on `plan_storage: github-issue`). From the root cwd, run:
   ```
   gh issue create \
     --title "forge: <slug> iter <N>" \
     --body "<rendered body per issue-mirror.md § Body layout>" \
     --label forge \
     --label "area:<area1>" --label "area:<area2>" \
     [--assignee "@me"]   # only if issue.assign_author true
   ```
   Capture the issue number and URL from gh's stdout. Write to frontmatter: `issue_number: <N>`, `issue_url: <URL>`, `mirror_sync_state.last_body_sync_at: <now>`. On gh failure, queue a `create_issue` entry to `.forge/plans/<slug>/pending-sync.jsonl` and fall through — log `[forge] Issue creation failed; falling back to plan_storage: none for this run. See pending-sync.jsonl.` and skip steps 6.8 + 6.9.

6.8. **First body sync + first comment** (gated on `issue_number` being set by 6.75). Post the initial comment on the new issue:
   ```
   gh issue comment <issue_number> --body "Phase 1 complete — awaiting review. Plan: .forge/plans/<slug>/iteration-<N>.md (root, local-only)."
   ```
   Update `mirror_sync_state.last_comment_sync_at` to now. Body was already synced during issue creation (6.75's `--body` argument); no separate body-edit call needed at this step. If the comment post fails, queue to pending-sync.jsonl and continue — don't halt.

6.9. **Cross-plan discovery** (gated on `plan_storage: github-issue`). Run the discovery algorithm per `references/cross-plan-discovery.md`:
   ```
   gh issue list --label forge --state open --json number,title,body,labels,assignees,author --limit 100
   ```
   For each candidate issue, parse its state comment + Files list + area labels, compute file-overlap (minus `ignore_overlap_paths`) and area-overlap, classify as Conflict / Adjacent / Ignore.

   Write the rendered report as a `## Overlap report` section in the plan body (positioned after `## Sections` — the Review section, if any, comes later). Set the `overlap_report` frontmatter summary: `"clean"` | `"<N> conflicts, <M> adjacencies"` | `"<N> conflicts"` | `"<M> adjacencies"`.

   Post the same report as a **second comment** on the new forge issue (the first was the "awaiting review" comment from step 6.8). Subscribers of other forge issues get the notification. Use the retry queue on failure.

   On gh failure (query or comment post): stub the body report with `Overlap check unavailable: <error>. Proceed at your own risk — manually check with \`gh issue list --label forge --state open\`.` and set `overlap_report: null`. Don't block — the awaiting_review gate must still surface.

   No-op when `plan_storage: none` — skip the whole step, no `## Overlap report` body section added.

7. **Compute time estimate** (see `estimation.md`). Write to frontmatter:
   ```yaml
   estimated_minutes:
     planning: <actual minutes spent in this phase, measured from phase_timings.planning>
     refinement: <calculated>
     execution: <calculated>
     manual_validation: <sum of per-section manual-validation seconds ÷ 60>
     total: <planning + refinement + execution + manual_validation>
   total_sections: <count>
   ```
   Set `phase_timings.planning.finished_at` to now.

8. **Set status + pause.** Update frontmatter:
   ```yaml
   status: awaiting_review
   ```
   No plan file commit — `.forge/` is always-gitignored; plan state is local scratch (GitHub issue mirror handles the shareable artefact when enabled).

   Print to user:
   ```
   ✓ Plan ready: .forge/plans/<slug>/iteration-<N>.md
     Branch: forge/<slug>   Base: <base_branch>   Worktree: .claude/worktrees/<slug>/
     <total_sections> sections
     Mirror: <issue_url>   (only when plan_storage: github-issue)
     AI work: ~<ai_subtotal>min (planning <p> · refinement <r> · execution <e>)
     + your validation: ~<mv>min (opening the app, clicking through sections)
     = ~<total>min all-in

   Review the plan, then to continue:
     /clear                          # frees ~30k tokens of planning research
     /forge continue <slug>          # picks the plan up from disk
   ```
   The slug is baked into the command so the user can `/clear` between phases without losing track of which plan to resume.
   Under `--in-place`, drop the Branch/Base/Worktree line. Under `plan_storage: none`, drop the Mirror line.
   The two-line AI/validation split is deliberate: the AI number is what forge spends; the validation number is what **you** spend. A 13h plan is often "3h AI + 10h validation" in disguise, or the inverse — the split exposes which half is the problem.

9. **Stop.** Don't auto-continue. The user gate is mandatory.

## Don't

- Don't do any implementation in Phase 1 — only the plan file is touched.
- Don't make sections larger than 5 min — split aggressively.
- Don't skip the Verification field. A section without verification can't be marked done in Phase 3.
- **Don't skip the Requirements field.** Phase 2's requirements pass will halt on sections without it.
- Don't write narrative prose for sections — they're checklists, not docs.
- Don't hand off to Phase 2 without running the self-check in step 6. Let Phase 2 find drift during fact-check; let Phase 1 catch missing fields here.
