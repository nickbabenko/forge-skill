# Phase 2 — Refinement

## Goal

Sharpen the plan across **seven mandatory passes** before any code is written. Each pass applies a different lens and leaves a visible evidence blockquote on every section. Ticking a checkbox without a corresponding blockquote is a contract violation and the iteration is rejected.

## Where this runs

Refinement runs inside the worktree created at intake (`.claude/worktrees/<slug>/`, on branch `forge/<slug>`). Plan-file edits and pass commits land on that branch. Under `--in-place`, refinement runs at the root on the intake-time branch instead.

Passes come in two shapes:
- **Whole-plan passes** (organise, prioritise, re-organise, re-prioritise) — the judgement is holistic (you can't reorder §3 without seeing §1–§12), so one iteration scans the whole plan and ticks every section's box together. Per-section evidence blockquotes still required; they just get written in a single iteration.
- **Per-section passes** (fact-check, requirements, critique) — the judgement is local (reading a section's files, enumerating its requirements, critiquing its UX), so one iteration handles one (section, pass) pair.

The distinction exists because per-section iteration on a global decision is wasteful (12 iterations to do one 2-minute ordering call). It's **not** a general permission to batch — see "Batching rules" below.

## The seven passes (all mandatory)

Passes run in this order. Each must finish across every section before the next pass starts. There is **no `review_passes_target` knob** — skipping passes is the failure mode the skill was rewritten to prevent.

1. **organise** _(whole-plan)_ — re-order sections so dependencies come first; group related sections; merge duplicates; split anything still too big (>5 min exec). Evidence must name any reorders/merges/splits applied, or explicitly state "no changes — ordering already sound, confirmed sections A→B→C flow".
2. **prioritise** _(whole-plan)_ — confirm each section is necessary. Mark low-value sections with `optional: true`. Evidence must cite the gap/requirement each section maps to (or flag it as optional with reasoning).
3. **fact-check** _(per-section)_ — **re-read every named file in the section's Files field and verify every claim against the current code.** Not a desk-check. This is the pass that catches stale line numbers, renamed symbols, deleted files, and research drift. See "Fact-check contract" below.
4. **requirements** _(per-section)_ — enumerate the section's stated requirements (from Description + Verification + any embedded claims), confirm each is testable/checkable, confirm the Files list covers everything the Description claims to change, confirm the Verification command is runnable as-written. Tightens the spec the execution loop will follow.
5. **critique** _(per-section, `ui` only)_ — invoke `/critique` on every `ui`-tagged section (see `critique.md`). Not gated by complexity.
6. **re-organise** _(whole-plan)_ — re-run organise given what fact-check/requirements/critique changed. Fact-check may have shrunk/grown Files lists (so exec estimates shifted), requirements may have split a section (so ordering broke), critique may have flagged a missing error-state section. Evidence must cite what changed since the first organise pass, or explicitly state "no post-review changes — ordering still valid".
7. **re-prioritise** _(whole-plan)_ — same reasoning for `optional` flags. Evidence must reference what fact-check/requirements/critique taught us about value/risk, or explicitly confirm no change. If a section was added during critique (e.g. new error-state work), its initial priority is set here, not inferred from pass 2.

Passes 6–7 exist because the earlier passes change the plan — late discoveries that warrant reorganisation should land in the plan before execution starts, not as a `/forge iterate` after the fact. The cost is ~5 minutes for a 12-section plan; the value is that execution enters with an ordering and priority that reflect every late-discovered truth.

## Batching rules

Batching is **banned** for per-section passes. An iteration that ticks multiple `[x] fact-check`, `[x] requirements`, or `[x] critique` boxes is a contract violation — those passes need undistracted attention per section and per-section evidence that was actually generated for that section.

Batching is **mandatory** for whole-plan passes. An organise/prioritise iteration that ticks only one section's box and schedules another for the rest is the old failure mode (18 min of gaps for a 2 min decision). Tick every section's box in the iteration where you made the global call — each with its own evidence blockquote referencing the global decision.

Chunking: if a plan has **>15 sections**, whole-plan passes chunk into groups of ≤10. Each iteration handles one chunk end-to-end; the next chunk fires at the next 1m tick. 15 is the threshold because holding more than that in working context starts to blur ordering decisions — the chunk size of 10 gives overlap-free groups.

## Fact-check contract

Fact-check is the pass most often skipped and most valuable. It has a concrete contract. For each section the loop iteration must:

1. For every file in the Files list: confirm it exists. If a new-file entry, mark `[new]` in evidence.
2. For every line-number reference in the section Description OR in the plan's Research notes that pertains to this section: read the file **using `Read` with `offset` + `limit`** to fetch ±10 lines around the cited range, not the whole file. A 1500-line file × 12 sections × full reads is ~180k tokens per fact-check pass per file; targeted reads of 30 lines each are ~3k tokens — ~50× cheaper. Confirm the cited content still matches.
3. For every named function, hook, constant, or type referenced: grep for it (cheap), then `Read` with `offset`/`limit` only the matched line range to confirm signature/shape.
4. For any deletion/rename noted in research: confirm still accurate (e.g. `useDraftSave.ts` noted as deleted — confirm it's still absent, not re-added). Existence checks don't need a full read — `ls` or grep is enough.
5. Any drift found → **update the plan inline** (fix line numbers, rename symbols) AND note the fix in evidence.

An iteration that only re-reads the plan file (not the named source files) is not a fact-check. The skill must read the named source files on every fact-check iteration, even if it just read them in a prior iteration — the plan file is authoritative for what to check, source files for what reality is.

### Summary block sweep (virtual section 0)

After all `[ ] fact-check` boxes have ticked across sections 1..N, the fact-check pass runs **one additional sweep** over the `## Summary` block at the top of the plan (added by iter 1 §16):

- Re-read the Opening paragraph, `**Outcome**:` line, and `**Notable**:` bullets.
- Confirm each claim still matches the current state of the plan (sections may have split/merged, estimates may have shifted, Notable items may have been resolved or new ones surfaced).
- If drift found, **update the Summary block inline** AND append a `> **summary-refresh:** <what changed>` blockquote directly below the Summary block.
- If no drift: no blockquote needed, but the sweep itself must happen (the read-and-confirm step is the work).

This is a sweep, not a per-section tick — there's no `[ ] fact-check` checkbox on the Summary. The sweep is part of the fact-check pass's completion criterion: fact-check isn't done until every section **plus** the Summary has been checked.

Same sweep happens at the end of the **requirements** pass, with a `> **requirements-refresh:**` blockquote on drift. The check is: do the Summary's `**Notable**:` bullets still enumerate the actually-notable decisions given what requirements-pass uncovered?

Organise, prioritise, critique, re-organise, re-prioritise **do not sweep the Summary** — those passes operate on section ordering/priority/UX, not on prose claims, so they have no relevant update to make.

## Requirements contract

Requirements pass catches "Description promises X but Files list doesn't include the file X lives in" — the failure mode where execution starts and discovers the plan is underscoped.

For each section:

1. Enumerate every concrete requirement in the Description as a bullet list in the evidence blockquote (e.g. "remove handlePublish", "add View-in-draft link", "keep Preview button", "drop publishDraft import").
2. For each requirement, confirm the Files list includes every file that requirement touches. Add any missing file to Files.
3. Confirm the Verification step exercises every requirement (or enumerate additional verification checks as sub-bullets).
4. **Validate the Verification rung** against `references/verification-modes.md`:
   - If rung is **shell / file / http**: confirm the command parses and the paths/flags exist. If a command path is wrong, fix inline.
   - If rung is **unit / integration / e2e**: run the named test *once* against current main and confirm it passes and isn't flaky. If it fails or the test doesn't exist, halt — Phase 1 must pick a different rung.
   - If rung is **browser / simulator**: confirm the required MCP is available in this environment. If it's not, halt — the plan either waits for the MCP or demotes specific sections to manual with `Why: infrastructure gap`.
   - If rung is **manual**: confirm all 5 summary fields (*what / where / pass / est / why*) are present. Missing a field → halt. The "why" must cite a Must-be-manual case (1–6) or a specific infrastructure gap.
   Any halt here blocks refinement; resume with `/forge continue` after fixing.
5. If the section depends on another (§N), confirm the dependency is declared in `Depends on` and the ordering is correct.

Output of this pass is a tightened spec: every requirement is traceable to (files touched) + (verification check with a valid rung).

## Loop mechanics

Refinement runs **three separate /loop invocations** in sequence, each in fixed 1-minute interval mode. The split matches pass shape — whole-plan passes don't need per-section iteration, so they get their own loops that typically fire once and exit.

**Entry sequence** (invoked by `/forge continue` after the Phase 1 review gate):

```
# 1. Pre-review whole-plan passes (organise + prioritise)
Skill(skill: "loop", args: "1m /forge whole-plan-pre")

# 2. Per-section passes (fact-check + requirements + critique)
Skill(skill: "loop", args: "1m /forge refine-step")

# 3. Post-review whole-plan passes (re-organise + re-prioritise)
Skill(skill: "loop", args: "1m /forge whole-plan-post")
```

Each `Skill(loop, …)` call runs until the command stops finding work. In fixed-interval mode that means: the first iteration does the work, subsequent iterations read the plan, see nothing to do, and exit — after a handful of no-op ticks the loop driver stops. Then the next `Skill(loop, …)` call begins.

**Subagent delegation.** Each loop iteration's parent body is narrow: spawn an `Agent(...)` with the (slug, iter-N, root cwd, plan path, reference-doc pointer, per-iteration contract), receive a ≤2-line return, exit. The agent does the actual reading, plan edits, and frontmatter updates. See SKILL.md → "Subagent boundary" for the prompt template and return contract. **Everything in the per-iteration logic below describes what the agent does, not what the parent does** — the parent's only job is to invoke the agent and relay its return.

For plans ≤15 sections, `whole-plan-pre` and `whole-plan-post` each do all their work in a **single iteration** (both passes across all sections combined). For plans >15 sections, each chunks by ≤10 sections per iteration — an iteration still does both passes together, just for one chunk at a time.

### `/forge whole-plan-pre` iteration logic

This command runs **organise and prioritise together in one iteration** (for plans ≤15 sections; chunked into ≤10-section batches for larger plans). Each iteration does both passes for its scope before exiting.

1. **Read the plan file fresh from disk.**
2. Stamp `phase_timings.refinement.started_at = now` if not already set.
3. **Scan for work.** If every section has both `[x] organise` AND `[x] prioritise` ticked → no work; exit (the loop will stop after a few no-op ticks).
4. **Pick scope.** If `total_sections ≤ 15`, scope = every section missing either box. If `> 15`, scope = next ≤10 unticked-for-organise sections in order (prioritise ticks follow the same scope).
5. **Stamp iteration start time** `T_start`.
6. **Run organise on the scope.** Read heading/Description/Requirements/Tags/Depends-on for every in-scope section. Apply reorders/groupings/splits/merges. Edit the plan file directly.
7. **Run prioritise on the scope.** Confirm each in-scope section's necessity; mark `optional: true` where low-value. Cite each section's anchoring gap/requirement.
8. **Stamp iteration finish time** `T_end`. Per-section per-pass `actual_seconds = (T_end − T_start) / (scope_size × 2)`, rounded.
9. **Per-section write-up** for every in-scope section, for *both* passes:
   - Write `started = T_start`, `finished = T_end`, `actual_seconds = <share>` into `**Timing**.refinement.organise` **and** `**Timing**.refinement.prioritise`.
   - Append **two** evidence blockquotes per section:
     ```markdown
     > **organise:** <decision for this section>. <Details.>
     > **prioritise:** <decision for this section>. <Details.>
     ```
     Each must cite a concrete decision for *this* section — "moved to §2, was §4, groups with nav chrome" or "flagged optional — duplicates §7's verification". Global "no changes" only if every section's blockquote says so, each naming what was checked.
   - Tick `[x] organise` and `[x] prioritise` on this section.
10. **No commit.** Under the new root-plan layout (post iter 1 §3 landing), the plan file lives at root in `.forge/plans/<slug>/iteration-<N>.md` which is gitignored. There's nothing to commit on the feature branch — the plan write from the iteration's in-memory edits is already persisted to disk.

11. **Mirror sync** (gated on `plan_storage: github-issue`): at the pass boundary (when this chunk completes and it's the **last** chunk — i.e. every `[x] organise` / `[x] prioritise` is now ticked), drain `pending-sync.jsonl` oldest-first, then: resync the issue body (rendered from the now-updated plan) and post a comment:
   ```
   Refinement · organise + prioritise complete — <N> sections, estimate <delta-if-any>.
   ```
   On any gh failure, queue to `pending-sync.jsonl` and continue. For not-last chunks (e.g. §1-§10 of a 17-section plan while §11-§17 still pending), skip the comment; still drain the queue. No-op when `plan_storage: none`. See `references/issue-mirror.md` → Sync cadence.

12. **Exit.** The next 1m tick of this loop fires a fresh iteration; if all boxes are now ticked it'll exit immediately (no-op). After enough no-ops the loop driver stops, and the outer skill moves on to `Skill(loop, "1m /forge refine-step")`.

### `/forge whole-plan-post` iteration logic

Identical to `whole-plan-pre`, except for three things:

- Scans for unticked `[ ] re-organise` / `[ ] re-prioritise` instead of organise/prioritise.
- When reading sections, **also reads the existing evidence blockquotes from fact-check, requirements, and critique** — those are the motivating deltas for the re-pass. Evidence blockquotes reference what changed since the original organise/prioritise: "no post-review changes — re-checked deps, still §1→§3→§5 order" or "moved §9 later — critique flagged its empty-state gap in §6 is upstream now".
- Same "no commit" (plan is gitignored) — the only side-effect on the feature branch is from the mirror sync hook below.

**Mirror sync** (gated on `plan_storage: github-issue`): at the pass boundary (last chunk complete, every `[x] re-organise` / `[x] re-prioritise` ticked), drain `pending-sync.jsonl`, then resync body + post:
```
Refinement · re-organise + re-prioritise complete — <no-change | changes-list>.
```
Failure → queue + continue.

### `/forge refine-step` iteration logic

Handles **per-section passes only**: fact-check, requirements, and critique (for `ui` sections). Per-pass `fan_out_width` from frontmatter `fan_out:` map (defaults: fact-check=6, requirements=4, critique=3) determines how many sections one iteration covers. Under sequential (`fan_out_width: 1`), one (section, pass) pair per iteration; under fan-out, one batch of up to `fan_out_width` sections per iteration, each in its own subagent. See SKILL.md → "Fan-out" for the parent's batching, merge, and dependency-handling logic. Everything below is what each agent does for its assigned §.

#### Step 1 — read and detect current pass

1. **Read the plan file fresh from disk.**
2. Stamp `phase_timings.refinement.started_at = now` if not already set (shouldn't happen — whole-plan-pre runs first — but defensive).
3. Compute current pass by scanning checkboxes in strict order:
   - If any section has `[ ] fact-check` unticked → `fact-check`.
   - Else if any section has `[ ] requirements` unticked → `requirements`.
   - Else if any `ui`-tagged section has `[ ] critique` unticked → `critique`.
   - Else → all per-section passes done; exit (loop driver stops after no-op ticks; outer skill launches `/forge whole-plan-post` next).

#### Step 2 — per-section pass (fact-check, requirements, critique)

1. Find the first (lowest-numbered) section with the current pass unticked.
2. **Stamp section timing start.** Write `started = <now>` into `**Timing**.refinement.<pass>`.
3. Apply the pass to that one section:
   - For fact-check/requirements: **must actually read the source files** referenced, not just re-read the plan.
   - For critique: invoke `Skill(skill: "critique", args: <prompt>)` as described in `critique.md`.
4. **Stamp section timing finish.** Write `finished = <now>` and `actual_seconds = finished - started` into the same `**Timing**.refinement.<pass>` row.
5. Append an evidence blockquote to the section body, immediately above the "Review passes" / "Implementation" lines:
   ```markdown
   > **<pass>:** <one-line summary> (actual=<actual_seconds>s, est=<per-pass est>s). <Details as bullets if needed.>
   ```
   The blockquote must contain substance. The timing parenthetical is not optional; it's how we spot drift.
6. Tick the `[<pass>]` checkbox for this section.
7. **No commit.** Plan file is at root and gitignored under the new layout — the in-memory edit-to-disk from step 6 is the only persistence. Feature branch gets nothing from refinement. Under fan-out, the agent writes to its staging file instead of the plan file in step 6; the parent applies the merge after the batch returns.

8. **Mirror sync** (gated on `plan_storage: github-issue`): always drain `pending-sync.jsonl` first (oldest entries, stop on first failure). Then:
   - Resync the issue body if **any** section's box just ticked in this iteration (the issue body reflects the plan's current state — always re-render).
   - If this iteration's tick was the **last** `[ ] <pass>` box for the current pass across all sections (i.e. the pass has now completed), post a comment:
     ```
     Refinement · <pass> complete — <N> sections, <summary>.
     ```
     Where `<summary>` captures what the pass did (e.g. fact-check: "<drift-count> line-range drifts corrected, estimate <delta>"; requirements: "<added-count> new requirements surfaced, estimate <delta>"; critique: "<N> ui sections reviewed").
   - If this isn't the last tick for the pass: skip the comment, keep the body resync.

   Failure handling: queue to `pending-sync.jsonl` per `issue-mirror.md` § Retry queue. Never halt. No-op when `plan_storage: none`.

#### Step 3 — exit

1. **Anti-batch guard.** `/forge refine-step` ticks exactly one (section, pass) box per iteration. Ticking multiple boxes — even across different per-section passes — is a contract violation.
2. **Exit.** The runtime fires the next iteration at the 1m tick (or immediately after this one if it ran longer than 60s). If no per-section work remains, subsequent iterations exit immediately, the loop driver stops, and the outer skill launches `/forge whole-plan-post`.

### Refinement completion

After `/forge whole-plan-post` finishes (its loop driver stops), the outer skill:

1. Writes `actuals.refinement_minutes` = sum of per-pass `actual_seconds` across all sections, ÷ 60, rounded.
2. Stamps `phase_timings.refinement.finished_at = now`.
3. Sets `status: refining_complete`.
4. Kicks off execution: `Skill(loop, "1m /forge execute-step")`.

## Why three loops, not one

For **per-section passes**, batching is a failure mode. fact-check that doesn't read this section's files, requirements that enumerates this section's bullets — the work is local; batching collapses "attention per section" into "a glance at the whole plan," which is what the skill was rewritten to prevent. So `/forge refine-step` stays one (section, pass) per iteration.

For **whole-plan passes**, the opposite is true: per-section iteration is the failure mode, AND wrapping the single global decision in its own tick of the per-section loop is pure overhead. You can't reorder §3 without seeing §1–§12, and once you've made the call there's nothing left to iterate on. So `/forge whole-plan-pre` and `/forge whole-plan-post` each do both their passes in a single iteration and exit.

The three-loop structure matches the shape of the work:
- **whole-plan-pre** and **whole-plan-post** each fire once (for plans ≤15 sections) and stop — the /loop wrapper is just the invocation mechanism, not a pacing discipline.
- **refine-step** uses the 1m cadence for its genuine purpose: a focus rhythm for many narrow per-section iterations.

## Estimate revision at pass boundaries

When step 2 detects that the current pass has just completed (last section for the pass was ticked in this iteration), recompute the estimate before moving to the next pass. See `estimation.md` → "Revisions during elaboration" for the formula and the `estimate_history` append rule.

Mechanically, inside the iteration that finishes the pass:

1. Do the normal tick + evidence + commit for the current (section, pass).
2. Detect: "this iteration just ticked the last `[<pass>]` box for this pass."
3. Recompute `estimated_minutes.refinement` + `estimated_minutes.execution` using current `total_sections`, current `ui_sections`, current per-section seconds overrides.
4. Update `estimated_minutes.*` and append to `estimate_history` with `phase: refinement.<pass>` and a one-line `reason`.
5. If delta since last boundary is >25%, print a warning line in the user-visible status (not a pause).
6. Commit the plan file (separate commit from the section commit — `git commit -m "forge: estimate revised after <pass> for <slug>"`).
7. Exit. The next 1m tick fires the first iteration of the next pass.

## Exit

Refinement completes after all three loops (`whole-plan-pre` → `refine-step` → `whole-plan-post`) have stopped. See "Refinement completion" above for the actions the outer skill takes.

Print to user when execution starts:
```
✓ Refinement complete — <N> sections × 7 passes.
  <actual_minutes>min spent (estimate was <estimate>min).
  Starting execution loop.
```

## Don't

- **Don't batch per-section passes.** fact-check, requirements, critique run one section per iteration. An iteration that ticks multiple boxes on these passes is a regression.
- **Don't per-iterate whole-plan passes.** organise, prioritise, re-organise, re-prioritise run as one iteration over the full scope (or one chunk for plans >15 sections). An iteration that ticks a single section's box on these passes is also a regression — the global judgement wasn't made.
- **Don't fake fact-check.** If the skill didn't actually read the source files, the pass didn't run.
- **Don't skip re-organise/re-prioritise.** Even if nothing changed during fact-check/requirements/critique, the re-passes must run — the evidence blockquote can say "no post-review changes, <concrete thing checked>" but the check itself is not optional. Skipping is the old failure mode (plans that ship with stale ordering relative to verified facts).
- **Don't tick a checkbox without an evidence blockquote.** An empty tick is a lie — for whole-plan passes, every in-scope section needs its own blockquote even if the global decision is "no change".
- **Don't change section *intent* during refinement** — only sharpen wording, ordering, splits, fact-checks, requirements coverage. If the brief itself needs to change, the user should `/forge iterate` instead.
- **Don't skip commits** between iterations — the progress trail is the safety net.
- **Don't skip critique for ui sections.** It's mandatory, not complexity-gated.
