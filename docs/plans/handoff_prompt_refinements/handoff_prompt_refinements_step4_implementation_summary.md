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

## Stage 2 - Handoff points

**Original estimate: 0.10**

**Retrospective stage-work assessment: 0.10**

- Changes (product `918c2cf`):
  - One link sentence each: `docs/workflow/step2_feature_description.md` (`## Next`), `step3_development_plan_after.md` (`## Next`), `step4_implementation_after.md` (review handoff), `one_shot.md` (closeout paragraph).
  - `docs/failure-modes.md`: the stale-branch signal now says the next action needs an approval the record lacks, since prompts no longer carry approvals. Recovery unchanged.
  - Step 1 and `epic_checklist.md` already linked the rule and read correctly; unchanged.
- Verification:
  - Passed: six handoff points link `#handoff-prompts` (Step 1, Step 2, Step 3 After, Step 4 After, one-shot, epic checklist), plus the rule and the failure entry.
  - Passed: product link check (19 files), git workflow fixture, `git diff --check`.
  - Inapplicable: runtime, website, deployment, release.
- Notes: none.
- Estimate details: original scope unchanged; no revisions.

*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*

## Stage 3 - README example, concepts and replay

**Original estimate: 0.10**

**Retrospective stage-work assessment: 0.10**

- Changes:
  - Product `62b3c94`: `README.md` Quick start gains "4. Continue in a new chat" with the template filled in (`dark_mode` example) and how to delete the PR words.
  - Host (this commit): `docs/concepts/planning.md`, Handoff prompt entry (eight-line template, fixed allowed line, approvals from the record, every handoff point, README link) and Approval and scope boundary principle (the prompt allows clone, branch push and a PR, never a merge or a push to `main`, unless `AGENTS.md` changes it).
- Verification:
  - Passed: the README example matches the template; lines 4–5 are identical and lines 1–3 are the placeholders filled in.
  - Passed: product link check (19 files), git workflow fixture, `git diff --check` in both repositories.
  - Passed: host link check shows no broken link in `docs/concepts/` or in this cycle's records. The whole-repository host check fails with 112 links, all from before this cycle (112 before and after this edit; 136 on `24581a4`). See Enhancement Requests.
  - **Pending: the replay.** The maintainer pastes this cycle's prompt (in the handoff) into a new chat and reports whether it reached the next action without asking about allowed actions.
  - Inapplicable: runtime, website, deployment, release.
- Notes: none beyond the pending replay.
- Estimate details: original scope unchanged; no revisions.

*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*

## Closeout and study outcome

- Delivered scope v1 (Option B) in product `67865af`, `918c2cf`, `62b3c94` on `main`, and this repository's summaries and concept update. Technically complete except the pending replay.
- Corrections versus new requests: none in scope. One new request, below.
- Unverified: the replay; how agents format prompts under the template in later cycles.
- 2026-12-04T08:40Z, `railspike-effort` / `railspike/handoff_prompt_refinements`, Step 4 closeout, P3. Entry projection 0.35 kept. **Retrospective scope assessment: 0.30**, single exposed Claude rater; stage retrospectives 0.10/0.10/0.10, non-additive. **Fit judgment (implementing Claude agent): comfortable for one cycle.** **Acceptance: on product `main` through in-line commits, no merge.** The acceptance rule names a merge or a release, and has no case for in-line work, so this is recorded as is rather than as accepted.

## Enhancement Requests

- Request (found 2026-12-04 by the Stage 3 host link check): fix the 112 broken links in `railspike-dev` that predate this cycle. 91 are in `docs/research/railspike_paper/evidence.md` and 12 in `docs/research/effort_estimation/report.md`; most point at v3 plans or files on the maintainer's machine. Disposition: outside this cycle's approved files, and the fix needs a choice between GitHub URLs and plain text. Approval status: approved 2026-12-04 ("yes, please fix them as one-shot right after this, use github for now"). Outcome: done in follow-up one-shot [host_link_repair](../host_link_repair/host_link_repair_one_shot.md).
