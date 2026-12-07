> **Feature plan:** [Step 2](./homepage_modes_step2_feature_description.md) · [Step 3](./homepage_modes_step3_development_plan.md) · [Step 4](./homepage_modes_step4_implementation_summary.md)

Debug mode: enabled (host marker present).
Effort study: `railspike-effort` / `railspike/homepage_modes`; [standing enrollment and ledger](../../research/effort_estimation/collection.md).
Extended estimates: enabled.
Planning gate: Step 2 `1e48ff8`; Step 3 content `3fe42c3` (pushed as a draft at a stop hook's request), approval recorded in `899cc0b`. Step 1 skipped by the epic. No implementation before `899cc0b`.
Work: in line on site `rlspk.github.io` `main` from `189733b`; records on `railspike-dev` `main`.

**Cycle estimate: 0.55**

Step 4 entry, 2026-12-07: 0.55, Step 3 reaffirmed. Claude (claude-opus-5-5), single exposed rater.

## Stage 1 - Three mode tabs

**Original estimate: 0.25**

- Changes:
  - Site `96de2a2`: `#example` and `#one-shot` replaced by `#modes`, "Three ways to work", with Staged, One-shot and Handoff tabs on the existing `.views` / `.tablist` script.
  - Staged: `deploy_rollback` Step 1 excerpt (Original Query; Option A with its estimate and driver; Options B and C estimates). One-shot: `deploy_history_compact` excerpt (estimate, request, authorization, outcome). Handoff: the prompt that started this epic session, with a link to `RAILSPIKE.md#handoff-prompts`.
  - Formatted/Markdown tabs dropped. Each panel has a label heading that shows only without JavaScript.
- Verification:
  - Passed: excerpts compared with v3 `62928f606` (`git show`); omissions marked `[…]`.
  - Passed: Playwright at 1280 and 375 px. Arrow Right, End and click each show exactly one panel; no page errors; page width equals viewport (no horizontal scroll).
  - Passed: JavaScript off shows all three panels in order.
  - Passed: `git diff --check`.
  - Pending: HTTP check of the two v3 links and the handoff anchor. The workspace proxy answers 403 for github.com; the files exist at `62928f606` in the git tree and `## Handoff prompts` exists in product `RAILSPIKE.md`. Rechecked in Stage 3.
- Notes: the Handoff example uses the real prompt rather than a v3 one, as Step 3 flagged.
- Estimate details: original scope as Step 3; uncertainty low; no revision.

**Retrospective stage work: 0.20.** Reusing the tab script left only copy.

*— Claude · 2026-12-07 UTC · Model: claude-opus-5-5*

## Stage 2 - Commit sentence, release link, story

**Original estimate: 0.15**

- Changes:
  - Site `11efd54`: the commit sentence as a shaded note under the four steps; "Current release: v1 · all releases" under the install prompt.
  - `#essay` replaced by `#story`: about two years, about 15 agentic tools, "isn't stable yet, but it has proven quite reliable", frequent changes with the submodule and upgrade routes; links to post 1 and `zenmemes.com/tags/railspikeblog`.
  - Page `<title>` and `og:title` changed from the essay's title to "Railspike: plan-prompts for coding agents", since the essay is no longer on the page. Not named in Step 3; same file, needed for "every line left on the homepage is correct".
- Verification:
  - Passed: no "a year", "pretty stable", "infrequent" or the five-tool list left; `#essay` gone.
  - Passed: both ZenMemes links resolve (checked at item 4 closeout, 2026-12-06).
  - Passed: full-page screenshots at 1280 and 375 px; no horizontal scroll; tab checks from Stage 1 still pass.
  - Passed: `git diff --check`.
- Notes: as Step 3 expected, the second install prompt (`#get-started`) now sits right after the short story and reads as a repeat of the one at the top. Left in place (out of scope); a candidate follow-up.
- Estimate details: original scope as Step 3, plus the title change; uncertainty low; no revision.

**Retrospective stage work: 0.10.**

*— Claude · 2026-12-07 UTC · Model: claude-opus-5-5*

## Stage 3 - Check, push, confirm live

**Original estimate: 0.15**

- Changes: none beyond the two stage commits. Site `main` pushed `189733b..11efd54` (the push first failed with a proxy 403 until the site repository was attached to the session).
- Verification:
  - Passed: the live `https://railspike.dev/` serves `#modes`, the commit sentence, the `v1` link and the blog link (checked after the Pages build).
  - Passed: both v3 example links open the right files at `62928f606` (fetched through the web tool; the shell proxy blocks github.com). The handoff link targets `## Handoff prompts`, present in product `RAILSPIKE.md`.
  - Passed: tabs by keyboard and click at 1280 and 375 px, all three panels with JavaScript off, no horizontal scroll (Stage 1–2 runs).
  - Passed: final diff review. `189733b..11efd54` touches only `index.html` (68 added, 86 removed lines), inside the Contract.
  - Inapplicable: product tests and releases (no product change).
- Notes: the duplicate install prompt in `#get-started` is the one follow-up candidate.
- Estimate details: unchanged scope; uncertainty low.

**Retrospective stage work: 0.10.**

## Closeout

- Completion Contract: met. Entry, outcome, recovery (`git revert` of two commits), external check and release condition all as Step 3.
- Commits: Step 2 approval `1e48ff8`; Step 3 draft `3fe42c3` and approval `899cc0b`; site stages `96de2a2`, `11efd54`; summary stages `0d2178c`, `75527f6`, plus this closeout.
- Retrospective cycle assessment: **0.40**, below the 0.55 projection. The mockup had already settled the layout and the tab script needed no change. Comfortable fit: yes, judged by Claude. Acceptance: awaiting the maintainer's look at the live page.

*— Claude · 2026-12-07 UTC · Model: claude-opus-5-5*
