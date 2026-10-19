---
name: forge
description: Brief → researched plan → multi-pass refinement → section-by-section execution. Drives /loop autonomously, tracks progress in .forge/plans/<slug>/iteration-N.md, with upfront time estimates as loops × seconds-per-loop.
user_invocable: true
args:
  - name: brief
    description: A few lines describing what's needed. Use "continue" to resume after the review gate, or "iterate <feedback>" to start a new iteration on a completed plan.
    required: false
triggers:
  - "forge"
  - "plan and ship"
  - "iterate plan"
---

# forge

A standardised plan-and-ship workflow. One invocation of `/forge` runs the full lifecycle — research, planning, refinement, execution — pausing only at gates worth your attention.

## When to use

- Non-trivial features or changes that benefit from an explicit plan and multi-pass execution.
- Anything you'd otherwise plan in a markdown file and then drive through several `/loop` passes.

## When NOT to use

- Single-line fixes, typos, renames a single grep can handle. Just do them.
- Pure research or exploration with no implementation. Use the Explore agent directly.

## Modes

| Invocation | Behaviour |
| --- | --- |
| `/forge "<brief>" [--in-place]` | Start a new plan. Runs Phase 0 (intake) → Phase 1 (planning) → pause for review. By default, intake creates a dedicated git worktree on branch `forge/<slug>` cut from the repo's default branch, and every subsequent phase (plan, refine, execute, review) runs inside it. `--in-place` opts out — the run happens at the root on the current branch, with no worktree. |
| `/forge continue <slug>` | Resume after the review gate. Runs Phase 2 (refinement) → Phase 3 (execution), inside the worktree. **Slug is required and explicit** — every gate's exit print includes the exact command to paste, so the slug is always at hand. This makes `/clear` between phases safe: the command carries all the state needed to resume. Without a slug, errors with a pointer to `/forge list --resumable`. |
| `/forge iterate <slug> "<feedback>"` | Start `iteration-<N+1>.md` scoped to the feedback delta. Re-enters the plan's existing worktree (recreating it from the branch if gone). **Refuses if the current iteration isn't complete** — use the pause + edit flow for in-flight feedback (see "In-flight feedback" below). |
| `/forge pause` | Halt the active `/loop`. Use when mid-run feedback arrives: pause, edit the plan file, `/forge continue <slug>`. (No slug needed on pause — it acts on the running loop.) |
| `/forge status <slug>` | Print the named plan's frontmatter + section progress. |
| `/forge list [--resumable\|--complete]` | List every plan across all forge worktrees (and the root under `--in-place`) with status, progress, last-updated. Filters narrow to resumable or complete plans. Use this to look up a slug when you've forgotten it. |

## Workflow phases

| Phase | Reference | Exit criteria |
| --- | --- | --- |
| 0 — Intake | `references/intake.md` | Worktree created at `.claude/worktrees/<slug>/` on branch `forge/<slug>` (cut from the repo's default branch), `iteration-N.md` skeleton written inside it with frontmatter only, skeleton committed. Planning phase timer stamped. Under `--in-place`, worktree creation is skipped and the plan lives at root. |
| 1 — Planning | `references/planning.md` | Plan body filled (Context, Research, Sections with Requirements + Manual validation), self-check passed, upfront estimate set (AI subtotal + manual_validation line), plan committed on the feature branch, `status: awaiting_review`. **Mandatory user gate.** |
| 2 — Refinement | `references/refinement.md` | All 4 mandatory passes (organise, prioritise, fact-check, requirements) ticked for every section, plus critique for every `ui` section. Each tick backed by an evidence blockquote with per-pass timing. |
| 3 — Execution | `references/execution.md` | All section `[x] initial` boxes ticked with per-section timing stamped, Requirements walkthrough + Verification green for each. `## Review` section appended (estimate vs actual, drift table, git log, manual-validation checklist). `status: complete`. |
| 4 — Iteration | `references/iteration.md` | Optional follow-up. New iteration file at status `complete`. |

### What each refinement pass does (all mandatory)

Seven passes, run in strict order. Each is either **whole-plan** (one iteration handles every section) or **per-section** (one iteration handles one section).

1. **organise** _(whole-plan)_ — section ordering, grouping, splits. Evidence must name changes or explicitly confirm none needed.
2. **prioritise** _(whole-plan)_ — every section mapped to a real requirement; optional flags applied.
3. **fact-check** _(per-section)_ — **re-read every named source file**; confirm line numbers, symbol names, deletions noted in research are still accurate. Update plan inline on drift.
4. **requirements** _(per-section)_ — enumerate section's concrete requirements; confirm Files covers them all; confirm Verification exercises them all.
5. **critique** _(per-section, `ui` only)_ — invoke `/critique` on the section; append the critique as an evidence blockquote. Not a rubber stamp — if the critique is vacuous, re-run.
6. **re-organise** _(whole-plan)_ — re-run organise given what fact-check/requirements/critique changed. Skips nothing; evidence can read "no post-review changes" but the check itself is not optional.
7. **re-prioritise** _(whole-plan)_ — same reasoning for `optional` flags, and sets priority on any section added during critique.

Passes 6–7 exist because the earlier per-section passes change the plan — late discoveries should land in the plan before execution starts, not as a `/forge iterate` after the fact.

Passes are **fixed**. There is no `review_passes_target` knob. Skipping passes is the failure mode this skill was rewritten to prevent.

## Plan file location

**The plan file never lives inside a worktree.** Plans always live at the root repo under `.forge/plans/<slug>/iteration-<N>.md` — single location, regardless of whether worktree mode or `--in-place` is in use. `.forge/` is always-gitignored; plan state is local scratch rather than a committed artifact.

**Cwd split:** plan reads/writes run from the **root cwd**; code edits + `git commit` for source files run from the **worktree cwd** (`.claude/worktrees/<slug>/` in worktree mode, or the same root cwd under `--in-place`). Downstream phases use the `worktree_path` frontmatter field to switch between them.

Always read the plan file fresh at the start of every loop iteration — never rely on prior context.

## List mode

`/forge list` scans the single root plan directory: `.forge/plans/*/iteration-*.md`. Plans no longer live inside worktrees, so there's one source and no dedupe needed. For each slug it picks the latest iteration (highest N), reads the frontmatter, and prints a single row. Output format:

```
slug                   iter  status            progress  last updated
pdp-basket-support     1     refining           3/18     2d ago
tab-bar-navigation     1     complete          12/12     5d ago
auth-migration         2     awaiting_review    0/8      1h ago
tab-bar-navigation     2     failed             7/12     3h ago   ← §8 verification failed
```

Columns:
- **slug** — directory name under `.forge/plans/`.
- **iter** — highest iteration number for that slug.
- **status** — from frontmatter (`planning`, `awaiting_review`, `refining`, `executing`, `complete`, `paused`, `failed`).
- **progress** — `sections_complete / total_sections`.
- **last updated** — human-readable time since `last_updated` frontmatter (or file mtime as fallback).
- **trailing note** — for `failed` status, shows which section failed (read `failure:` field from that section).

**Filters:**
- `/forge list --resumable` — only rows where status ∈ `{awaiting_review, refining, executing, refining_output, paused, failed}`. These are the plans you can pick up with `/forge continue`.
- `/forge list --complete` — only `status: complete`. These are the plans eligible for `/forge iterate "<feedback>"`.

No filter = show everything, sorted by `last_updated` descending. Helpful when you've got multiple plans in flight and need to remember slugs.

### Implementation

Single-path filesystem scan at the root. Pseudocode:

```python
rows = []

for slug_dir in Path('.forge/plans').glob('*'):
    latest = max(slug_dir.glob('iteration-*.md'), key=iteration_number)
    fm = parse_frontmatter(latest)
    row = {
      slug: slug_dir.name,
      iter: fm.iteration,
      status: fm.status,
      progress: f'{fm.sections_complete}/{fm.total_sections}',
      last_updated: humanize(fm.last_updated or latest.mtime),
      branch: fm.get('branch'),
      worktree_path: fm.get('worktree_path'),
    }
    if row.status == 'failed':
      row.note = find_failed_section(latest).failure
    rows.append(row)

emit_sorted(rows, key='last_updated', desc=True)
```

> **zsh gotcha:** if you port this to bash/zsh literally, rename the `status` field — `status` is a read-only built-in in zsh (mirror of `$?`) and assigning to it fails with `read-only variable: status`. Use `plan_status` or `st` in shell.

No state writes — list is read-only. The command is a terminal print, not a new phase.

## In-flight feedback (pause + edit)

Feedback often arrives mid-run — you notice a section is wrong, a requirement is missing, or a later section needs adjusting based on what an earlier one discovered. **Do not call `/forge iterate` for this** — iterate is for *follow-up after a complete iteration*, not mid-flight adjustment. The iterate command will refuse if the current iteration isn't `complete`.

The in-flight adjustment pattern:

1. **`/forge pause`** — halts the active loop. In-flight iterations finish their current tick, then subsequent ticks exit.
2. **Edit `.forge/plans/<slug>/iteration-<N>.md` directly**. Options depending on what the feedback targets:

   | Feedback target | Edit |
   | --- | --- |
   | A section that hasn't executed yet | Add/remove bullets in its `Requirements`, adjust `Description`, change `Files` list, tweak `Verification`. The loop reads fresh, so edits propagate to the next execution iteration for that section. |
   | A brand-new piece of work | Add a new section at the end (or in the right dependency position). Fill in Files/Description/Requirements/Verification/Manual validation/Tags. Leave `[x] initial` unticked. Next execution tick picks it up. |
   | A completed section that's wrong (needs redo) | **Preferred**: add a new section that does the redo work with fresh Requirements — keeps the original's history intact. **Alternative**: flip `[x] initial` back to `[ ]` on the completed section; but **you must manually revert the prior change first** or the re-execution will double up. The preferred option is cleaner 9 times out of 10. |
   | Organise/prioritise decisions were wrong | Edit section order, add `optional: true`, split sections. The already-ticked organise/prioritise boxes stay — you're making a manual adjustment, not re-running a pass. Note the change in a new evidence blockquote tagged `> **manual-adjust:** …` so the audit trail is honest. |

3. **`/forge continue <slug>`** — resumes the loop. The next iteration reads the plan fresh from disk and picks up wherever work is outstanding, including any changes you made. (Optionally `/clear` first if context feels heavy — the slug-explicit command is `/clear`-safe by design.)

Why this works: every loop iteration in the skill reads the plan file fresh. There's no in-memory cache of "what the plan was when the loop started." So edits made while paused are indistinguishable from the plan being that way all along.

Why this is preferred over `/forge iterate`: iterate creates a whole new iteration file with its own research, refinement, execution — that's the tool for "follow-up after shipping." For mid-flight adjustments, a new iteration is massive overkill and loses the continuity of the current run.

## Worktree mode (default)

Every `/forge` run creates a dedicated git worktree on branch `forge/<slug>`, cut from the repo's default branch. The worktree is for **code-change work only** — the plan file lives at the root at `.forge/plans/<slug>/iteration-<N>.md` regardless of mode (see "Plan file location" above). Intake, planning, and refinement run primarily from the root cwd (plan reads/writes); execution cd's into the worktree to edit source files and commit them to `forge/<slug>`. The default branch is not touched until the user merges.

**What intake does (Phase 0):**

1. Detect the default branch:
   1. `gh repo view --json defaultBranchRef -q .defaultBranchRef.name` (authoritative when `gh` is authed and a GitHub remote exists).
   2. Fall back to `git symbolic-ref --short refs/remotes/origin/HEAD | sed 's@^origin/@@'`.
   3. Fall back to `main` or `master` if either exists locally.
   4. Hard fallback: `main`, with a warning surfaced.
2. Create the worktree and branch:
   ```
   git worktree add -b forge/<slug> .claude/worktrees/<slug> <base_branch>
   ```
3. `mkdir -p .forge/plans/<slug>` **at the root** (not inside the worktree), write the skeleton. No plan commit — `.forge/` is gitignored.
4. Code-change tool calls later in the run route into the worktree; plan reads/writes stay at root.

Frontmatter records the decision so downstream phases know what to do:

```yaml
worktree_enabled: true
worktree_path: .claude/worktrees/<slug>
branch: forge/<slug>
base_branch: main          # whatever was detected
```

**During the run:**
- Plan reads/writes happen at root `.forge/plans/<slug>/iteration-<N>.md`. Plan is never committed.
- Code edits + `git commit` for source files happen inside the worktree, landing on `forge/<slug>`.
- `/forge list` from anywhere under the root shows every slug's current status by scanning `.forge/plans/*`.
- **Changes shipped** in the Review runs `git log --stat <base_branch>..HEAD` — the whole feature branch, source-only commits that will merge into the base. No plan-file noise in the diff.

**At completion:**
The Review's Exit print surfaces the merge/discard commands; the skill never auto-merges or auto-removes the worktree:
```
Branch: forge/<slug>   Base: <base_branch>   Worktree: .claude/worktrees/<slug>
To merge:    git -C <root> merge forge/<slug>
To discard:  git -C <root> worktree remove .claude/worktrees/<slug> && git -C <root> branch -D forge/<slug>
```

Whether to merge, rebase, or discard is a user decision — especially since manual validation hasn't run yet.

**Iteration:**
`/forge iterate "<feedback>"` on a completed plan re-enters the same worktree and creates `iteration-<N+1>.md` on the same `forge/<slug>` branch. If the worktree was removed but the branch still exists, it's recreated with `git worktree add <worktree_path> forge/<slug>`. If both are gone (post-merge cleanup), a new branch is cut from `base_branch` as if starting fresh, with prior iteration's research notes copied forward.

## In-place mode (`--in-place`)

Escape hatch for users who are already on a throwaway branch and find worktree indirection unhelpful. Passed at intake:

```
/forge "<brief>" --in-place
```

Effect:
- No worktree is created; `worktree_enabled: false`, other worktree fields `null`.
- The plan lives at `.forge/plans/<slug>/iteration-<N>.md` at the root.
- All commits (intake, plan, refinement, execution) go to whatever branch was checked out when `/forge` ran.
- **Changes shipped** uses the original grep-based range: `git log --stat --grep='^forge: <slug> '`.
- No merge/discard banner at exit — the commits are already on the branch the user asked to be on.

`--in-place` is opt-in, chosen per-run. It cannot be flipped mid-run.

## Issue mirror mode

Optional. When `.forge/config.json` contains `"plan_storage": "github-issue"`, forge mirrors the plan to a GitHub issue so the artifact is visible + shareable + discoverable across teammates. Absent config = `plan_storage: none` = current local-only behaviour (unchanged).

**What mirrors when:**
- Phase 1 end: creates the GitHub issue (`gh issue create`), populates body from plan, posts "Phase 1 complete — awaiting review" comment. Writes `issue_number` + `issue_url` into frontmatter.
- End of each refinement pass (organise+prioritise, fact-check, requirements, critique, re-organise+re-prioritise): resyncs the body and posts a pass-summary comment. ~5 comments per refinement.
- Per-section execution commit: resyncs body (section's `[x] initial` box reflected) + posts a per-section comment with the commit sha.
- Review: final body resync + "Run complete — …" comment. Appends a `## PR body snippet` block to the **local** plan (not mirrored) for copy-paste into `gh pr create`.

**Area labels:** issues carry a base `forge` label plus `area:*` labels inferred from the Files list against an allowlist in config. Supports cross-plan discovery — before the awaiting_review gate, forge queries open `forge`-labeled issues and writes an `## Overlap report` (file-level conflicts + area-level adjacencies) into the plan body so the user can spot multi-user collisions at review time.

**Failure handling:** if `gh` isn't authed or a sync call fails, forge queues the write to `.forge/plans/<slug>/pending-sync.jsonl` and continues. Subsequent pass boundaries drain the queue (oldest first). Never blocks a run on a mirror failure.

Full reference: `references/issue-mirror.md` (config schema, body layout, retry queue, failure modes, PR snippet). Cross-plan algorithm: `references/cross-plan-discovery.md`.

## Loop driver

Forge drives `/loop` itself via the Skill tool, **and each loop iteration delegates the actual work to a fresh subagent** via the Agent tool. Both layers are non-negotiable. Without `/loop`, sections get batched in conversation turns (failure mode #2 in "Anti-patterns"). Without subagent delegation, file reads and per-iteration evidence accumulate in the parent context until auto-compact kicks in — and auto-compact is lossy: it has no awareness of which reads are still relevant, so it tends to summarise plan content (which is on disk and re-readable for free) and drop source-file reads (which are the work). The Anthropic API offers no programmatic compaction trigger, so subagent isolation is the only autonomous lever.

Each phase that uses `/loop`:

1. Computes the loop prompt (e.g. `/forge refine-step`, `/forge whole-plan-pre`).
2. Calls `Skill(skill: "loop", args: "1m <prompt>")` — **fixed 1-minute interval**, not dynamic mode. The runtime fires a new iteration every 60s; if an iteration takes longer than 60s, the next fires as soon as the current one finishes (no gap). So cycle time = `max(60s, in-turn work time)` — naturally bounded by the work itself.
3. Each loop iteration's parent body is **narrow**: spawn an `Agent(...)` with the per-iteration contract, receive its ≤2-line summary, exit. The agent reads the plan file fresh from disk, reads any source files needed, does the work, edits the plan, commits (execution only — refinement plan is gitignored), and returns. The agent's transcript dies on return; only its summary remains in the parent's context. After a handful of no-op summaries (agent reports "no work — phase complete") the loop driver stops and the outer skill invokes the next loop (or transitions phase).

**Refinement uses three loops in sequence** (matching pass shape):

```
Skill(loop, "1m /forge whole-plan-pre")    # organise + prioritise (single iteration)
Skill(loop, "1m /forge refine-step")        # fact-check + requirements + critique (one iteration per section/pass)
Skill(loop, "1m /forge whole-plan-post")   # re-organise + re-prioritise (single iteration)
```

**Execution uses one loop**: `Skill(loop, "1m /forge execute-step")`.

**Why fixed 1m instead of dynamic + ScheduleWakeup?** Dynamic mode added ~60s of dead time between iterations by design (the minimum ScheduleWakeup delay) for no functional benefit — the iterations weren't racing anything. Fixed 1m gives back-to-back cycles when work > 60s (which covers most passes) and caps idle at 60s when work is shorter. Simpler model, honest cycle times, no cadence decision tree.

### Subagent boundary (context discipline)

Every loop iteration spawns a fresh `Agent(...)` to do the work. This is the mechanism that keeps a long forge run (50+ iterations across refinement and execution) from drifting into auto-compaction.

**What the parent's iteration body must pass to the agent** (in the prompt, not the conversation):

- Slug, iteration number, root cwd, worktree path + base branch (when `worktree_enabled: true`).
- Plan file absolute path: `<root>/.forge/plans/<slug>/iteration-<N>.md`.
- Pointer to the reference doc the agent must follow: `references/refinement.md` for refine-step / whole-plan-pre / whole-plan-post; `references/execution.md` for execute-step.
- The per-iteration contract verbatim (see "Per-iteration contract" below).

**What the parent must NOT pass:** plan contents, source files, prior iteration evidence. The agent reads those itself — the whole point is that those reads happen in throwaway context.

**What the agent must return** — ≤2 lines, one of:

- `ticked §<n> <pass> — <one-line evidence summary>` (work done; plan edited; commit sha appended for execution).
- `no work — <pass> complete` or `no work — phase complete` (last iteration of a pass / phase).
- `halted: <reason>` (gate, verification failure, dirty tree, fact-check drift halt).

Anything longer is a contract violation — the agent's full reasoning lives in the plan's evidence blockquotes (which it just wrote to disk under sequential mode, or to a staging file under fan-out — see below), not in the return message. The parent's job is to read the return, decide whether the loop should keep going, and exit.

**Prompt template** (parent fills this in per loop tick):

```
You are running one iteration of <pass-name> for forge plan <slug>, iteration <N>.
Section: §<n> (under fan-out, each agent gets a different §).

Plan file: <root>/.forge/plans/<slug>/iteration-<N>.md
Root cwd: <root>
Worktree cwd: <worktree_path or "n/a — in-place">
Base branch: <base_branch or "n/a">
Mode: <sequential | fan-out>
Staging file (fan-out only): <root>/.forge/plans/<slug>/iteration-<N>/staging/§<n>-<pass>.md

Read references/<refinement|execution>.md for the per-iteration contract for this pass.
Read the plan file fresh from disk before doing anything.
Do exactly the assigned (§<n>, pass) of work per the contract.
Sequential mode: edit the plan file directly, return ≤2 lines.
Fan-out mode: write evidence + tick + frontmatter delta to the staging file (do NOT edit the plan file), return ≤2 lines.
```

**Subagent model selection.** Pass `model:` explicitly on every `Agent(...)` call — defaults inherit from the parent (typically opus), which is wasteful for narrow per-section passes. Per-pass defaults:

| Pass | Default model | Reason |
| --- | --- | --- |
| fact-check | sonnet | Verify line ranges + symbols; precise but not deeply judgmental — sonnet handles it reliably at ~5× lower cost than opus |
| requirements | sonnet | Enumerate + check + verification rung selection; slight judgement, sonnet sufficient |
| critique (wrapper) | sonnet | The wrapping agent is a thin invoker for `/critique`; the skill itself drives its own model choice |
| execute | sonnet | Read files, edit code, walk requirements, run verification — sonnet handles typical sections |
| refine-output | sonnet | Polish sweep; lighter than execute |
| whole-plan passes | n/a | Run in parent (no subagent) — model is whatever the parent session is on |

**Per-plan override.** Set `subagent_model:` in plan frontmatter as a map to override defaults for that plan: `subagent_model: { execute: opus }` bumps execution back to opus for plans with highly complex sections. Override sparingly — sonnet is the right default for the contract this skill enforces; the override exists for the rare case where a section's judgement genuinely needs opus, not as a quality safety net.

### Fan-out

Per-section passes can run multiple agents in parallel. Whole-plan passes cannot — the judgement is global.

Under fan-out, the parent loop iteration spawns up to `fan_out_width` agents in a single message (multiple `Agent` tool calls). Each agent owns a different §, reads the plan + its own source files independently, and writes its result to a per-section staging file at `<root>/.forge/plans/<slug>/iteration-<N>/staging/§<n>-<pass>.md`. The agents do **not** edit the plan file or commit — the parent does both, in section-number order, after all agents return.

**Default fan-out widths** (override per-plan via frontmatter `fan_out:` map):

| Pass | Default width | Reason |
| --- | --- | --- |
| fact-check | 6 | Cheap reads, no shared state |
| requirements | 4 | Slightly more thinking, plan edits |
| critique | 3 | Invokes /critique skill, heavier |
| execute | 3 | Heavier work, may share build/test resources |
| refine-output | 3 | Polish sweeps, similar weight to execute |
| organise / prioritise / re-organise / re-prioritise | 1 | Whole-plan, judgement is global — never parallelise |

**Parent merge sequence** (after all agents in the batch return):

1. Read each staging file in section-number order.
2. Apply each section's evidence blockquote + checkbox tick + per-pass timing row to the plan file.
3. Update frontmatter once for the batch (`sections_complete += batch_size`, `last_updated`).
4. For execution: apply each section's source-file commit in section-number order — one commit per section, so `git log --grep='^forge:'` and the Review's "Changes shipped" stay readable.
5. Delete the merged staging files (audit-trail-friendly: the plan's evidence blockquotes are now the durable record).
6. If pass complete (no `[ ] <pass>` boxes left), recompute estimate per `estimation.md` → "Revisions during elaboration".
7. Exit the iteration. The next 1m tick fires the next batch.

**Execution dependency handling.** Before fanning out execute-step, the parent computes the **ready set** = sections with `[ ] initial` unticked AND every `Depends on: §N` reference pointing to a section with `[x] initial` ticked. Fan-out spans `min(|ready set|, fan_out_width)`. Sections never run before their dependencies; sections free up as soon as their deps tick.

**Failure isolation.** Each agent succeeds or fails independently. If §5's agent fails (fact-check drift, verification fail, dirty tree), its staging file is missing or marked `failure:` — the parent applies merges only for successful staging files. The other agents in the batch still tick. For halt-class failures (gate hit, verification fail), the parent halts the loop after applying the batch's successes; user resumes via `/forge continue` after fixing.

**Why staging files, not larger returns?** The ≤2-line return contract is non-negotiable — full evidence blockquotes can be 5-15 lines with source-file citations. Staging files keep agents free to write rich evidence without bloating parent context or breaking the return contract. Staging files also are the audit artefact if a parent merge crashes midway: the next iteration sees the leftover staging files, applies them, and proceeds.

**Sequential mode (`fan_out_width: 1`)** keeps the original single-agent flow — agent edits the plan directly, no staging. Useful for debugging, or for plans where parallel writes would be confusing (e.g. a tightly-coupled refactor where every section touches the same files).

**When does the loop stop on its own?**
- All section work is complete → iteration writes the completion artefacts (e.g. `## Review`) and exits. The loop keeps ticking, but subsequent iterations find no work and exit immediately — the loop driver treats repeated no-op iterations as a signal to stop. Alternatively the iteration can call `/forge pause` directly if the runtime supports that.
- A section is tagged `gate: true` → halt by printing the gate message and exiting the iteration. User resumes with `/forge continue`, which restarts the `/loop`.
- A section's Verification fails → mark `[!] failed`, write a `failure:` field, exit. User resumes after fixing.

**What the loop should NOT do:**
- Stop after a section just to ask for permission to continue. If the section succeeded and the next one has no gate, the next iteration fires automatically at the 1m tick. The user interrupts with `/forge pause` if they want to stop; they don't have to actively keep the loop alive.
- Call ScheduleWakeup. It's not wrong per se, but it's unnecessary under fixed-interval mode and reintroduces the dead-time problem.

### External waits inside iterations

If an iteration's work includes a long-running external command (a full build, a test suite that takes minutes), the wait happens **inside the iteration** — the command runs synchronously, the iteration blocks until it returns, and the next iteration fires ASAP after that. This burns a prompt-cache TTL for long waits (5min+), which is the same cost dynamic mode's `ScheduleWakeup(600)` would pay. Long waits are rare; typical verifications finish in seconds.

### Per-iteration contract (non-negotiable)

This contract applies to the **subagent** each iteration spawns — the parent's job is just to invoke the agent and relay its return. The agent's scope depends on the pass shape:

- **Per-section refinement passes** (fact-check, requirements, critique) and **execution**: exactly one section per iteration. Ticking multiple boxes across sections is a contract violation.
- **Whole-plan refinement passes** (organise, prioritise, re-organise, re-prioritise): exactly one full scope per iteration — every section with the pass unticked, or the next chunk of ≤10 for plans >15 sections. Ticking only some boxes is a contract violation (the global judgement wasn't made); ticking boxes outside the chosen scope is also a contract violation.

Before ticking any checkbox (for either shape):

- Read the plan file fresh (not prior context).
- Do the actual work — for fact-check/requirements, read the named source files, not just re-read the plan.
- Append an evidence blockquote (`> **<pass>:** …`) with substance — what was checked, what changed, what was confirmed. For whole-plan passes, *every* in-scope section needs its own blockquote citing that section's decision (even if "no change — grouped with §4").
- Commit the plan (refinement) or the change + plan (execution).
- **Exit the iteration.** Do not continue in the same turn. The runtime fires the next iteration at the 1m tick (or immediately after the current one if work > 60s).

An iteration that ticks a checkbox without an evidence blockquote is a contract violation. An iteration that ticks boxes outside the shape's allowed scope is a contract violation. Both produce lying plans.

## Timing capture and the Review section

Every loop iteration records wall-clock start/finish timestamps. Where they live:

- **Per-section execution timing** — in the section's `**Timing**.execution` row and a `> **timing:**` evidence blockquote. Written when `[x] initial` ticks.
- **Per-pass refinement timing** — in the section's `**Timing**.refinement.<pass>` row and folded into the pass's evidence blockquote as `(actual=<Ns>, est=<Ns>)`.
- **Per-phase windows** — `phase_timings.<phase>.started_at` / `finished_at` in frontmatter, set at phase boundaries.
- **Aggregate actuals** — `actuals.<phase>_minutes` in frontmatter, computed from the per-section sums at phase exit.

At completion, execution appends a `## Review` section to the plan file containing:

1. Estimate-vs-actual table per phase (plus an AI subtotal and a manual-validation line).
2. Per-section drift rows for any section where actual/estimate is >1.5× or <0.5×.
3. **Cadence** — observed inter-iteration gap stats (mean/median/p90 per phase), derived from consecutive Timing stamps. Flags if mean gap drifts >25% from the 90s baseline, so next plan's estimate can recalibrate.
4. **Changes shipped** — verbatim `git log --stat --grep='^forge: <slug>'` output. This is the authoritative record of what actually changed, not what the plan claimed would change.
5. **Manual validation checklist** — one box per section's `Manual validation` field, for the user to tick off locally.

See `references/estimation.md` for formulas and `references/plan-schema.md` for the exact Review shape.

**Why manual validation is first-class.** The AI's time is what forge pays; the user's time opening the app and clicking through is real cost that the headline estimate used to hide. A 13h plan may be "3h AI + 10h validation" — only the split makes that visible. Phase 1 estimates it, the Review surfaces it, the user fills in the actual after doing the checklist.

## Anti-patterns the skill guards against

These are the failure modes observed in prior runs. Every reference file reinforces at least one of these:

1. **Rushed refinement.** Old skill had `review_passes_target: 2` for "normal" complexity, which skipped fact-check. Fixed: all 7 passes mandatory, no knob.
2. **Wrong-shape iteration.** Two regressions in one: batching per-section passes (ticking every fact-check box in one turn — produces boxes without the work) and serialising whole-plan passes (12 iterations to make one ordering decision — burns 18 min of gaps on 2 min of judgement). Fixed: pass shape is explicit (per-section vs whole-plan); the anti-batch guard rejects both failure modes.
3. **Empty tick-marks.** Ticking a checkbox without doing the work. Fixed: every tick must have an evidence blockquote — for whole-plan passes, every in-scope section's tick needs its own per-section blockquote.
4. **Verification-only execution.** Running the Verification command but not confirming every Description claim. Fixed: explicit Requirements walkthrough per section before `[x] initial`.
5. **Missing critique on UI plans.** Critique was gated behind `review_passes_target >= 4`. Fixed: critique is mandatory for every `ui` section regardless of complexity.
6. **Dirty-tree commits.** `git add -A` on a pre-dirty working tree bundled unrelated staged files into forge commits. Fixed: stage only files the section touched; if pre-staged files exist, warn and pause.
7. **Stale ordering at execution entry.** fact-check/requirements/critique routinely change section scope, dependencies, or surface missing sections — but the plan's original organise/prioritise decisions stayed frozen. Fixed: re-organise and re-prioritise run as passes 6–7, after the per-section passes, so execution enters with ordering/priority that reflects every late-discovered truth.
8. **Courtesy pauses between phases.** Earlier critique.md said critique findings showed up "at the `/forge continue` gate" — but no such gate exists post-refinement. This led agents to invent an ad-hoc pause to "let the user review critique findings" before execution, breaking the autonomous-loop contract. Fixed: critique findings are advisory only; the design has exactly three halt conditions (Phase 1 awaiting_review, `gate: true` sections, `/forge pause`); refinement → execution is automatic. See "Gates" section.

## Gates

There are exactly **three** halt conditions. Anything else is a contract violation — do not invent additional pauses.

1. **Phase 1 → refinement** (mandatory): after planning completes (`status: awaiting_review`) so the user can review the plan before refinement runs.
2. **`gate: true` on a specific section** (declared in the plan): pauses before that section's execution. Used for risky/destructive sections that warrant explicit go-ahead.
3. **`/forge pause`** (user-initiated): halts the active loop on demand. Resume with `/forge continue <slug>`.

**Anti-pattern: courtesy pauses.** Refinement → execution is **automatic**. Do not pause between passes, between refinement and execution, or after critique to "let the user fold findings in." Critique findings are advisory and live in evidence blockquotes; structural follow-ups are picked up by re-organise/re-prioritise (passes 6-7); the user reviews advisory findings post-run in the Review section and folds them in via `/forge iterate <slug> "<feedback>"`. Inserting an unplanned pause breaks the autonomous-loop guarantee the skill was built around.

Whenever forge does halt (any of the three conditions above), the exit print **must** include `/clear` + `/forge continue <slug>` together — the slug-explicit command makes `/clear` safe and the user can paste both commands without losing track of which plan to resume.

## Verification modes

Every section has a `Verification` field. Phase 1 picks from a ranked ladder — cheapest first — and only drops to Manual when a case genuinely can't be automated. See `references/verification-modes.md` for the full ladder:

shell → file assertion → unit test → http/curl → integration test → browser (MCP) → simulator (MCP) → e2e → manual.

Manual is a last resort with a strict 5-field contract (*what / where / pass / est / why*). The "why" field turns manual debt reclaimable — when a new MCP lands, grep past plans for `Why: infrastructure gap — <that MCP>` to find sections that can now automate.

Test-as-verification guardrails (from `verification-modes.md`): use existing tests only (authoring new tests is a section, not a verification), never pick flaky tests, and only use e2e if the suite is already fast (<5 min) and reliably stable.

## Reused skills (don't reimplement)

- `/loop` — for all section-by-section iteration. Always invoke via the Skill tool.
- `/critique` — for UI-tagged sections during refinement. See `references/critique.md`.
- Explore agent — for codebase research during Phase 1. See `references/planning.md`.
- `general-purpose` Agent — every loop iteration spawns one to do the actual work, keeping the parent loop's context flat across long runs. See "Subagent boundary" above for the contract.

## Quick reference

| User intent | Action |
| --- | --- |
| Start a new task | `/forge "<brief>"` (add `--in-place` to skip worktree isolation) |
| Plan looks good, run it | `/clear` then `/forge continue <slug>` (slug is in the gate's exit print — paste it) |
| Plan needs changes | Edit `.forge/plans/<slug>/iteration-N.md` at the root directly, then `/forge continue <slug>` |
| Result needs another pass | `/forge iterate <slug> "<what to change>"` (re-enters the same worktree on `forge/<slug>`) |
| Where am I? | `/forge status <slug>` |
| What plans exist? | `/forge list` (add `--resumable` or `--complete` to filter; lookup tool when you've forgotten a slug) |
| Stop the loop | `/forge pause` |
| Enable issue mirroring | Create `.forge/config.json` with `"plan_storage": "github-issue"` (see `references/issue-mirror.md` for schema) |
| Merge a finished plan | `git -C <root> merge forge/<slug>` — see the exit banner for the exact commands |
