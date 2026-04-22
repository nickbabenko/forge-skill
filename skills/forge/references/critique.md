# /critique integration

## When it runs

During Phase 2 refinement, as the **fifth pass** — after organise, prioritise, fact-check, and requirements. Critique is **mandatory for every section tagged `ui`** and runs regardless of complexity or pass budget.

There is no "complexity gate" on critique — that was the old behaviour and it let UI-heavy plans ship without design review. Any `ui` section gets critiqued. Any non-`ui` section auto-ticks `[x] critique` as N/A when Phase 2 reaches this pass.

A section tagged `force_critique: true` gets critiqued regardless of its UI tag (rare — used when a backend/refactor section has meaningful UX implications).

## How it runs

Per `ui` section, one iteration of the refinement loop:

1. Build a critique prompt from the section content:
   ```
   The following section is part of a planned UI change. Critique the plan from a UX perspective: visual hierarchy, information architecture, accessibility, edge cases the plan doesn't address, design-system consistency. Be specific — reference what's in the Description and Requirements.

   Section: <title>
   Description: <description>
   Requirements:
   <requirements bullets>
   Files: <files>
   Verification: <verification>
   ```
2. Invoke: `Skill(skill: "critique", args: <prompt>)`.
3. Append the critique response as an evidence blockquote, formatted:
   ```markdown
   > **critique:** <1-line summary of the critique's headline>.
   > <Full critique body, preserving structure.>
   ```
4. Tick `[x] critique` on the section.
5. **Don't auto-edit the plan** based on the critique — that's a human call. The blockquote is advice the user sees during Phase 3 prep or at the `/forge continue` gate.

## What the critique should surface

The critique pass is not a rubber stamp. A useful critique names concrete issues:
- Visual hierarchy gaps (two competing focal points, missing empty states).
- Information-architecture confusion (label clarity, navigation affordances).
- Accessibility holes (contrast, keyboard paths, screen-reader labels, `prefers-reduced-motion`).
- Edge cases the plan doesn't address (error states, loading, overflow, long content, zero-state).
- Design-system drift (invented tokens, bespoke spacing, one-off colours).

A critique that just says "looks good" is a failed iteration — the skill should request a more substantive critique before moving on.

## Cadence

Fixed `/loop 1m`. The `/critique` invocation runs inside the iteration, so a critique call that takes ~180s simply makes the iteration ~180s long; the next iteration fires as soon as it ends. No manual cadence tuning.

## Don't

- **Don't skip critique on `ui` sections** — it's mandatory, not optional. If complexity or schedule pressure is the reason to skip, that's a flag the plan is too big and should be split, not that critique should be dropped.
- **Don't run `/critique` on `backend`/`infra` sections** — wrong tool. Unless explicitly tagged `force_critique: true`.
- **Don't fold the critique back into the Description automatically.** The plan stays authoritative; the critique is advice. The user acts on it (or not) before execution.
- **Don't re-critique a section** that already has a `> **critique:**` blockquote. Idempotency.
