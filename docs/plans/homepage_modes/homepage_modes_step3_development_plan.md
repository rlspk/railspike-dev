> **Feature plan:** [Step 2](./homepage_modes_step2_feature_description.md) · [Step 3](./homepage_modes_step3_development_plan.md) · [Step 4](./homepage_modes_step4_implementation_summary.md)

Debug mode: enabled (host marker present).
Effort study: `railspike-effort` / `railspike/homepage_modes`; [standing enrollment and ledger](../../research/effort_estimation/collection.md).
Extended estimates: enabled.
Epic: item 3 of the [website refresh checklist](../website_refresh_checklist.md).
Approvals: Step 2 `1e48ff8` (2026-12-04). Step 1 skipped by the epic.

**Cycle estimate: 0.55**

## Completion Contract

- Entry: a visitor opens `https://railspike.dev/`. Allowed files: `rlspk.github.io/index.html` only. The blog is on ZenMemes now (item 4), so no shared CSS file is needed.
- Done when the live page shows the three mode tabs with real examples, the commit sentence, the release link and the blog link, and no longer carries the essay.
- Recovery: a wrong line or link is fixed by a later commit on site `main`; `git revert` restores the old page.
- External verification: GitHub Pages serves the new `main`; checked on the live URL.
- Release condition: the push to site `main`. No product release.
- Host (`railspike-dev`): this cycle's records, the epic checklist, the plan index and the ledger.

## Key Risks

- **High risk: the essay disappears.** Item 4 is done, so both posts are live under `#railspikeblog`. Early validation: Stage 2 opens both thread links before removing `#essay`. Mitigation: the story section links the tag page and post 1 directly.
- **Tabs inside tabs.** The current example has Formatted/Markdown tabs. Mitigation: drop them; each mode panel shows formatted text only, and the full plan is one link away.
- **Broken without JavaScript.** Mitigation: panels render visible by default and the script hides them, as the current tab script does; Stage 3 checks with JavaScript off.

## Stage 1

**Estimate: 0.25**

- Goal: replace the `#example` and `#one-shot` sections with one `#modes` section, "Three ways to work".
- Dependencies: approved Step 2; v3 at `62928f6` for the excerpts.
- Expected changes: a tab list with Staged, One-shot and Handoff, each panel with two or three sentences and one example, copied from the approved mockup. Staged: the `deploy_rollback` Step 1 excerpt (Original Query, Option A with its `Estimate:` line, Options B and C estimates, `[…]` markers). One-shot: the `deploy_history_compact` excerpt (request, authorization, outcome). Handoff: the prompt that started this epic session, as `<pre>`, since no v3 handoff prompt is stored anywhere; link `RAILSPIKE.md#handoff-prompts`. Staged and one-shot link the full v3 plans at `62928f606`.
- Verification approach: excerpts compared word for word with the v3 files; every link opens; keyboard (Tab, arrows, Enter) switches tabs.
- Estimate details: driver: three excerpts and reuse of the existing tab script; uncertainty: low.
- Risks or open questions: the Handoff example departs from Step 2's lean toward v3, because a v3 one would have to be made up. Mitigation: called out in the handoff for the maintainer to overrule.
- Canonical components/API contracts touched: `.views` / `.tablist` markup and its script, reused; anchors `#example` and `#one-shot` replaced by `#modes`.

## Stage 2

**Estimate: 0.15**

- Goal: add the commit sentence, the release link and the blog link; remove the essay.
- Dependencies: Stage 1; item 4's posts live.
- Expected changes: in `#steps`, one `.line-note` sentence: "Every approval becomes a commit. The plan you agreed to is in your history before a line of code changes, and every change after it can be traced back to the words you approved." Under the install prompt: "Current release: v1 · all releases". Replace `#essay` with a short "The story" section: "We spent about two years refining Railspike and tested it with about 15 agentic tools. It isn't stable yet, but it has proven quite reliable. It changes often; use a submodule or ask your agent to upgrade." It links post 1 and `zenmemes.com/tags/railspikeblog`. `#get-started`, `#uninstall` and `#more` stay.
- Verification approach: search the page for "a year", "pretty stable", "infrequent" and the five-tool list (none left); each new link opens.
- Estimate details: driver: copy moves and deletion; uncertainty: low.
- Risks or open questions: the second install prompt in `#get-started` sits right after a short story section and may read as repetition. Mitigation: keep it (out of scope); flag it in Step 4 if it reads badly.
- Canonical components/API contracts touched: anchor `#essay` removed; `#steps`, `#install` kept.

## Stage 3

**Estimate: 0.15**

- Goal: check, push and confirm live.
- Dependencies: Stages 1–2.
- Expected changes: none beyond fixes the checks find.
- Verification approach: Playwright screenshots at 1280 px and 375 px, each tab; JavaScript off shows all three panels in order; no horizontal scroll at 375 px; `git diff --check`; final diff review against the Contract; push site `main`; the live page shows the change.
- Estimate details: driver: browser checks; uncertainty: low, plus Pages delay.
- Risks or open questions: Pages caching delays the live check. Mitigation: retry, then record it as pending.
- Canonical components/API contracts touched: none.

## Concepts touched

- [Handoff prompt](../../concepts/planning.md#handoff-prompt) and [Planning record](../../concepts/planning.md#planning-record): used unchanged, as examples. No inventory update.

## Effort snapshot

- Checkpoint: Step 3 handoff · 2026-12-07T01:55Z · rater Claude (claude-opus-5-5), single exposed rater.
- Projected total: 0.55 (Step 2: 0.60). The blog moving to ZenMemes removed the shared-CSS question; the mockup already settled the layout. Range 0.45–0.70.
- Scope v1. Revisions: site `189733b`, product `62b3c94`, v3 `62928f6`. Reference: R1/P2.

*— Claude · 2026-12-07 UTC · Model: claude-opus-5-5*
