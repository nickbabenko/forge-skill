# GitHub issue mirror

Optional. Mirrors a forge plan to a GitHub issue so the artifact is visible, shareable, and discoverable across teammates. Gated entirely by `.forge/config.json` — absence = local-only (current behaviour, unchanged).

Phase 1 creates the issue, every pass boundary re-syncs the body and appends a comment, Phase 3 Review adds a copy-pasteable PR snippet. On any `gh` failure, writes queue to `.forge/plans/<slug>/pending-sync.jsonl` and retry at the next boundary — a mirror failure never blocks a forge run.

## Config

Lives at `.forge/config.json` at the root repo. All fields optional — defaults are shown.

```json
{
  "plan_storage": "github-issue",
  "issue": {
    "labels": {
      "base": ["forge"],
      "areas": ["auth", "checkout", "ui", "admin", "infra", "platform"]
    },
    "area_inference": {
      "auth": ["src/auth/**", "middleware/auth*"],
      "checkout": ["src/checkout/**", "apps/store/**"],
      "ui": ["apps/web/src/components/**", "packages/ui/**"],
      "admin": ["apps/admin/**"],
      "infra": [".github/workflows/**", "terraform/**", "docker/**"]
    },
    "assign_author": true,
    "ignore_overlap_paths": [
      "package.json",
      "package-lock.json",
      "pnpm-lock.yaml",
      ".forge/config.json",
      "README.md"
    ]
  }
}
```

### Field reference

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `plan_storage` | `"none" \| "github-issue"` | `"none"` | Whether to mirror to a GitHub issue. `none` = local-only (legacy/default). |
| `issue.labels.base` | `string[]` | `["forge"]` | Labels applied to every mirror issue. Used by cross-plan discovery to find other open plans. |
| `issue.labels.areas` | `string[]` | `[]` | Allowlist of valid area names. Free-form areas are rejected — this is what makes cross-plan discovery meaningful across teammates. |
| `issue.area_inference` | `{area: string[]}` | `{}` | Glob-to-area map. For each Files path, any area whose glob matches contributes its label. Areas not in `labels.areas` are dropped (allowlist filter). |
| `issue.assign_author` | `boolean` | `true` | If true, assign the issue to the current `gh` user (`gh api user`). |
| `issue.ignore_overlap_paths` | `string[]` | `[]` | Globs excluded from cross-plan file-overlap detection. Covers universally-touched files that would false-positive every plan. |

### Area label derivation

Walked in Phase 1 after sections are decomposed (see `planning.md` step 6.5):

1. Collect every path from every section's Files list into a flat set.
2. For each path, check `issue.area_inference`: if any glob matches, emit that area.
3. Filter the emitted set through `issue.labels.areas` (the allowlist). Unknown areas → drop silently with a log line.
4. Fallback when `area_inference` is empty: use the first top-level directory of each Files path as the area candidate, then apply the allowlist filter.
5. Result is the `area_labels` frontmatter field — prefixed with `area:` when applied as GitHub labels.

Example: Files `[src/auth/middleware.ts, apps/admin/dashboard.tsx]` with the config above → areas `{auth, admin}` → labels `forge`, `area:auth`, `area:admin`.

## Issue creation

Fires at the end of Phase 1 (see `planning.md` step 6.75), after self-check and area label derivation, before the awaiting_review commit.

```bash
gh issue create \
  --title "forge: <slug> iter <N>" \
  --body "<rendered body per §Body layout>" \
  --label forge \
  --label "area:<area1>" --label "area:<area2>" \
  --assignee "@me"   # only if issue.assign_author true
```

On success: capture the issue number and URL from `gh` output, write to frontmatter:

```yaml
issue_number: 42
issue_url: https://github.com/owner/repo/issues/42
mirror_sync_state:
  last_body_sync_at: <iso timestamp>
  last_comment_sync_at: null          # first comment fires immediately after
  pending_sync_count: 0
```

Then post the first comment: "Phase 1 complete — awaiting review. Plan: `.forge/plans/<slug>/iteration-<N>.md` (root, local-only)."

### Failure handling

- **`gh` not installed / not in PATH**: log a single warning `[forge] gh CLI not available; plan_storage falls back to none for this run`, set effective plan_storage=none for the run (don't modify the config file), continue.
- **`gh auth status` returns not authed**: same fallback.
- **No GitHub remote**: `gh repo view` fails — same fallback.
- **Issue creation API call errors (permissions, rate limit)**: log the error, queue a `{type: "create_issue", payload: {...}}` entry to `.forge/plans/<slug>/pending-sync.jsonl` (see `§ Retry queue` below), effective plan_storage=none for the remainder of this run (frontmatter stays at defaults so subsequent phases are no-ops). User can retry manually later.
- **Label doesn't exist in repo** (e.g. `area:auth` not a registered label): `gh issue create` will fail with 422. Retry once after creating the label via `gh label create`. If creation fails (no admin perms): drop the unknown area labels and retry the issue creation with just `forge` + whichever `area:*` labels exist.

## Body layout

The issue body is a full mirror of the plan's current state — overwritten on each sync (edit-in-place, not appended-to). GitHub preserves edit history under the "edited" link, so no information is lost. Comments carry the pass-by-pass append-only history.

```markdown
## Summary

<mirror of the plan's ## Summary block — 1-2 sentence opener + **Outcome** + **Notable**>

## Status

<status> · <sections_complete>/<total_sections> complete · iteration <N>

## Brief

<plan's brief: block verbatim>

## Estimate

Planning <Pm> · Refinement <Rm> · Execution <Em> · Manual validation <Mm> · **Total <Tm>**

<If estimate_history has boundary entries, add:>
Revised: <last entry's reason>

## Overlap report

<mirror of ## Overlap report if present; else omit the section>

## Sections

- [x] §1 <title> — <est>m — initial ✓ (<commit-sha>)
- [ ] §2 <title> — <est>m
- ...

## Review

<mirror of ## Review once Phase 3 completes; omit until then>

<!-- forge:state:v1 slug=<slug> iteration=<N> sections=<total> synced_at=<iso> -->
```

### State comment

The trailing HTML comment is **machine-parseable** — forge reads it on re-sync to verify the issue hasn't been manually renamed or re-slugged, and `cross-plan-discovery.md` uses it to extract the slug/iteration from candidate issues without parsing the markdown body.

Regex for extraction: `<!-- forge:state:v1 slug=(\S+) iteration=(\d+) sections=(\d+) synced_at=(\S+) -->`

If the state comment is missing or malformed on re-read (someone edited the issue and broke it), forge logs a warning and regenerates from the plan file — local plan is source of truth.

### What the Summary mirror looks like

The plan's top-of-file `## Summary` block (added by §16 Summary feature) becomes the issue body's opening section. For plans without a Summary block, forge omits the `## Summary` section from the issue body rather than writing a placeholder — the block is optional at the plan level and mirror behaviour follows.
