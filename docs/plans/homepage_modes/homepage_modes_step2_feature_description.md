> **Feature plan:** [Step 2](./homepage_modes_step2_feature_description.md) · [Step 3](./homepage_modes_step3_development_plan.md) · [Step 4](./homepage_modes_step4_implementation_summary.md)

Debug mode: enabled (host marker present).
Effort study: `railspike-effort` / `railspike/homepage_modes`; [standing enrollment and ledger](../../research/effort_estimation/collection.md).
Extended estimates: enabled.
Epic: item 3 of the [website refresh checklist](../website_refresh_checklist.md).
Step 1: skipped. The checklist settled the approach with the maintainer on 2026-11-29 and 2026-11-30.

**Cycle estimate: 0.60**

## Problem

A first-time visitor to railspike.dev sees the four-step line and a long essay, but not how the three ways of working differ or what a real plan looks like in each. Several lines on the page are also out of date: stability, submodule updates, the year count and the tool count.

## User stories

- As a first-time visitor, I want to see Staged, One-shot and Handoff side by side with a real example of each, so I know which one fits my task.
- As a visitor who thinks about cost, I want the staged example to show its estimate lines, so I see how Railspike sizes work before it starts.
- As a returning user, I want a link to the current release, so I know what version I would install.
- As a reader who wants the backstory, I want a link to the blog, so the essay is one click away and not in the way.

## Core requirements

1. The homepage has three mode tabs: Staged, One-shot and Handoff. Each tab has two or three sentences and one real example. The staged example shows its `Estimate:` lines.
2. The staged and one-shot examples come from v3, where Railspike is used most. Each links to the full plan at a fixed commit.
3. One sentence says that each approval becomes a commit. It should read well, not like a rule.
4. Every line left on the homepage is correct: "proven reliable" in place of "stable", about two years of work, about 15 tools, and submodule updates described as frequent.
5. The page links the current release (`v1`) and links the blog in place of the essay.

## Delivery scope

- Work type: website change.
- Allowed files: `rlspk.github.io/index.html`. Shared CSS or script moves into a new file only if the blog pages from item 4 reuse it.
- Host (`railspike-dev`): this cycle's records, the epic checklist, the plan index and the ledger.
- Not allowed: product (`railspike`) changes, the slides page, and the blog posts themselves (item 4).

## Completion boundary

The work is complete when the live railspike.dev shows the three tabs, the commit sentence, the corrected lines and both links. The tabs work with a keyboard, at phone width, and without JavaScript, where all three panels show in order. Wrong copy or a broken link is fixed by a follow-up commit on `main`. The release condition is GitHub Pages serving `main`.

## Risks

- **Essay removed before the blog exists.** The essay would vanish for a while. Earliest check: Step 3 orders the work. Mitigation: item 4 lands first, or the essay stays until it does.
- **Examples too long.** Full v3 plans run 400–1,200 words. Earliest check: draft the excerpts in Step 3. Mitigation: use excerpts with `[…]` markers, as the current example does, and link the full plan.
- **Examples go stale.** Later v3 commits change the plans. Mitigation: link a fixed commit, not `main`.
- **Two tab sets on one page.** The mode tabs and the Formatted/Markdown tabs could confuse. Earliest check: Step 3 layout. Mitigation: reuse the same tab component, with Formatted/Markdown inside each mode panel or dropped.

## Shared component inventory

- `index.html` `.views` / `.tablist` and its keyboard script: reuse for the mode tabs. The script already handles any number of tab sets.
- `index.html` `#example` section: becomes the Staged panel. Its raw-Markdown fallback is the no-JavaScript view.
- `index.html` `#one-shot` "Small tasks" aside: merges into the One-shot panel.
- `index.html` `.line` four-step block: kept; the commit sentence goes in its `.line-note`.
- `index.html` `#essay`: replaced by a short link to the blog (item 4).
- Product `RAILSPIKE.md#handoff-prompts` and README "Continue in a new chat": the source for the Handoff panel's template.
- Example candidates in v3 at `62928f6`: [deploy_rollback Step 1](https://github.com/gulkily/v3/blob/62928f606/docs/plans/deploy_rollback/deploy_rollback_step1_solution_assessment.md) (staged, `Estimate:` lines, merged as PR #367) and its follow-up [deploy_history_compact](https://github.com/gulkily/v3/blob/62928f606/docs/plans/deploy_history_compact/deploy_history_compact_one_shot.md) (one-shot). The pair shows both modes on one feature.

## Simple user flow

1. A visitor opens railspike.dev and copies the install prompt, as today.
2. Below the four-step line, they read that each approval is a commit.
3. They switch between Staged, One-shot and Handoff and read each example.
4. They follow a link to the full v3 plan, the current release or the blog.

## Success criteria

- Three mode tabs, each with a real example; the staged one shows `Estimate:` lines.
- Example links open fixed-commit v3 plans.
- No homepage line claims stability, one year, five tools or rare updates.
- The release and blog links resolve.
- The tabs pass keyboard, phone-width and no-JavaScript checks; `git diff --check` passes.

## Open question

1. The Handoff example: this session's own prompt (real, from `railspike-dev`), or one filled in from a v3 record? I lean to a v3 one, so all three examples come from the same project.

## Concepts touched

- [Handoff prompt](../../concepts/planning.md#handoff-prompt): used unchanged.
- [Planning record](../../concepts/planning.md#planning-record): used unchanged (staged and one-shot examples).
- Proposed: none. The website has no concept entry and needs none for this change.

## Effort snapshot

- Checkpoint: intake 0.60 from the epic checklist (exposed); Step 2 handoff · 2026-12-04T09:40Z · rater Claude (claude-opus-5-5), single exposed rater.
- Projected total: 0.60, unchanged. Example excerpts are the main driver; plausible range 0.45–0.75.
- Scope v1. Starting revisions: site `189733b`, product `62b3c94`, v3 `62928f6`. Reference: R1/P2.

*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*
