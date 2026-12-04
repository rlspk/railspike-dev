> **Feature plan:** [Step 1](./handoff_prompt_refinements_step1_solution_assessment.md) · [Step 2](./handoff_prompt_refinements_step2_feature_description.md) · [Step 3](./handoff_prompt_refinements_step3_development_plan.md) · [Step 4](./handoff_prompt_refinements_step4_implementation_summary.md)

Debug mode: enabled (host marker present).
Effort study: `railspike-effort` / `railspike/handoff_prompt_refinements`; [standing enrollment and ledger](../../research/effort_estimation/collection.md).
Extended estimates: enabled.
Epic: item 1 of the [website refresh checklist](../website_refresh_checklist.md).
Approvals: Step 1 `9998351`, Step 2 `ec4f632` (both 2026-12-04).

**Cycle estimate: 0.35**

## Completion Contract

- Allowed files, product (`railspike`): `RAILSPIKE.md`, `README.md`, `docs/workflow/step2_feature_description.md`, `step3_development_plan_after.md`, `step4_implementation_after.md`, `one_shot.md`, `docs/failure-modes.md`. Step 2 also allowed `step1_solution_assessment.md` and `epic_checklist.md`; both already link the rule, so they change only if the link wording is wrong.
- Allowed files, host (`railspike-dev`): this cycle's records, `docs/concepts/planning.md`, the epic checklist and the ledger.
- Audience and outcome: a maintainer gets a short prompt at any handoff, and the new chat knows what it may do without asking.
- Done when the rule, the four new handoff links and the README section are on product `main`, checks pass, and the replay is recorded. A wrong sentence is fixed by a later commit on `main`.
- Evidence: product link checks, the git workflow fixture, `git diff --check`, a search showing no sentence still forbids a PR, and the replay.
- Not applicable: runtime, website, deployment and release checks. This is instruction text; release is item 2.

## Key Risks

- **Too short to resume.** Approvals leave the prompt, so a stale or unpushed record leaves the new chat guessing. Early validation: the Stage 3 replay. Mitigation: the rule pushes before printing, and the failure-mode entry tells the new chat what to do.
- **Conflicting PR rules.** Searched before planning: only the Handoff prompts paragraph forbids a PR. Stage 1 rechecks after editing.
- **In-line hosts.** Mitigation: the `AGENTS.md` override clause in Stage 1.

## Stage 1

**Estimate: 0.15**

- Goal: rewrite the Handoff prompts rule around a short template.
- Dependencies: approved Step 2.
- Expected changes: in `RAILSPIKE.md#handoff-prompts`, keep the trigger phrases and "commit and push first". Replace the nine-item list with a template of about eight lines: repository, branch, plan or checklist path, step and next action, an instruction to read `AGENTS.md` and the record, and a fixed line. The fixed line says: "Allowed: clone, push this branch, open a PR. Not allowed: merge, push to `main`." Add: the user may delete the PR words; a host's `AGENTS.md` may change the line; approvals come from the record, which wins. Remove "never ... a PR".
- Verification approach: product link check; search for handoff text that still forbids a PR; check that the template has no more than eight lines and that this cycle's own prompt fits it.
- Estimate details: driver: one dense paragraph becomes a template and four sentences; uncertainty: low.
- Risks or open questions: the template must stay short enough that agents don't pad it. Mitigation: state the line limit in the rule.
- Canonical components/API contracts touched: the `#handoff-prompts` anchor, kept.

## Stage 2

**Estimate: 0.10**

- Goal: name the prompt at every handoff point and update the recovery entry.
- Dependencies: Stage 1, for the final anchor and wording.
- Expected changes: add one sentence that links the rule to the Step 2 `## Next`, the Step 3 After `## Next`, the Step 4 After review handoff and the one-shot closeout. Check that Step 1 and the epic checklist's links still read right. In `docs/failure-modes.md`, change the stale-branch entry: approvals are read from the record, so a missing approval is "ask", not "the prompt is wrong".
- Verification approach: product link check; count six handoff points that link `#handoff-prompts`; `git diff --check`.
- Estimate details: driver: four one-line edits plus one paragraph; uncertainty: low.
- Risks or open questions: added sentences lengthen step files. Mitigation: one link sentence each, no copies of the rule.
- Canonical components/API contracts touched: each file's existing `## Next` or closeout section; the failure-modes entry, reused.

## Stage 3

**Estimate: 0.10**

- Goal: README example, concept entries, and the replay.
- Dependencies: Stages 1–2.
- Expected changes: a short README section, "Continue in a new chat", after "Review, change, approve". It says you can ask for a prompt at any handoff, shows one filled example in the template, and says you can delete the PR words. In host `docs/concepts/planning.md`, update the Handoff prompt entry (template, allow line, PR, every handoff point) and the Approval and scope boundary principle (a handoff request allows a PR).
- Verification approach: product link check and git workflow fixture; host link check for the concept file. Replay: at the Step 4 handoff, print this cycle's own prompt from the new rule. The maintainer pastes it into a new chat and records whether it reached the next action without asking about allowed actions. Until then the replay is pending, not passed.
- Estimate details: driver: one README section, two concept edits and a manual replay; uncertainty: medium, because the replay depends on the maintainer and a new chat.
- Risks or open questions:
  - Impact: the README example could drift from the rule.
  - Early warning / validation: compare them line by line before committing.
  - Mitigation: the example is the template filled in, nothing more.
- Canonical components/API contracts touched: README "Review, change, approve" (neighbor, unchanged); concept entries `#handoff-prompt` and `#approval-and-scope-boundary`.

## Commits

In-line style: each stage is one product commit on `railspike` `main`, and one `railspike-dev` commit for its Step 4 summary. Nothing is tagged; item 2 releases it.

## Concepts touched

- [Handoff prompt](../../concepts/planning.md#handoff-prompt): changed in Stage 3.
- [Approval and scope boundary](../../concepts/planning.md#approval-and-scope-boundary): changed in Stage 3.
- [Epic checklist](../../concepts/planning.md#epic-checklist): used unchanged.

## Effort snapshot

- Checkpoint: Step 3 handoff · 2026-12-04T08:05Z · rater Claude (claude-opus-5-5), single exposed rater.
- Projected total: 0.35, unchanged. Stage work 0.15/0.10/0.10, non-additive, not remaining effort.
- Scope v1 unchanged. Reference: R1/P2.

*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*
