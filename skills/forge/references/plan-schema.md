# Plan markdown schema

Every plan file lives at `.forge/plans/<slug>/iteration-<N>.md` and follows this exact shape. The frontmatter is parsed by the skill on every loop iteration — keep it valid YAML.

## Frontmatter

```yaml
---
slug: tab-bar-navigation                  # kebab-case, set in Phase 0
brief: |                                  # user's brief, verbatim
  Add a tab bar to the bottom navigation, supporting up to 5 items
  with icons and labels.
iteration: 1                              # integer, ≥1
parent_iteration: null                    # set to N if this iterates on iteration-N
status: planning                          # see Status values below
complexity: normal                        # low | normal | high
signals: [ui, backend]                    # detected in Phase 0

# Refinement passes are FIXED, not configurable:
# organise, prioritise, fact-check, requirements (mandatory)
# + critique (for any ui-tagged section)
# There is no review_passes_target knob — skipping passes is what the
# skill was hardened against.

refine_passes_target: 1                   # 0 means skip Phase 3 refine-output sweep

# Worktree isolation is the default. The whole run (intake, planning,
# refinement, execution, review) happens inside .claude/worktrees/<slug>
# on branch `forge/<slug>`, which is cut from `base_branch` at intake time.
# Plan edits and code edits both commit to `branch`; nothing touches the
# base branch until the user merges.
worktree_enabled: true                    # set false only if --in-place was passed at intake
worktree_path: .claude/worktrees/<slug>   # relative to the root repo; absent when worktree_enabled: false
branch: forge/<slug>                      # feature branch holding this plan + its commits
base_branch: main                         # GitHub default branch at intake time (detected via `gh repo view`, falling back to origin/HEAD, then local main/master)

total_sections: 12                        # set at end of Phase 1
sections_complete: 0                      # incremented in Phase 3

estimated_minutes:                        # computed at end of Phase 1, revised at refinement pass boundaries + execution drift checks
  planning: 47
  refinement: 96
  execution: 60
  manual_validation: 18                   # user-side time to eyeball/click through each section's outcome
  total: 221

estimate_history:                         # appended at each Phase 1 completion, Phase 2 pass boundary, and Phase 3 drift check
  - phase: planning
    at: 2026-04-15T10:30:00Z
    total: 221
    delta: null
    reason: initial
  # later entries appended by refinement.organise, refinement.prioritise,
  # refinement.fact-check, refinement.requirements, refinement.critique,
  # and (if drift >30%) execution.drift

actuals:                                  # populated as phases finish
  planning_minutes: null
  refinement_minutes: null
  execution_minutes: null
  manual_validation_minutes: null         # the user fills this in after running the post-run checklist

phase_timings:                            # wall-clock windows per phase; appended as phases start/finish
  planning:
    started_at: null
    finished_at: null
  refinement:
    started_at: null
    finished_at: null
  execution:
    started_at: null
    finished_at: null

created_at: 2026-04-15T10:00:00Z
last_updated: 2026-04-15T10:30:00Z

# --- Optional mirror fields. Absent = plan_storage: none (local-only). ---
# Set by intake when .forge/config.json is present. See references/issue-mirror.md.
plan_storage: none              # none | github-issue
issue_number: null              # int | null — populated at end of Phase 1 when mirror enabled
issue_url: null                 # string | null — e.g. "https://github.com/owner/repo/issues/42"
area_labels: []                 # list — area:* labels inferred from Files list against allowlist in config
mirror_sync_state:              # tracks pending syncs; drained at each pass boundary
  last_body_sync_at: null
  last_comment_sync_at: null
  pending_sync_count: 0
overlap_report: null            # null | "N conflicts, M adjacencies" | "clean" — set by Phase 1 cross-plan discovery
---
```

The six mirror fields (`plan_storage`, `issue_number`, `issue_url`, `area_labels`, `mirror_sync_state`, `overlap_report`) are populated only when `.forge/config.json` has `plan_storage: github-issue`. Absence of the config = `plan_storage: none` and these fields stay at their defaults (the mirror is a no-op for the run). See `references/issue-mirror.md` for the config schema + sync cadence + retry queue; `references/cross-plan-discovery.md` for the algorithm that populates `overlap_report`. Mirror failures don't introduce new status values — they're surfaced via `mirror_sync_state.pending_sync_count > 0` and the retry queue.

### Status values

| Value | Meaning |
| --- | --- |
| `planning` | Phase 1 is running. |
| `awaiting_review` | Phase 1 done, user gate active. |
| `refining` | Phase 2 loop running. |
| `refining_complete` | Phase 2 done, transitioning to Phase 3. |
| `executing` | Phase 3 loop running. |
| `refining_output` | Phase 3 second sweep running. |
| `complete` | Done. Eligible for `/forge iterate`. |
| `paused` | User invoked `/forge pause`. Resume with `/forge continue`. |
| `failed` | A section's verification failed and halted the loop. See section's `failure:` field. |

## Body

```markdown
# <Title derived from brief>

## Summary

<1–2 sentences: what's shipping, what the user gets at the end.>

**Outcome**: <one sentence naming the end state a reader should expect.>

**Notable**:
- <3–5 bullets flagging surprising decisions, scope carve-outs, tradeoffs, or risks worth knowing before reading further.>

## Context
<2–4 sentences: problem, why now, success criteria.>

## Research notes
- <File-and-line refs from Phase 1 Explore agents.>
- <Existing utilities to reuse.>
- <Gotchas to avoid.>

## Sections

### 1. <Section title> — <est> min — 🔲

<!-- section bodies here -->

## Overlap report

_Present only when `plan_storage: github-issue` and cross-plan discovery ran at end of Phase 1 (see `references/cross-plan-discovery.md`). Subsections: `### Conflicts (shared files)` + `### Adjacent work (shared areas)`, or a single-line "No open forge plans overlap with this one." when clean. Position is after Sections in the local plan (chronological — written by planning.md step 6.9). The issue mirror reorders this above Sections for reader flow — see `references/issue-mirror.md` Body layout._
- **Files**: `path/to/a.ts`, `path/to/b.tsx`
- **Description**: <One paragraph: what changes, what the outcome looks like.>
- **Requirements**:
  - <Bullet per concrete requirement the execution loop must satisfy.>
  - <E.g. "remove handlePublish from TemplatePage.tsx">
  - <E.g. "add View-in-draft link in same header slot">
  - <E.g. "keep Preview button">
  - <E.g. "remove publishDraft import">
- **Verification**: <Concrete check — command to run, page to open, assertion.>
- **Manual validation**: <User-side check after the section ships — e.g. "open /tabs, confirm 5 icons visible, tap each". Phase 1 writes this; the post-run Review collates it into the user's validation checklist.>
- **Tags**: backend
- **Depends on**: §<n> (omit if none)
- **Review passes**: [ ] organise [ ] prioritise [ ] fact-check [ ] requirements [ ] critique [ ] re-organise [ ] re-prioritise
- **Implementation**: [ ] initial [ ] refined
- **Timing**:                                  # populated by loops as they run; absent keys = not yet run
  - execution: started=null, finished=null, actual_seconds=null  # initial + refined combined
  - refinement:                                # one row per pass; set when that pass ticks
    - organise: started=null, finished=null, actual_seconds=null
    - prioritise: started=null, finished=null, actual_seconds=null
    - fact-check: started=null, finished=null, actual_seconds=null
    - requirements: started=null, finished=null, actual_seconds=null
    - critique: started=null, finished=null, actual_seconds=null  # omit for non-ui
    - re-organise: started=null, finished=null, actual_seconds=null
    - re-prioritise: started=null, finished=null, actual_seconds=null
- **Est vs actual**: exec est=180s · actual=<filled at completion> · ratio=<filled>  # one-line comparator so eye can spot drift without scrolling

> _Evidence blockquotes are appended here by the refinement + execution loops._
> _Example after organise pass:_
> **organise:** Confirmed ordering — §1 has no deps and lives at top. Grouped with §4 (both navigation chrome). No splits needed.
>
> _Example after fact-check pass:_
> **fact-check:** Re-read `DestinationSecondaryNav.tsx` — `PAGES_SUB_NAV` now at lines 22-28 (plan said 22-67), updated line range inline. `pickSubNav` signature unchanged. No drift in Research notes.
>
> _Example after implementation:_
> **implementation:** Edited `DestinationSecondaryNav.tsx:44-67` — pickSubNav now returns null for /tabs/*, /compose/*, /page-overrides/*. Requirements: ✓ null on detail routes / ✓ peers stripped / ✓ list route unaffected. Verification: dev server; /pages shows sub-filters, /tabs/foo shows no subnav, /theme unaffected.
>
> _Example after timing capture (execution):_
> **timing:** started=2026-04-15T13:02:11Z, finished=2026-04-15T13:05:47Z, actual=216s. Est was 180s → ratio 1.20.

### 2. <…>

### N. <…>

## Review

_Appended by the execution loop when `status: complete`. Not present until then._

### Estimate vs actual

| Phase | Estimated | Actual | Ratio |
| --- | --- | --- | --- |
| Planning | 47 min | 44 min | 0.94 |
| Refinement | 96 min | 104 min | 1.08 |
| Execution | 60 min | 72 min | 1.20 |
| **AI subtotal** | **203 min** | **220 min** | **1.08** |
| Manual validation (user) | 18 min | — | — |
| **Total** | **221 min** | **220 min + user time** | — |

### Per-section drift

Sections where actual > 1.5× estimate or < 0.5× estimate — surface-worthy for calibrating future plans. Rows written in order of ratio, highest drift first.

| § | Title | Est | Actual | Ratio | Note |
| --- | --- | --- | --- | --- | --- |
| 4 | tab icon grid | 300s | 580s | 1.93 | design-system lookup took two extra edits |

### Cadence

Per-pass work-time stats — mean/median/p90 of per-iteration `actual_seconds`, compared against the pass's per-iteration estimate. Derived from Timing blocks; see `estimation.md` → "Measuring work time".

| Phase | Pass | Samples | Mean | Median | p90 | Est | Δ vs est |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Refinement | organise | 1 | 85s | 85s | 85s | 90s | −6% |
| Refinement | prioritise | 1 | 58s | 58s | 58s | 60s | −3% |
| Refinement | fact-check | 12 | 132s | 125s | 168s | 120s | +10% |
| Refinement | requirements | 12 | 95s | 90s | 120s | 90s | +6% |
| Refinement | critique | 4 | 195s | 190s | 225s | 180s | +8% |
| Refinement | re-organise | 1 | 62s | 62s | 62s | 60s | +3% |
| Refinement | re-prioritise | 1 | 40s | 40s | 40s | 30s | +33% |
| Execution | — | 12 | 140s | 132s | 178s | 120s | +17% |

If any row's Δ is >25% the Review adds a flag line:
```
⚠ Cadence: fact-check mean 164s (+37% vs 120s estimate). Next plan should raise fact-check per-iteration to ~160s.
```

### Changes shipped

Populated from `git log --stat --format='%h %s' --grep='^forge: <slug>'` at completion. This is the authoritative "what changed" — not the plan's Files fields, which describe intent.

```
a1b2c3d forge: <slug> §1 <title>
  path/to/a.ts     | 12 ++--
  path/to/b.tsx    | 34 +++++++-
...
```

### Manual validation checklist

One box per section's `Manual validation` field, for the user to tick off locally. Forge does not mark these — the user does.

- [ ] §1 <title>: <Manual validation text verbatim>
- [ ] §2 <title>: <…>
- [ ] …

When all boxes are ticked the user records their actual validation time in frontmatter `actuals.manual_validation_minutes` (freeform; this is self-reported).
```

### The Summary block

Top-of-body section, sits between the title and `## Context`. Three sub-elements:

1. **Opening paragraph** — 1-2 sentences: what's shipping, what the user gets at the end.
2. **`**Outcome**:`** — one-line end-state description. What does the reader expect to see after merge?
3. **`**Notable**:`** — 3-5 bullets flagging surprising decisions, scope carve-outs, tradeoffs, or risks worth knowing before reading the full plan.

The Summary's purpose is **reader onboarding** — someone opening the plan cold (a teammate, your future self, a reviewer) should grasp what will ship in 30 seconds without scrolling through Sections. This is different from Context (*why* the change is happening) and Sections (*what* in granular detail). Context + Sections + Summary together: problem, intent, implementation roadmap, each at its own zoom level.

Summary is **generated once at end of Phase 1** (see `planning.md` step 5.5 — after section decomposition, before self-check, so the Outcome can reference real sections). Phase 2 refinement's fact-check and requirements passes **sweep** the Summary as a virtual "section 0" — stale claims get updated inline with a `> **summary-refresh:**` blockquote. Phase 3 Review appends a `## Summary (as shipped)` block directly below the original — never overwrites, preserving planned-intent next to actual-outcome side-by-side. See `planning.md` step 5.5, `refinement.md` pass sweeps, and `execution.md` Review mechanics.

Summary is **required** in the plan body — Phase 1's self-check (planning.md step 6) validates presence + all three sub-elements. Plans without a Summary block fail the self-check.

### The Requirements field

**Mandatory.** Every section must enumerate its concrete requirements as a bulleted list. Phase 2's `requirements` pass tightens this list; Phase 3 walks through each bullet before ticking `[x] initial`.

A section without a Requirements field is a Phase 1 bug — Phase 2 will fail the requirements pass and halt.

### The Verification field

**Mandatory.** Phase 1 picks a rung from the ladder in `references/verification-modes.md`: shell → file assertion → unit test → http/curl → integration test → browser (MCP) → simulator (MCP) → e2e → manual. The field contains the runnable thing at that rung — a shell command, a grep pattern, a test invocation, a curl+jq, an MCP action, or (for manual) the 5-field summary contract.

Phase 2's `requirements` pass validates the rung is viable in this environment (tests pass stably, MCPs are available, commands parse). A section whose Verification can't be validated halts refinement.

Phase 3 runs the Verification as-written, pastes the output into the `> **implementation:**` blockquote, and either ticks `[x] initial` (on pass) or `[!] failed` + `failure:` (on fail). For rung-9 manual, the loop logs `Manual verification required — deferred to Review checklist` and defers confirmation to the user.

### The Review passes field

Seven checkboxes in this exact order:
```
[ ] organise [ ] prioritise [ ] fact-check [ ] requirements [ ] critique [ ] re-organise [ ] re-prioritise
```

For non-`ui` sections, `[ ] critique` is auto-ticked as N/A by Phase 2 when it reaches the critique pass. For `ui` sections, critique is mandatory.

`organise`, `prioritise`, `re-organise`, and `re-prioritise` are **whole-plan** passes — they tick on every section in a single iteration. `fact-check`, `requirements`, and `critique` are **per-section** — one section ticks per iteration. See `refinement.md` → "Batching rules" for why.

No `review_passes_target` — the passes are fixed.

### Evidence blockquotes

Each completed pass appends a blockquote to the section body, between the Implementation checkboxes and the next section heading. Format:
```markdown
> **<pass>:** <summary>. <Details if needed, as sub-bullets.>
```

**Rule:** a ticked checkbox without a matching evidence blockquote is invalid. The skill's loop guards check for this and reject iterations that tick a box without leaving evidence.

### Section status emoji (in section heading)

| Emoji | State |
| --- | --- |
| 🔲 | Pending |
| 🔶 | Refinement in progress |
| 🔷 | Refinement complete, awaiting execution |
| 🔨 | Execution in progress |
| ✅ | Complete (initial + refined if applicable) |
| ⏸ | Gated, awaiting user |
| ❌ | Failed verification |

The skill updates the emoji in the section heading at each state transition.

### Section options

Optional fields a section may include:

- `gate: true` — force a manual pause before this section's execution.
- `optional: true` — section may be skipped if time is short. Phase 2 prioritise pass sets this.
- `failure: <text>` — populated by Phase 3 if verification fails.
- `force_critique: true` — run critique even on non-`ui` sections (rare).
