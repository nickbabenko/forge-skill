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

## Sync cadence

The body is **overwritten** on each sync (edit-in-place). Comments are **append-only** and posted at pass boundaries — not per-tick, not per-file-edit. Trigger table:

| Trigger | Body resync? | Comment? | Text |
| --- | --- | --- | --- |
| Phase 1 end (issue created) | yes (first write) | yes | `Phase 1 complete — awaiting review. Plan: .forge/plans/<slug>/iteration-<N>.md (root, local-only).` |
| End of `whole-plan-pre` loop | yes | yes | `Refinement · organise + prioritise complete — <N> sections, estimate <delta>.` |
| End of `fact-check` pass (last section's box ticks) | yes | yes | `Refinement · fact-check complete — <N> sections, <drift-count> line-range drifts corrected, estimate <delta>.` |
| End of `requirements` pass | yes | yes | `Refinement · requirements complete — <N> sections, <added-count> new requirements surfaced, estimate <delta>.` |
| End of `critique` pass (ui sections only) | yes | yes | `Refinement · critique complete — <N> ui sections reviewed.` |
| End of `whole-plan-post` loop | yes | yes | `Refinement · re-organise + re-prioritise complete — <no-change | changes-list>.` |
| Per-section execution commit | yes | yes | `Execution · §<n> complete — <files>, commit <sha>.` |
| Review written (run complete) | yes | yes | `Run complete — <N>/<total> sections, <Xm> actual vs <Ym> estimate.` |

Comment budget for a 15-section plan with 0 ui: ~5 refinement comments + 15 execution comments + 2 phase boundaries = **~22 comments total**. Well within GitHub's 5000 req/hour rate limit.

Body resyncs during a single run: ~8 (once per pass boundary + once per execution section + Review). Each is a single `gh issue edit <N> --body-file -` call — cheap.

## Retry queue

When any sync call fails (gh error, network hiccup, permissions blip), the write is queued to `.forge/plans/<slug>/pending-sync.jsonl` — one JSON object per line.

### Format

Each line is a self-contained sync intent:

```json
{"type": "comment", "issue_number": 42, "body": "Execution · §3 complete — …", "attempts": 0, "last_error": null, "enqueued_at": "2026-04-22T10:15:00Z"}
{"type": "body", "issue_number": 42, "body": "<full rendered body>", "attempts": 1, "last_error": "HTTP 502: Bad Gateway", "enqueued_at": "2026-04-22T10:17:30Z"}
{"type": "create_issue", "payload": {"title": "forge: <slug> iter 1", "body": "...", "labels": ["forge", "area:auth"]}, "attempts": 0, "last_error": null, "enqueued_at": "2026-04-22T10:05:00Z"}
```

### Processing

At **each pass boundary** (before attempting the fresh sync for that boundary):

1. Read `pending-sync.jsonl` if it exists.
2. Process entries **oldest first**. For each entry:
   - Increment `attempts`.
   - Attempt the sync action (`gh issue comment`, `gh issue edit`, `gh issue create`).
   - On success: remove the entry from the file. Continue to next entry.
   - On failure: write `last_error`, leave in file, **stop draining** (preserve order — don't skip ahead).
3. After queue is fully drained (or a failure halts draining), attempt the fresh sync for the current pass boundary.
4. If fresh sync fails too: append it to the queue.

### Max attempts + overflow

If `attempts >= 5`, move the entry to `.forge/plans/<slug>/pending-sync.jsonl.failed` (appended) and surface a one-line warning:

```
[forge] Mirror sync for <slug> failed after 5 attempts: <last_error>. See .forge/plans/<slug>/pending-sync.jsonl.failed.
```

The user can manually inspect the `.failed` file, fix the underlying issue (e.g. re-auth `gh`), and `mv` the lines back into `pending-sync.jsonl` to re-queue them.

No exponential backoff — pass boundaries are already spaced out naturally (refinement passes run for ~60-180s each), so retries happen at human-scale intervals. Adding exponential logic would over-engineer for a low-failure-rate happy path.

### Worked example

12-section plan, fact-check pass runs, §7's fact-check commit fires a body resync + per-section comment, but `gh` is temporarily failing:

**At §7 fact-check boundary:**
```
pending-sync.jsonl is empty before this boundary.
Attempt body resync → fails (HTTP 502). Queued.
Attempt per-section comment → also fails. Queued.

pending-sync.jsonl now:
{"type":"body","issue_number":42,"body":"...","attempts":1,"last_error":"HTTP 502"}
{"type":"comment","issue_number":42,"body":"Refinement · fact-check §7 ...","attempts":1,"last_error":"HTTP 502"}
```

**At §8 fact-check boundary:**
```
Drain queue:
  Entry 1 (body): attempts=2, attempt sync → succeeds. Remove.
  Entry 2 (comment): attempts=2, attempt sync → succeeds. Remove.
Queue now empty.
Attempt fresh §8 body resync → succeeds. Attempt fresh §8 comment → succeeds.

pending-sync.jsonl: empty.
```

**If retries keep failing through attempts 2-5:**
Entry's 5th attempt at §11 fact-check boundary fails. Moved to `.failed`:
```
.forge/plans/<slug>/pending-sync.jsonl.failed appends:
{"type":"body","issue_number":42,"body":"...","attempts":5,"last_error":"HTTP 502","enqueued_at":"..."}
```
Warning surfaced to stdout. Remainder of run continues to queue → `.failed` on persistent failure, never blocks the loop.

## Failure modes

Full pathway failure reference. Single-failure cases (§ Issue creation covered in its subsection above); this section covers ongoing-sync failures during refinement + execution.

| Failure | Detection | Response |
| --- | --- | --- |
| `gh` unauthed / not installed | Any `gh` call returns non-zero with "not authenticated" or "command not found" | Log `[forge] gh unavailable; mirror silent for remainder of run`, set in-memory flag to skip further gh calls (don't thrash), continue all subsequent phases as if `plan_storage: none`. Don't modify config file. |
| Transient network error (502/503/504) | `gh` returns 5xx | Queue to `pending-sync.jsonl`. Next pass boundary retries. |
| Rate limit (403 with `X-RateLimit-Remaining: 0`) | `gh` output parseable | Queue. Log the reset timestamp. Next boundary retries — usually enough time has elapsed. |
| Permissions denied (403 without rate-limit header) | `gh` returns 403 | Queue. User likely lost repo access mid-run. Surface warning at next boundary. |
| Issue deleted mid-run | `gh api repos/:owner/:repo/issues/<N>` returns 404 when attempting sync | Halt mirror (don't try to recreate — that would fragment discovery). Write `issue_number=null, issue_url=null` in frontmatter. Log warning. Continue plan locally as if `plan_storage: none`. User can manually recreate + edit frontmatter to re-attach. |
| Label referenced in labels.areas no longer exists on repo | `gh issue edit` fails with 422 | Retry once after creating the label via `gh label create`. If creation fails (no admin perms): drop the unknown label, retry. Log which labels were dropped. |
| Body exceeds GitHub 65k char limit | Detect via local body render size before the `gh` call | Truncate the Sections list at the 60k mark with a trailing `… (truncated — see local plan)` note. Never fails silently — surface warning. |

## PR body snippet

When Phase 3 writes the `## Review` block at completion, it appends a `## PR body snippet` subsection **to the local plan only** (never mirrored — would duplicate the issue body). The snippet is a copy-pasteable markdown template for `gh pr create --body`.

### Template

What Phase 3 appends to the Review block as a subsection (h3, since Review itself is h2):

````markdown
### PR body snippet

Copy this into your PR body:

```markdown
Forge plan: #<issue_number>

Shipped:
- §1 <title> — <files shipped>
- §2 <title> — <files shipped>
- …

Manual validation pending:
- [ ] §1 <title>: <manual validation text verbatim>
- [ ] §2 <title>: <…>
- …

<optional if overlap_report non-null>
Related plans: <issue-link list from overlap_report>
```
````

### Fallback when mirror is off

If `plan_storage: none` for the run, the snippet still appears in the Review but opens with `Forge plan: <local only — no issue mirror>` instead of the issue link. The user can still copy-paste the section list + manual validation checklist into a PR body.

### Why it's local-only

The snippet duplicates content already on the issue (section completion, manual validation). Mirroring it would add noise to the issue. It lives in the plan's Review instead because Review is where the user goes to find "what do I do next after all sections ticked".

