# forge

A Claude Code skill that runs the full plan-and-ship lifecycle end to end: brief → researched plan → multi-pass refinement → section-by-section execution → optional iteration on feedback.

`forge` codifies a workflow that otherwise gets reinvented every time:

- **One predictable artifact** — `.forge/plans/<slug>/iteration-<N>.md` (inside a dedicated worktree) with frontmatter progress tracking.
- **Isolated by default** — every run happens on its own worktree + `forge/<slug>` branch cut from your default branch, so plans, refinement, and execution commits all land on an isolated branch until you merge.
- **Sections sized for one loop iteration** — each section ≤5 min of execution work; a single `/loop` iteration completes it.
- **Autonomous loop driver** — you invoke `/forge` once; it runs plan → refine → execute via the `/loop` skill, pausing only at gates worth your attention.
- **Calibrated estimates** — `loops × in-turn work`, not abstract effort. Revised at every refinement pass boundary as scope firms up.
- **Hardened refinement** — four mandatory passes (organise, prioritise, fact-check, requirements) + critique on every UI section. No knobs to skip them.

## Install

Forge is distributed as a Claude Code plugin. Inside Claude Code:

```
/plugin marketplace add nickbabenko/forge-skill
/plugin install forge@forge
```

`/forge` will appear in the available skills. To update later, `/plugin update forge@forge`.

## Usage

```
/forge "add a tab bar to the bottom navigation, supporting up to 5 items with icons + labels"
```

### Modes

| Invocation | Behaviour |
| --- | --- |
| `/forge "<brief>"` | Start a new plan. Creates a git worktree on `forge/<slug>` cut from your default branch, then runs intake → planning inside it → pauses for your review. |
| `/forge "<brief>" --in-place` | As above but skip the worktree — run the whole lifecycle at the root on whatever branch is currently checked out. |
| `/forge continue` | Resume after the review gate (or after a failure/pause). Runs refinement → execution, inside the worktree. |
| `/forge iterate "<feedback>"` | Create `iteration-<N+1>.md` scoped to the feedback delta on a completed plan. Re-enters the same worktree on `forge/<slug>` and re-runs phases 1–3. |
| `/forge status` | Print the active plan's frontmatter + section progress. |
| `/forge pause` | Halt the active loop. Resume with `/forge continue`. |

## The workflow

```
┌──────────┐   ┌─────────┐   ┌────────────┐   ┌─────────────┐   ┌───────────┐
│ 0 Intake │ → │ 1 Plan  │ → │ GATE       │ → │ 2 Refine    │ → │ 3 Execute │ → complete
│ (seconds)│   │ (~30–90 │   │ (human     │   │ (4 passes + │   │ (1 sec-   │
│          │   │  min)   │   │  review)   │   │  critique)  │   │  tion/    │
└──────────┘   └─────────┘   └────────────┘   └─────────────┘   │  loop)    │
                                                                 └───────────┘
                                                                       │
                                                       /forge iterate  ▼
                                                       ┌────────────────────┐
                                                       │ 4 Iteration (N+1)  │
                                                       └────────────────────┘
```

### Phase 0 — Intake (seconds)

- Turns your brief into a kebab-case slug.
- Creates `.forge/plans/<slug>/iteration-<N>.md` with frontmatter only.
- Detects signals (ui, backend, infra, refactor, bugfix) and complexity (low/normal/high).

### Phase 1 — Planning (~30–90 min)

- Spawns 1–3 Explore agents in parallel on the detected signals.
- Synthesises findings into the plan body (Context, Research notes, Sections).
- Decomposes into sections sized for one loop iteration each; every section has Files, Description, **Requirements**, Verification, Tags.
- Computes upfront time estimate (see [Estimates](#estimates)).
- **Sets `status: awaiting_review` and pauses.** This is the only mandatory human gate — read the plan, edit it, give feedback.

### Phase 2 — Refinement (5 mandatory passes)

`/forge continue` starts the refinement loop, which sweeps section-by-section across five passes. **Every pass is mandatory** — there is no knob to skip any of them. Skipping passes was the failure mode the skill was hardened against.

| Pass | What it does | Evidence requirement |
| --- | --- | --- |
| **organise** | Re-order for dependency flow, group, split, merge. | Blockquote naming changes or explicitly confirming none needed. |
| **prioritise** | Confirm each section is necessary; mark optional. | Blockquote citing the gap/requirement each section maps to. |
| **fact-check** | **Re-read every named source file** and verify line numbers, symbol names, deletions against current code. | Blockquote showing what was checked; inline plan updates on drift. |
| **requirements** | Enumerate each section's concrete requirements; confirm Files + Verification cover them all. | Blockquote with bullet-by-bullet requirements list. |
| **critique** (UI only) | Invoke `/critique` on every `ui`-tagged section. Mandatory, not complexity-gated. | Full critique appended as an evidence blockquote. |

**Contract per loop iteration:** exactly one `(section, pass)` pair. Read the plan fresh from disk, do the actual work (not desk-check), append an evidence blockquote, tick the checkbox, commit, `ScheduleWakeup`. An iteration that ticks a box without leaving a substantive evidence blockquote is a contract violation.

### Phase 3 — Execution (one section per loop iteration)

- Reads plan fresh; finds next section with `[ ] initial` unticked and no unmet dependencies.
- Implements the section — reads Files, makes changes.
- **Walks the Requirements checklist** — traces every bullet from the Phase 2 `> **requirements:**` blockquote to evidence in the edited code. Not "probably satisfies" — actually read and confirm.
- Runs the Verification step.
- Appends `> **implementation:** <outcome>` blockquote with file:line summary, requirements walkthrough (✓/✗), and verification output.
- Commits with `git add <specific files>` (not `-A`; see Commit hygiene below).
- `ScheduleWakeup` for the next section, or exit if all done.

If any requirement fails or verification errors: ticks `[!] failed`, writes a `failure:` field, halts the loop. Resume with `/forge continue` after fixing.

**Optional refine-output sweep** — if `refine_passes_target > 0`, a second pass revisits each completed section for polish (dead code, edge cases, a11y holes on UI). No scope creep; that's iteration material.

### Phase 4 — Iteration (feedback-driven)

```
/forge iterate "the tab bar should collapse to icons-only below 480px"
```

- Creates `iteration-<N+1>.md`, copies forward `# Research notes` from iteration N (still useful).
- Runs a **scoped** Phase 1 — only researches what the feedback implies.
- Re-runs phases 1–3 on the new iteration file.
- Prior iteration files are immutable history — don't modify them.

## The plan file

Everything forge does is mediated by `.forge/plans/<slug>/iteration-<N>.md`. Read this file to see exactly where a plan is in its lifecycle. Schema summary:

```yaml
---
slug: tab-bar-navigation
brief: |
  Add a tab bar to the bottom navigation, supporting up to 5 items
  with icons and labels.
iteration: 1
status: planning | awaiting_review | refining | refining_complete |
        executing | refining_output | complete | paused | failed
complexity: normal
signals: [ui, backend]
refine_passes_target: 1
total_sections: 12
sections_complete: 0
estimated_minutes: { planning: 47, refinement: 118, execution: 60, total: 225 }
estimate_history:
  - phase: planning
    at: 2026-04-15T10:30:00Z
    total: 225
    delta: null
    reason: initial
actuals: { planning_minutes: null, refinement_minutes: null, execution_minutes: null }
---
```

Each section carries:

```markdown
### 1. Remove handlePublish from TemplatePage — 3 min — 🔲
- **Files**: `apps/admin/src/components/TemplatePage.tsx`
- **Description**: Remove the Publish button and its handler; keep Preview.
- **Requirements**:
  - remove `handlePublish` function
  - remove `publishDraft` import
  - keep `Preview` button intact
  - add `View in draft` link in same header slot
- **Verification**: dev server; /pages/<any-page> header shows no Publish, shows Preview + View-in-draft.
- **Tags**: ui
- **Review passes**: [ ] organise [ ] prioritise [ ] fact-check [ ] requirements [ ] critique
- **Implementation**: [ ] initial [ ] refined

> **organise:** Section placement confirmed — no deps, no reorder.
> **fact-check:** Re-read TemplatePage.tsx — handlePublish now at lines 88–104 (plan said 82–98), updated inline. publishDraft imported at line 12, confirmed.
> **requirements:** 4 concrete requirements; Files covers all; Verification exercises header state + draft link behaviour.
> **critique:** [full /critique output]
> **implementation:** Edited TemplatePage.tsx:88–104 — handlePublish removed, import dropped, View-in-draft link added. Requirements: ✓ handlePublish / ✓ import / ✓ Preview / ✓ draft link. Verification: dev server, /pages/home header correct.
```

Full schema: `skills/forge/references/plan-schema.md`.

## Estimates

Forge estimates time as **`loops × (inter-iteration gap + in-turn work)`**, not abstract effort. The gap defaults to the runtime floor (60s); in-turn work varies by pass.

### Initial estimate (end of Phase 1)

- **Planning**: ~30/47/65 min for 1/2/3 Explore agents (+50% if `complexity: high`).
- **Refinement**: `sections × (90 + 90 + 180 + 150)s` for the 4 core passes, plus `ui_sections × 240s` for critique.
- **Execution**: `sections × 180s` (or ±adjustments per-section), plus `sections × 120s` if `refine_passes_target > 0`.

Example (12 sections, 4 UI-tagged, 1 refine pass): planning ~47 min + refinement ~118 min + execution ~60 min ≈ **~225 min**.

### Revisions during elaboration

The Phase 1 estimate is a starting point. Refinement is where scope firms up — sections get split, marked optional, or grow Files lists. So forge **recomputes at every refinement pass boundary** and appends to `estimate_history` with a one-line `reason`:

```yaml
estimate_history:
  - phase: planning
    total: 203
    delta: null
    reason: initial
  - phase: refinement.organise
    total: 218
    delta: +15
    reason: split §4 into §4a/§4b (was >5min exec target)
  - phase: refinement.fact-check
    total: 205
    delta: -13
    reason: §2 files list shrunk; dropped critique on §7 (no longer ui)
```

Delta >25% at a boundary surfaces a warning in the next status print — but never auto-pauses. `/forge pause` is always your lever.

During execution, a lighter **drift check** runs every 3 completed sections: if actual pace is >30% over estimate, an `execution.drift` entry is appended and surfaced.

Full methodology: `skills/forge/references/estimation.md`.

## Loop cadence

Forge drives `/loop` in dynamic mode and picks each `ScheduleWakeup` delay based on what's pending, not on a fixed schedule:

1. If the next iteration is blocked on something external (a build, a deploy, a slow agent) → schedule for at least as long as that thing will take. ~1200s if unsure.
2. Else (pure plan/source/edit/commit work) → **runtime floor (60s)**. Fire back-to-back.
3. Never 300–1100s — worst-of-both: pays the cache miss without amortising it.

The loop is a **focus mechanism** — one narrow unit of work per iteration — not a wall-clock pacer. Padding the gap doesn't make the in-turn work smarter, just delays completion.

## Commit hygiene

Forge makes many small commits during a run. To keep the audit trail clean:

- **Stage only files the section touched.** `git add <specific files>`, not `git add -A`.
- If `git status` at the start of an iteration shows pre-staged files that don't belong, the loop pauses and warns — it will not silently bundle them into a section commit.
- Refinement commits touch the plan file only (`.forge/plans/<slug>/`). Execution commits touch the plan + the section's source files.
- Estimate-revision commits at pass boundaries are separate from section commits, with message `forge: estimate revised after <pass> for <slug>`.
- Forge never `git push`es — local commits only. You push when you're satisfied.

## Anti-patterns forge guards against

These are the failure modes observed in prior ad-hoc runs. Each is explicitly prevented:

1. **Rushed refinement** — skipping fact-check or requirements because "the plan looks fine." Fixed: 4 passes mandatory, no knob.
2. **Batched iterations** — ticking many boxes in one turn. Looks efficient, skips the work. Fixed: one `(section, pass)` per iteration; anti-batch guard rejects second ticks.
3. **Empty tick-marks** — ticking a checkbox without doing the work. Fixed: every tick requires a substantive evidence blockquote; a tick without evidence is a contract violation.
4. **Verification-only execution** — running the Verification command but not confirming every Description claim. Fixed: Requirements walkthrough is mandatory before `[x] initial`.
5. **Missing critique on UI plans** — critique gated behind high complexity. Fixed: mandatory for every `ui` section, regardless of complexity.
6. **Dirty-tree commits** — `git add -A` on a pre-dirty working tree bundling unrelated files. Fixed: stage specific files; pause + warn if pre-staged files exist.
7. **Stale estimates** — estimating once at Phase 1 and never touching it. Fixed: recompute at every refinement pass boundary; drift check during execution.
8. **Stretched loops** — padding `ScheduleWakeup` delays on the theory that "the work needs time." Fixed: default to runtime floor; only extend when there's a concrete external wait.

## Plan files in your repo

Plan files live at `.forge/plans/<slug>/iteration-<N>.md` at your repo's root — **single location regardless of mode**. `.forge/` is always-gitignored (forge's intake writes it to the root `.gitignore` on first run), so plans are local scratch state rather than a committed artefact. The worktree at `.claude/worktrees/<slug>/` (default) is for code-change commits only; the plan itself stays at root, and `cd`'ing between the two is what forge does internally — you don't need to think about it.

The "merge `forge/<slug>` branch" step gives you just the source-file changes. If you want to share the plan artifact with teammates, see **GitHub issue mirroring** below — forge can mirror the plan body + per-pass-boundary comments to a GitHub issue. Otherwise, the plan lives in your local filesystem.

To commit plan files anyway (e.g. you're the sole user and want them in git), remove the `.forge/` line from your root `.gitignore` after intake writes it, then `git add .forge/plans/<slug>/iteration-N.md` manually on whichever branch you choose. Forge itself never commits the plan.

## GitHub issue mirroring

Optional. Enable by creating `.forge/config.json`:

```json
{
  "plan_storage": "github-issue",
  "issue": {
    "labels": {
      "base": ["forge"],
      "areas": ["auth", "checkout", "ui", "admin", "infra"]
    },
    "area_inference": {
      "auth": ["src/auth/**"],
      "checkout": ["src/checkout/**"],
      "ui": ["apps/web/src/components/**", "packages/ui/**"]
    },
    "assign_author": true,
    "ignore_overlap_paths": ["package.json", "pnpm-lock.yaml"]
  }
}
```

With the config present, forge creates a GitHub issue at the end of Phase 1 (requires `gh` authed) and mirrors the plan to it throughout the run:

- **Body** is re-rendered (edit-in-place) at each pass boundary — reflects the plan's current state, with section checkboxes tracking completion.
- **Comments** append a short summary at each pass boundary: `Phase 1 complete · Refinement · organise+prioritise complete · … · Run complete — X/Y sections, actual vs est`.
- **Labels** — a base `forge` label plus `area:*` labels inferred from the Files list against the allowlist (filters out unknown areas silently; falls back to first-top-level-dir when `area_inference` is empty).
- **Failure handling** — if `gh` ever fails (unauthed, network hiccup, rate limit), forge queues the write to `.forge/plans/<slug>/pending-sync.jsonl` and retries at the next pass boundary. Never blocks a run.

The issue body includes a `<!-- forge:state:v1 slug=... iteration=... -->` HTML marker so forge can re-read its own state on re-sync — and so teammates running forge can discover your plan (see Cross-plan discovery below).

Full reference: `skills/forge/references/issue-mirror.md`.

## Cross-plan discovery

When mirroring is enabled, forge queries open `forge`-labelled issues at the end of Phase 1 — before the `awaiting_review` gate — and reports overlap with other teammates' in-flight plans. Two kinds:

- **File conflicts** (strong signal): Files paths in common (minus `ignore_overlap_paths`). Written as `## Overlap report` → `### Conflicts (shared files)` in your plan body.
- **Area adjacencies** (weak signal): two or more shared `area:*` labels but no file overlap. Written as `### Adjacent work (shared areas)`.

The report lands both in your local plan body (so you see it at the review gate) and as a comment on your new issue (so teammates reading their own forge issues get the notification). If you don't see anything useful at the gate, it's `No open forge plans overlap with this one.` — one line, done.

Discovery depends on everyone on the team using forge consistently + the area allowlist being shared across plans. Patchy adoption = noisy reports; surface but don't auto-pause. See `skills/forge/references/cross-plan-discovery.md` for the full algorithm.

## Plugin structure

```
.claude-plugin/
├── plugin.json                 # Plugin manifest
└── marketplace.json            # Marketplace entry (for /plugin marketplace add)
skills/forge/
├── SKILL.md                    # Entrypoint, modes, phase routing, cadence rules
└── references/
    ├── intake.md               # Phase 0 — brief → slug → skeleton
    ├── planning.md             # Phase 1 — research + section breakdown + self-check
    ├── refinement.md           # Phase 2 — 5 passes, evidence contract, anti-batch
    ├── execution.md            # Phase 3 — requirements walkthrough, commit hygiene
    ├── iteration.md            # Phase 4 — scoped re-iteration
    ├── estimation.md           # Formulas + revisions during elaboration + drift check
    ├── plan-schema.md          # Plan markdown schema, evidence blockquote format
    ├── issue-mirror.md         # Optional GitHub issue mirroring (config, sync cadence, retry queue)
    ├── cross-plan-discovery.md # Overlap algorithm for multi-user coordination
    └── critique.md             # Mandatory /critique on ui sections
```

## Tips

- **Small briefs produce good plans.** A few focused lines beat a paragraph of ambiguity. If you're torn between scope A and scope B, pick one — use `/forge iterate` after to add the other.
- **Review the plan before `/forge continue`.** It's cheap to edit the plan file directly; it's expensive to undo execution.
- **Use `/forge status`** if you've been away — prints current status, current pass, completed sections, latest `estimate_history` entry.
- **`/forge pause` at any time.** The loop is interruptible.
- **`/forge iterate` for follow-ups, not `/forge` for a new plan** when the follow-up would touch the same files — it reuses research.

## License

MIT. See LICENSE.
