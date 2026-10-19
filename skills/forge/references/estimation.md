# Estimation

## Principle

AI throughput is bound by **loop cadence**, not raw token speed. So estimates are `loops × seconds-per-loop`, not abstract "effort" numbers.

This makes estimates verifiable: count loops, multiply by per-loop time, compare actual vs estimate after the run.

## Per-phase formulas

### Planning phase

Wall-clock time for research + synthesis. Largely bounded by the slowest Explore agent.

| Agents | Estimate |
| --- | --- |
| 1 | 20 min (research) + 10 min (synthesis) = **30 min** |
| 2 | 35 min + 12 min = **47 min** |
| 3 | 50 min + 15 min = **65 min** |

If `complexity: high`, multiply by 1.5. (Calibration: matches the "few hours for a decent plan" baseline for complex work.)

### Refinement phase

Refinement runs **7 mandatory passes**: organise, prioritise, fact-check, requirements, (critique for `ui`), re-organise, re-prioritise. Passes split by shape — **whole-plan** (organise, prioritise, re-organise, re-prioritise) and **per-section** (fact-check, requirements, critique). See `refinement.md` for mechanics.

Per iteration wall-clock under fixed `/loop 1m`:

```
cycle_seconds = max(60, in_turn_work_seconds)
```

No inter-iteration gap constant — the runtime fires the next iteration at the 1m tick, or ASAP after completion if the iteration ran longer than 60s. Short iterations (work < 60s) get padded out to 60s by the interval; long iterations (work > 60s) run back-to-back with no dead time.

**Refinement uses three separate /loop invocations**, each fixed-1m. The whole-plan passes are paired into single iterations — one iteration covers both organise+prioritise (for the pre-loop) or both re-organise+re-prioritise (for the post-loop). For plans ≤15 sections, each of these loops fires once and exits; for plans >15, they chunk by ≤10 sections per iteration. The per-section loop (refine-step) does one (section, pass) per iteration as before.

| Loop | Passes covered | Shape | In-turn work | Per-iteration cycle |
| --- | --- | --- | --- | --- |
| whole-plan-pre | organise + prioritise | whole-plan combined | ~150s (90s organise + 60s prioritise) | **~150s** |
| refine-step (fact-check) | fact-check | per-section | ~120s | **~120s** |
| refine-step (requirements) | requirements | per-section | ~90s | **~90s** |
| refine-step (critique) | critique (ui) | per-section | ~180s | **~180s** |
| whole-plan-post | re-organise + re-prioritise | whole-plan combined | ~90s (60s re-organise + 30s re-prioritise) | **~90s** |

Each loop also incurs ~1–2 no-op ticks at the end before the driver stops (iterations read the plan, see no work, exit). Budget ~30s per loop for no-op tail cost.

Whole-plan iteration count:
```
whole_plan_iterations(N) = 1 if N ≤ 15 else ceil(N / 10)
```

**Per-section passes fan out** (see SKILL.md → "Fan-out"). The wall-clock for a fan-out pass is `batches × per_section_seconds + batches × coordination_overhead`, not `sections × per_section_seconds`. Coordination overhead = ~30s per batch (parent merge + per-section commits in order, plus subagent spawn).

```
batches(N, width) = ceil(N / width)
fan_out_seconds(N, width, per_section, coord=30) =
  batches(N, width) × per_section + batches(N, width) × coord
```

Default fan-out widths (override per-plan via frontmatter `fan_out:`): fact-check=6, requirements=4, critique=3.

```
refinement_seconds =
  whole_plan_iterations(sections) × 150                                    # whole-plan-pre
+ fan_out_seconds(sections, fan_out.fact-check, 120)                       # fact-check
+ fan_out_seconds(sections, fan_out.requirements, 90)                      # requirements
+ fan_out_seconds(ui_sections, fan_out.critique, 180)                      # critique
+ whole_plan_iterations(sections) × 90                                     # whole-plan-post
+ 3 × 30                                                                   # no-op tail across three loops

refinement_minutes = refinement_seconds / 60
```

Example: 12 sections, 4 ui-tagged, default widths (`whole_plan_iterations = 1`):
- whole-plan-pre: `1 × 150 = 150s`
- fact-check (12 sections, width 6 → 2 batches): `2 × 120 + 2 × 30 = 300s`
- requirements (12 sections, width 4 → 3 batches): `3 × 90 + 3 × 30 = 360s`
- critique (4 ui sections, width 3 → 2 batches): `2 × 180 + 2 × 30 = 420s`
- whole-plan-post: `1 × 90 = 90s`
- No-op tail: `3 × 30 = 90s`
- **Total refinement: 1410s = ~24 min** (vs 60 min sequential — ~2.5× faster).

Under sequential mode (all `fan_out_width: 1`), the formula reduces to the original `sections × per_section` since `batches = sections` and `coord` is absorbed into the 1m cycle floor (work + coord still > 60s for most passes). Old estimates for sequential plans stay accurate.

Combining the whole-plan passes into single iterations recovers ~30s per phase transition (no 1m tick alignment waste between organise and prioritise, etc.) but the three-loop structure adds ~90s of no-op tail. Net-even with the previous 59 min estimate, and materially cleaner architecturally (whole-plan work doesn't need per-section ticks).

For a 24-section plan: `whole_plan_iterations = ceil(24/10) = 3`, so whole-plan-pre + whole-plan-post = `3 × 150 + 3 × 90 = 720s = 12 min`. Fact-check + requirements: `24 × (120 + 90) = 5040s = 84 min`. Critique (assume 8 ui): `8 × 180 = 1440s = 24 min`. Total: 120 min + ~2 min no-op tail = ~122 min for a 24-section plan.

fact-check and requirements stay per-section. Those were the weak links. Pay for them. The cost is the in-turn work, not the inter-iteration delay; padding ScheduleWakeup wouldn't make the work smarter, just slower.

### Execution phase

Per iteration wall-clock = `max(60s, in-turn work)`. In-turn work is the actual implementation + verification + commit for one section.

Execution **fans out across the dependency-ready set** (see SKILL.md → "Fan-out", "Execution dependency handling"). The dependency graph determines how many sections can run concurrently — for plans with linear dependency chains, fan-out collapses to sequential; for plans with mostly-independent sections, fan-out runs at the full configured width.

```
execution_seconds = fan_out_seconds(sections, effective_width, cycle_seconds, coord=30)
```

- `cycle_seconds`: **120s default** = 120s in-turn work (read files, edit, walk requirements, run verification). Adjust per-section if obvious (one-line rename ≈ 60s; new component ≈ 300s).
- `effective_width`: `min(fan_out.execute, max_concurrent_in_dep_graph)`. For a fully-independent plan this is `fan_out.execute` (default 3). For a fully-linear plan it's 1. Compute `max_concurrent_in_dep_graph` by topological-layering the section graph and taking the widest layer.
- Coordination overhead `coord = 30s` per batch covers parent merge + per-section commits (in section order, one per section) + subagent spawn.
- If `refine_passes_target > 0`, add `fan_out_seconds(sections, fan_out.refine-output, 60, coord=20)` for the polish sweep (refine-output uses its own width, default 3; lower coord since no requirements walkthrough).

Example: 12 sections, fully-independent, `fan_out.execute=3`: `4 batches × 120 + 4 × 30 = 600s = 10 min` (vs sequential 24 min). With one refine pass at width 3: `4 × 60 + 4 × 20 = 320s ≈ 5 min` → **15 min**.

Example: 12 sections, linear chain (every §N depends on §N-1), `effective_width = 1`: `12 × 120 + 12 × 30 = 1800s = 30 min`. Coordination overhead is the trade — sequential dependency chains pay the per-section coord cost without parallelism payoff.

Compared to the old fully-sequential 24 min baseline, fan-out execution drops to ~10 min for plans with parallel sections — ~2.5× faster, matching the refinement speedup.

### Manual validation phase

This is **user** time, not AI time — the human opens the app, clicks through, confirms the outcome. It isn't on the AI's clock, but it's real hours the user pays, and leaving it out makes the headline total misleading.

Each section carries a `Manual validation` field (see `plan-schema.md`). The estimate for it is:

| Section tag | Seconds per section | Rationale |
| --- | --- | --- |
| `ui` | 90s | open page, interact, check visuals + keyboard + a11y cue |
| `backend` / `infra` | 45s | hit an endpoint or watch a log; mostly CLI |
| `refactor` / `bugfix` | 30s | smoke-test the touched path |
| audit-style (no files) | 15s | re-read the output once |

```
manual_validation_minutes = Σ (per-section manual-validation seconds) / 60
```

If a section's `Manual validation` field is explicitly marked `n/a` (e.g. pure internal refactor with type-check-only verification) it contributes 0.

Display `manual_validation` as a **separate line** in the user-facing status print — never fold it into the AI subtotal. The user needs to see "I'll spend ~N min eyeballing this after" as its own line.

### Total

```
ai_minutes    = planning + refinement + execution
total_minutes = ai_minutes + manual_validation
```

Display as `~Nmin` rounded to nearest 5. Show both the AI subtotal and the user validation line — users react to the all-in number, but the split is what lets them judge which half is too high.

## Measuring actuals

Every loop iteration records start/finish timestamps. The sources of truth:

- **Per-section execution time** → written to the section's `**Timing**` field by the execution loop when it ticks `[x] initial`. `actual_seconds = finished - started`.
- **Per-pass refinement time** → each refinement pass appends `started`/`finished`/`actual_seconds` under the section's `**Timing**.refinement.<pass>` row.
- **Per-phase windows** → `phase_timings.<phase>.started_at` set at phase entry, `.finished_at` set at phase exit. Difference is the phase actual.
- **Aggregate `actuals.<phase>_minutes`** → sum of per-section actuals for that phase, rounded to whole minutes. Set at phase exit.
- **Manual validation** → user-reported. The skill never sets `actuals.manual_validation_minutes` automatically.

Use `date -u +%Y-%m-%dT%H:%M:%SZ` (or equivalent in-tool timestamp) for all timestamps. Always UTC.

## End-of-run Review

When execution sets `status: complete`, append a `## Review` section to the plan file (see `plan-schema.md` for exact shape). The loop populates:

1. **Estimate vs actual table** — per-phase rows (planning / refinement / execution / AI subtotal / manual validation / total). Manual-validation actual is left `—`; the user fills it in later.
2. **Per-section drift rows** — one row for any section where `actual/estimate > 1.5` or `< 0.5`. Sort by ratio desc. Include a one-line note on *why* drift happened (pulled from the section's evidence blockquotes, not invented).
3. **Cadence observations** — work-time stats. For each phase (refinement + execution, not planning) and each pass within it, report the mean / median / p90 of per-iteration `actual_seconds` (the time from `started` to `finished`). Compare against the per-pass estimates from the table above. Flag any pass whose mean is >25% over estimate — that's calibration signal for next plan. See "Measuring work time" below.
4. **Changes shipped** — run `git log --stat --format='%h %s' --grep='^forge: <slug>'` for the plan's slug and paste the output verbatim. This is the "what actually changed" record — code, not intent. If the log differs materially from the plan's Files fields, flag the diff in a note above the git output.
5. **Manual validation checklist** — one checkbox per section with a non-`n/a` `Manual validation` field. The user ticks these; forge does not.

The Review section replaces the end-of-phase summary print. Instead of "ratio Xx of estimate" in the terminal, the terminal prints "Review written to <path> — see §Review for details."

### Measuring work time

Work time is `actual_seconds = finished − started` per iteration, already stored in each section's `**Timing**` block. The Review aggregates these per pass:

- **Count** — number of iterations in the pass.
- **Mean, median, p90** — central tendency + tail of per-iteration work time.
- **Estimate delta** — `(mean_work − per_pass_estimate) / per_pass_estimate` as a percentage.
- **Flag** — if mean is >25% over the pass's per-iteration estimate, the pass is slow. Not a pause condition; calibration signal for future plans.

Whole-plan passes produce one sample per chunk (so 1 sample for plans ≤15 sections). Per-section passes produce `sections` samples each. A 12-section refinement produces `1 + 1 + 12 + 12 + 4 + 1 + 1 = 32` samples across all passes — plenty of signal on where time actually went.

Append the pass-level means to `~/Developer/forge-skill/calibration.log` alongside the existing outcome row, so the v2 calibration feature (see below) can pull rolling means per pass across runs and calibrate per-pass estimates independently.

## Revisions during elaboration

The Phase 1 estimate is a starting point. Refinement is where scope actually firms up — sections get split or merged during `organise`, flagged optional during `prioritise`, files lists grow/shrink during `fact-check`, and `critique` can surface additional work. A stale estimate is worse than none.

**Recompute at each pass boundary** — end of `organise`, `prioritise`, `fact-check`, `requirements`, `critique`, `re-organise`, `re-prioritise`. Not every iteration (too noisy); not only at the end (too late).

Whole-plan passes (`organise`, `prioritise`, `re-organise`, `re-prioritise`) recompute *at the end of the single iteration that processed them* — there's no per-section boundary within those passes. Per-section passes recompute *when the last section's box ticks* for that pass (i.e. once per pass, at the iteration that completes it).

At each boundary:

1. Re-run the formulas above with the current section set, counts, and per-section seconds.
2. Update `estimated_minutes` in frontmatter to the new totals.
3. Append a row to `estimate_history`:
   ```yaml
   estimate_history:
     - phase: planning
       at: 2026-04-15T10:30:00Z
       total: 203
       delta: null
       reason: initial
     - phase: refinement.organise
       at: 2026-04-15T10:52:00Z
       total: 218
       delta: +15
       reason: split §4 into §4a/§4b (was >5min exec target)
     - phase: refinement.fact-check
       at: 2026-04-15T11:14:00Z
       total: 205
       delta: -13
       reason: §2 files list shrunk (hook already exists); dropped critique on §7 (no longer ui)
   ```
4. If the delta since the last boundary is >25%, surface it to the user in the loop's status line at the next boundary print:
   ```
   ⚠ Estimate revised: 203 → 248 min (+22%) after fact-check. Consider pausing to review.
   ```
   Don't auto-pause — just surface. The user's `/forge pause` is always available.

### Execution drift check (lighter)

Full recomputes during execution are overkill — the plan is already fixed. But after **every 3 completed sections**, compare `(sum of actuals so far) × (remaining sections / completed sections)` against `remaining estimate`. If actual pace is running >30% over estimate, append a `phase: execution.drift` entry to `estimate_history` and surface at the next iteration's status print. Same user policy: surface, don't auto-pause.

## Calibration (v2 — not in v1)

After each completed iteration, append a row to `~/Developer/forge-skill/calibration.log`:

```
2026-04-15T12:30:00Z | tab-bar-navigation | iter 1 | est=162 actual=148 ratio=0.91 | sections=12 complexity=normal signals=[ui,backend]
```

Future estimates pull a rolling-mean ratio (last 10 runs, filtered by complexity bucket) and multiply estimates by it. v1 ships without this — the heuristics above are good enough to start.

## Sanity checks

Run against the computed estimate before handing off to the user gate:

- **AI subtotal > 6 hours?** Plan should probably be split into multiple briefs. Warn the user.
- **AI subtotal + manual_validation > 8 hours?** Flag in the status print — even if the AI work is tractable, 8+ hours of validation on top is a signal the scope is too big for a single iteration.
- **Manual validation > 50% of AI subtotal?** Surface in the status print as "validation-heavy plan". Often means sections are too coarse to validate section-at-a-time — consider splitting ui sections further, or batching validation into a separate iteration.
- **Total < 15 min?** The brief probably doesn't need forge — suggest doing it directly.
- **Any single section > 5 min in execution estimate?** Phase 1 should split it.

These are nudges, not blockers. The user can proceed past any of them — but they show up in the Phase 1 print so the user can catch issues before committing to a long run.
