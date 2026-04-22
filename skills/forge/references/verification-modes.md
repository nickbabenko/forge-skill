# Verification modes

How Phase 1 picks a section's Verification step, what the execution loop runs, and when verification legitimately falls back to the user.

## Why this exists

"Run the Verification step" is empty guidance if Phase 1 doesn't have a shared vocabulary for what counts. Two failure modes without this doc:

- **Un-runnable verifications.** Phase 1 writes "open /pages and check it works" for a section the AI can't actually open (no browser MCP). Phase 3 falls back to reading code and calls it done.
- **Handwaved manuals.** Phase 1 flags something manual just because it's inconvenient to automate. Manual entries pile up and the plan's real verification coverage shrinks.

This doc fixes both by (a) giving Phase 1 a ranked ladder of automation options and (b) constraining manual entries to a short, justified list.

## The ladder

Walk top-down. Pick the **first rung** that actually works for the section. Every rung below is either more expensive or less stable; don't skip upward for aesthetic reasons.

| Rung | Mode | Cost | When to use | When to skip |
| --- | --- | --- | --- | --- |
| 1 | **shell** | ~5s | Type-check, lint, format, build commands (`pnpm typecheck`, `tsc --noEmit`, `eslint .`). The section's correctness is fully captured by a command's exit code. | Command doesn't meaningfully cover the section's requirements (e.g. typecheck passes but behavioural change is untested). |
| 2 | **file assertion** | <1s | A specific file-level claim: symbol exists/absent, import removed, regex matches, a constant has a given value. Use `grep`/`rg` or `read-and-check`. | Verification requires runtime behaviour, not file state. |
| 3 | **unit test** | seconds | The touched module *already has* unit tests and running one or more of them covers the section. `pnpm -C libraries/foo test -- fooSpec` | No existing test covers this path (see "Don't author new tests for verification" below). Tests are flaky. |
| 4 | **http/curl** | seconds | The section changes a server endpoint or a local dev-server route. `curl -sS localhost:PORT/path \| jq '.field'` with a concrete assertion. | No dev server running, or spinning one up takes minutes (bump to integration test or browser). |
| 5 | **integration test** | 10–60s | The touched area has an integration suite that exercises the section's cross-module behaviour. | Suite takes >60s, is flaky, or would need to be authored. |
| 6 | **browser (MCP)** | 30s–2min | UI change requires rendering, a click path, or a visual assertion attainable via `claude-in-chrome` (navigate, read page text, click, screenshot-and-describe). | `claude-in-chrome` MCP isn't available in the current environment. Dev server won't start. The assertion is subjective ("feels snappy"). |
| 7 | **simulator (MCP)** | 30s–2min | iOS app change verifiable via `xclaude` MCP (build, install, tap, accessibility-tree check). | No `xclaude` MCP available. Behaviour requires physical hardware (haptics, biometrics). |
| 8 | **e2e** | 2–5min | Project's e2e suite is *already* fast (<5min), stable, and covers the section's flow. Name the specific scenario. | Suite is slow, flaky, or the scenario doesn't exist. "We'll add an e2e" is not a verification — it's a new section. |
| 9 | **manual** | user time | Section maps to one of the Must-be-manual cases below (and *only* those). | Anything else. "It's easier to just check visually" is not a valid reason — the ladder above it exists for a reason. |

### Worked examples (by rung)

- **shell** — `pnpm -C libraries/layout typecheck` (section added a new prop; typecheck exercises consumers).
- **file assertion** — `rg -n 'handlePublish' libraries/pages/TemplatePage.tsx` expected: no matches.
- **unit test** — `pnpm -C libraries/layout-sdk test -- validateLayoutDocument` expected: existing `describe('templateRepeat')` suite passes including the new nested case.
- **http/curl** — `curl -sS localhost:3210/api/layout?id=pdp-foo \| jq '.data.mode'` expected: `"product"`.
- **integration test** — `pnpm -C services/layout integration -- --grep "POST /layout with named flags"` expected: passes.
- **browser** — via `claude-in-chrome`: navigate to `http://localhost:3000/tabs`, read page text, assert 5 tab items visible in order `[Home, Shop, Basket, Wishlist, Account]`.
- **simulator** — via `xclaude`: build target, launch, tap "Add to basket", assert accessibility tree contains "1 item in basket".
- **e2e** — `pnpm e2e -- --grep "PDP → add to basket → see confirmation"` expected: passes on Chromium + WebKit.
- **manual** — see below.

## Must-be-manual list

A section legitimately picks `manual` **only if at least one** of the following applies. These are the cases automation genuinely can't cover — not the cases it's annoying to wire up.

1. **Subjective quality judgement.** "Feels responsive," "matches the design spec," "looks balanced." Even screenshot+MCP comparison is often insufficient — taste decisions stay with the user.
2. **Real-device-only behaviour.** Haptics, physical accessibility tooling (TalkBack/VoiceOver on actual hardware), biometrics (Face ID, Touch ID), camera/ARKit, push notifications on a real device. Simulator doesn't fully model these.
3. **External side effects on production services.** Real emails sent to real inboxes, real payment processors, webhooks hitting production external APIs. The AI can stub or dry-run; confirming receipt is user-side.
4. **Production-only telemetry.** "Firebase `add_to_cart` event logged with sku=X" in a prod-like environment where the AI doesn't have dashboard access.
5. **Human-account flows.** Personal OAuth (your Google, your Apple ID), account-linking with third-party SaaS requiring human MFA, etc.
6. **Performance on real hardware.** "60fps on iPhone SE." Simulator metrics don't represent physical devices.

Anything **not** on this list must be automated. "Browser MCP isn't set up yet" is an infrastructure gap, not a Must-be-manual case — the right move is to wire the MCP (one-time cost) so every future ui section can verify, not to route each ui section to manual.

## Manual summary contract

Every `Manual validation:` entry (section-level, required in Phase 1) must carry **all five** fields. A manual entry missing any of them is a Phase 1 bug and Phase 2's requirements pass will halt.

1. **What to check.** The observable thing. "5 tab items visible in bottom nav, in order: Home / Shop / Basket / Wishlist / Account." Not "tabs work."
2. **Where.** Concrete location. "Open `/tabs` in dev web app" / "Launch `OrbitApp` iOS target, navigate to Basket" / "Open Firebase console → Events → filter `add_to_cart`."
3. **What pass looks like.** A concrete success criterion. "Each tab is reachable by tap, shows a highlighted state when selected, doesn't flicker on rapid tapping." Not "works correctly."
4. **Estimated time.** Seconds (same tagging as `estimation.md` → "Manual validation phase"). Under 2 min per section is the rule of thumb; more than that, split the check.
5. **Why it's manual.** Which Must-be-manual case applies (numbered 1–6 above), or — if none — the specific automation rung that's currently unavailable and why it isn't worth wiring for this section. This field is what makes manual reclaimable. When `claude-in-chrome` lands, scanning for `Why it's manual: infrastructure gap — claude-in-chrome not wired` gives a cleanup list.

### Example manual entry

```
Manual validation:
  what:  Tapping the Basket tab opens the Basket screen with a scale-in transition.
  where: OrbitApp iOS target on iPhone 15 simulator, after running `pnpm mobile:dev`.
  pass:  Transition plays once, no flicker; title "Basket" visible within 500ms; back-swipe returns to previous tab.
  est:   30s
  why:   Must-be-manual #2 (animation feel on real device equivalent — simulator captures transition but timing feel is user-judged).
```

## Test-specific guardrails

Tests (rungs 3, 5, 8) are the most common false-positive in the ladder. Three rules stop them from becoming a trap:

### Don't author new tests for verification

If the touched module has no unit test covering this section's change, the section does **not** silently adopt "we'll write a test as verification." That's scope creep — now the section is changing implementation *and* authoring a test suite, both of which need their own requirements.

Instead:
- Drop down the ladder (use file assertion, http, browser — whichever actually works).
- **Or** add an explicit section whose deliverable is the test. Its Verification is then "the test passes on this section's commit."

The rule exists because tests-as-verification silently grows Files lists, introduces new patterns the plan hasn't approved, and makes section cost estimates unreliable.

### Flaky > no verification is false

A 1-in-10 failing test gives noise, not signal. Phase 1 must pick a test that's stable on current main. Phase 2 fact-check re-runs the specific named test once to confirm; if it fails or is flaky, the section drops down the ladder.

"Flaky" includes: known intermittents on CI, time-zone-sensitive assertions, tests requiring a specific data state that drifts, tests with 10s+ setup that exacerbates parallelism issues. Err conservative — dropping to a file assertion on an otherwise-verified section is better than a test that might lie.

### E2E only if the project already runs them fast and reliably

Choose rung 8 only if all three are true:

1. The e2e suite (or the specific scenario) runs in under 5 minutes.
2. No team member has said "they're a bit flaky" in the last 30 days.
3. The exact scenario the section needs *already exists*; you're naming it, not writing it.

If any fails → drop to rung 6 (browser MCP) or rung 9 (manual). "Adding e2e coverage" is a valuable initiative but it's not Verification work; it's its own plan.

## Picking the mode in Phase 1

Per-section decision tree:

```
Is the change fully captured by a type/lint/build command? → shell.
Is the change a specific file-level claim (symbol, regex, constant)? → file assertion.
Does an existing unit test cover this path, and is it stable? → unit test.
Does the change expose or consume an HTTP endpoint with a local dev server? → http/curl.
Does the area have a stable fast integration suite covering this? → integration test.
Is this a UI change the browser MCP can render/assert? → browser.
Is this an iOS change the simulator MCP can render/assert? → simulator.
Does the project have a fast reliable e2e suite already covering this scenario? → e2e.
Does the section match one of the 6 Must-be-manual cases? → manual (with all 5 summary fields).
Otherwise → the section is underscoped. Split it or redefine its observable outcome until it lands on a rung.
```

A section that falls out the bottom of the ladder without fitting a Must-be-manual case is a Phase 1 bug — the plan doesn't have a concrete way to confirm the section's work, which means it can't be meaningfully executed. Split, reshape, or drop the section.

## Phase 2 validation

The `requirements` pass enforces the contract. For each section:

1. If Verification rung is **shell / file / http**: confirm the command is runnable as-written (paths, flags, jq queries). If not, fix inline or halt.
2. If Verification rung is **unit / integration / e2e**: run the named test once against current main. If it doesn't exist or isn't stable, halt and require Phase 1 to pick a different rung.
3. If Verification rung is **browser / simulator**: confirm the required MCP is available in this environment. If not, halt — the plan either waits for the MCP or demotes specific sections to manual with `Why: infrastructure gap`.
4. If Verification rung is **manual**: confirm all 5 summary fields are present. Missing a field → halt.

Halts here block the refinement loop; resume with `/forge continue` after fixing.

## Phase 3 execution

The execution loop runs the Verification as-written:

- **Automated rungs (1–8)** — run the command/MCP action, paste output into the `> **implementation:**` blockquote, tick `[x] initial` on pass, `[!] failed` on fail.
- **Manual (9)** — the loop does **not** tick `[x] initial` based on a manual check. Instead it ticks `[x] initial` after the code change + requirements walkthrough + `pnpm typecheck` (as a minimum automated floor) and logs in the `> **implementation:**` blockquote: `Manual verification required — deferred to post-run Manual validation checklist (§Review)`. The user ticks the section off in the Review's checklist when they've actually validated.

This is why manual is last resort: it defers confirmation past the commit point. Every other rung closes the loop inside the execution iteration.

## Keeping the ladder current

When the environment gains a capability (new MCP, new test suite wired to CI), update this doc's ladder and search existing plans for `Why: infrastructure gap — <that MCP>` to find reclaimable manual entries. This is the mechanism by which manual debt gets paid down.
