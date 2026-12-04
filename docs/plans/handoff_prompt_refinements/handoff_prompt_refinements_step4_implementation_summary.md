> **Feature plan:** [Step 1](./handoff_prompt_refinements_step1_solution_assessment.md) · [Step 2](./handoff_prompt_refinements_step2_feature_description.md) · [Step 3](./handoff_prompt_refinements_step3_development_plan.md) · [Step 4](./handoff_prompt_refinements_step4_implementation_summary.md)

Debug mode: enabled (host marker present).
Effort study: `railspike-effort` / `railspike/handoff_prompt_refinements`; [standing enrollment and ledger](../../research/effort_estimation/collection.md).
Extended estimates: enabled.
Epic: item 1 of the [website refresh checklist](../website_refresh_checklist.md).

**Cycle estimate: 0.35**

Planning commits (railspike-dev `main`): Step 1 `9998351`, Step 2 `ec4f632`, Step 3 `928ebb5`. In-line development: product changes go on `railspike` `main`, no feature branch.

## Study entry

2026-12-04T08:15Z, Step 4 entry. Step 3 explicitly approved. Whole-cycle projection **0.35** reaffirmed. Scope v1 unchanged. Start: product `main` `f03e312`. R1/P2, single exposed Claude rater. Stage-work originals S1 0.15, S2 0.10, S3 0.10, non-additive.

## Stage 1 - Handoff prompt template

**Original estimate: 0.15**

**Retrospective stage-work assessment: 0.10**

- Changes (product `67865af`):
  - `RAILSPIKE.md#handoff-prompts`: the nine-item list is now a five-line template (repository, branch, record path, next action, read `AGENTS.md` and the record, allowed line). The allowed line permits clone, branch push and a PR, and forbids a merge or a push to `main`. Approvals are read from the record; the user may delete the PR words; a host's `AGENTS.md` may change the line. Anchor kept.
- Verification:
  - Passed: no handoff sentence in the product still forbids a PR (search for "never"/"not" near "PR"; the matches found were unrelated uses of "never").
  - Passed: template is five lines, under the eight-line limit.
  - Passed: product link check (19 files), git workflow fixture, `git diff --check`.
  - Inapplicable: runtime, website, deployment, release (instruction text only).
- Notes: the template ended shorter than planned because "read `AGENTS.md`" and "the record wins" fit on one line. The retrospective is lower than the original for the same reason.
- Estimate details: original scope unchanged; no revisions.

*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*
