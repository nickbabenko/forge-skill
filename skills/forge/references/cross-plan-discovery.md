# Cross-plan discovery

Multi-user coordination surface for forge plans. Before the awaiting_review gate at the end of Phase 1, forge queries open `forge`-labelled issues on GitHub and reports two kinds of overlap against the candidate plan:

- **File conflicts** (strong signal): any Files path in common with another open forge issue's plan. Surfaces as a warning — the candidate plan will touch the same file as another in-flight plan.
- **Area adjacencies** (weak signal): two or more shared `area:*` labels. Surfaces as "may want to sync with X" — not a blocker, but worth a Slack ping before diving in.

The report lands in two places: as a `## Overlap report` section in the local plan body (so the user sees it at the review gate) and as a comment on the new forge issue itself (so other users reading their own forge issues see the incoming overlap).

Requires `.forge/config.json` with `plan_storage: github-issue`. No-op otherwise.

## Query

One API call, one search, one result set. Run from the root cwd.

```bash
gh issue list \
  --label forge \
  --state open \
  --json number,title,body,labels,assignees,author \
  --limit 100
```

The 100-issue limit is generous — most repos won't have anywhere near that many open forge plans. Pagination unnecessary at this scale. If the repo legitimately has >100 open forge plans, we have a bigger organisational problem than overlap reporting can solve.

The JSON fields used:
- `number` — for the output report ("#42").
- `title` — for the output report (shows the other plan's slug).
- `body` — parsed to extract Files list + state comment.
- `labels` — parsed to extract `area:*` labels.
- `assignees` / `author` — for the output report ("by @alice").

## Algorithm

For each candidate issue from the query result:

### Step 1 — parse state from body

Locate the HTML state comment appended to every forge-mirrored issue body (see `issue-mirror.md` → Body layout). Extract via regex:

```
<!-- forge:state:v1 slug=(\S+) iteration=(\d+) sections=(\d+) synced_at=(\S+) -->
```

If the comment is missing or malformed: **skip this issue** (not a genuine forge mirror, or the user manually broke the state comment). Log a single warning listing which issue numbers were skipped.

### Step 2 — extract Files list from body

From the `## Sections` block in the body, collect every Files path mentioned across all sections. Uses the rendered body (not the local plan of that other issue — forge only has API access, not filesystem access to other users' plans).

Parse `- [x] §N <title> — <est>m — initial ✓ (<sha>)` / `- [ ] §N <title> — <est>m` row format. Within each section's description (nested bullets), Files paths are identifiable by their `\`path/\`` backtick wrapping. Collect them into a set.

Fallback if body parsing fails (malformed section list): **skip this issue** with a warning.

### Step 3 — extract area labels

From the issue's `labels` field, take every label starting with `area:` and strip the prefix. Collect into a set.

### Step 4 — compute overlaps

Given the candidate plan's Files set `C_files` and area labels set `C_areas`, and an open issue's extracted `O_files` and `O_areas`:

- **File overlap** = `(C_files ∩ O_files) - ignore_overlap_paths_globs`
  - `ignore_overlap_paths` from `.forge/config.json` — globs like `package.json`, `pnpm-lock.yaml`. Applied after intersection to remove universal-touch files.
- **Area overlap** = `C_areas ∩ O_areas`

### Step 5 — classify

| Condition | Classification |
| --- | --- |
| `\|file_overlap\| > 0` | **Conflict** — report as such. File conflicts imply both plans will edit the same line/function/file, creating merge friction. |
| `\|file_overlap\| == 0 AND \|area_overlap\| >= 2` | **Adjacent** — shared problem space but disjoint files. Worth coordinating; usually not a merge issue. |
| Both 0, OR only 1 shared area | **Ignore** — no signal worth surfacing. |

One overlap is too noisy to report (single shared area label happens often and rarely indicates real coordination need); two is the threshold where it's usually meaningful.

### Step 6 — render report

Build the `## Overlap report` section. Order: Conflicts first (stronger signal), then Adjacent.

## Output format

### When overlaps exist

```markdown
## Overlap report

### Conflicts (shared files)

- **#42** "Tab bar navigation" by @alice — overlapping files:
  - `apps/web/src/components/Header.tsx`
  - `packages/ui/Button.tsx`
- **#47** "Empty-state redesign" by @bob — overlapping files:
  - `apps/web/src/components/Header.tsx`

### Adjacent work (shared areas)

- **#38** "Checkout refactor" by @bob — shared areas: `checkout`, `ui`
- **#51** "Design tokens migration" by @carol — shared areas: `ui`, `platform`
```

Each issue linked by number — GitHub auto-links `#N` in issue bodies and comments.

### When no overlaps

```markdown
## Overlap report

No open forge plans overlap with this one.
```

Single-line form — don't write stub Conflicts/Adjacent subsections that are empty.

## Frontmatter summary

After rendering the body report, write a terse summary to `overlap_report` in the plan's frontmatter:

- `"clean"` — no overlaps found.
- `"<N> conflicts, <M> adjacencies"` — at least one of each category non-zero.
- `"<N> conflicts"` — only conflicts.
- `"<M> adjacencies"` — only adjacencies.

Consumers of the summary: `/forge status` prints the summary alongside other frontmatter. Doesn't try to re-render the full body report — that's in the plan body.

## Failure handling

The cross-plan query is explicitly non-blocking. If anything fails, write a stub overlap report and continue:

```markdown
## Overlap report

Overlap check unavailable: `<error message>`. Proceed at your own risk — manually check for concurrent forge plans with `gh issue list --label forge --state open`.
```

Failure modes:
- **`gh` unavailable**: can't query. Stub the report, log warning, continue. Same detection + fallback as issue-mirror's gh-unavailable path.
- **API rate limit**: 403 with rate-limit headers. Stub + log. Next run may succeed.
- **No issues have state comments**: query returns results but none are forge-mirrored (other users might have `forge`-label on their own unrelated issues). Treat as empty — stub report with "No forge-mirrored plans found."
- **Parse errors on a subset**: skip the malformed subset, report on the rest. Surface count of skipped issues in a note under the report.

`overlap_report` frontmatter in failure cases: `null` (explicit — not "clean", which would imply we checked and found nothing).

## When it runs

Called from `planning.md` step 6.9 — between issue creation (step 6.75) and the awaiting_review commit (step 8). The ordering matters: the issue must exist first (so the report can be mirrored as a comment on it), but the awaiting_review gate must come after (so the user sees the report when reviewing).

Mirror behaviour: when `plan_storage: github-issue`, forge posts the rendered report as the **second comment** on the new issue (after Phase 1's first "awaiting review" comment). Subscribers/assignees of other forge issues will see the incoming overlap in their notifications.

No-op when `plan_storage: none` — the whole section is skipped, no `## Overlap report` body section added, `overlap_report: null`.
