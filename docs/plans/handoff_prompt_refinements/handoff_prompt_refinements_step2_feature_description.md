> **Feature plan:** [Step 1](./handoff_prompt_refinements_step1_solution_assessment.md) · [Step 2](./handoff_prompt_refinements_step2_feature_description.md) · [Step 3](./handoff_prompt_refinements_step3_development_plan.md) · [Step 4](./handoff_prompt_refinements_step4_implementation_summary.md)

Debug mode: enabled (host marker present).
Effort study: `railspike-effort` / `railspike/handoff_prompt_refinements`; [standing enrollment and ledger](../../research/effort_estimation/collection.md).
Extended estimates: enabled.
Epic: item 1 of the [website refresh checklist](../website_refresh_checklist.md).
Step 1: approved 2026-12-04 (Option B), commit `9998351`.

**Cycle estimate: 0.35**

## Problem

Handoff prompts are long because the rule asks for nine items, and the new chat must stop to ask before it can open a PR. Only `RAILSPIKE.md` describes them, so a reader of the README or a step handoff doesn't learn they exist.

## User stories

- As the maintainer, I want a short prompt I can paste without reading it closely, so continuing in a new chat takes seconds.
- As the agent in the new chat, I want to be told plainly what I may do (clone, push, open a PR), so I don't stop to ask.
- As a first-time README reader, I want to see a filled example, so I know I can ask for one.

## Core requirements

1. The prompt is one code block of about eight lines: repository, branch, plan or checklist path, step and next action, and one fixed line of allowed actions. Approvals are left out; the new chat reads them from the pushed record, which wins.
2. The fixed line allows cloning, pushing the working branch and opening a PR. It never allows a merge or a push to `main`. The user can delete the PR words before pasting.
3. A host's `AGENTS.md` can change the fixed line. For example, a host that develops in line can allow pushing `main`.
4. The prompt is named at every handoff point: the end of Steps 1–3, the Step 4 handoff, the one-shot closeout and the epic checklist's Resume here.
5. The README gets a short "Continue in a new chat" section with a filled-in example.

## Delivery scope

- Work type: documentation-only.
- Allowed files, product (`railspike`): `RAILSPIKE.md` (Handoff prompts, and any other sentence that forbids a PR at handoff), `README.md`, `docs/workflow/step1_solution_assessment.md`, `step2_feature_description.md`, `step3_development_plan_after.md`, `step4_implementation_after.md`, `one_shot.md`, `epic_checklist.md`, `docs/failure-modes.md`.
- Allowed files, host (`railspike-dev`): this cycle's records, the concept entries below, the epic checklist and the ledger.
- No application, script, CI or website changes. The site's Handoff tab is item 3.

## Completion boundary

The work is complete when the rule, README section and handoff points match the requirements, and links and `git diff --check` pass. A replay checks the reader outcome: a fresh chat given only a template prompt for this cycle finds the next action without asking about allowed actions. Wrong wording is fixed by a follow-up commit on `main`. The handoff condition is the merged product change, ready for the next release (item 2).

## Risks

- **Conflicting PR rules.** The approval boundary text may still forbid a PR elsewhere. Earliest check: search the product for "PR" near "handoff" and "never". Mitigation: list every sentence in Step 3 and change them together.
- **Too short to resume.** With approvals left out, an unpushed or stale record leaves the new chat guessing. Earliest check: the replay above. Mitigation: the rule pushes first, and the existing failure-mode entry covers a missing or stale branch.
- **In-line hosts.** "Never push `main`" is wrong for a host like this one. Mitigation: requirement 3.
- **Plan length.** One sentence in each step file adds up. Mitigation: one short sentence that links the rule, no copies.

## Shared component inventory

- `RAILSPIKE.md#handoff-prompts`: the rule. Rewrite it in place, keeping the anchor.
- `docs/failure-modes.md#a-handoff-prompt-points-at-a-missing-or-stale-branch`: reuse it; adjust for approvals read from the record.
- Step and one-shot handoff sections (`## Next`): extend each with one link. No new file.
- `epic_checklist.md` Resume here: link it as the source of the prompt's next action.
- README "Installation handoff": a different kind of handoff. Leave it alone and put the new section next to "Review, change, approve".

## Simple user flow

1. At a handoff, the agent offers a prompt.
2. The user asks for it; the agent commits and pushes, then prints the block.
3. The user pastes it into a new chat, deleting the PR words if they want.
4. The new chat reads `AGENTS.md` and the record, then does the next action.

## Success criteria

- The template is eight lines or fewer, and this cycle's own prompt fits it.
- No product sentence still forbids a PR at handoff.
- All six handoff points link the rule.
- The replay passes without the new chat asking about allowed actions.
- Product link checks and `git diff --check` pass.

## Concepts touched

- [Handoff prompt](../../concepts/planning.md#handoff-prompt): changed (shorter template, fixed allow line, PR allowed, every handoff point).
- [Approval and scope boundary](../../concepts/planning.md#approval-and-scope-boundary): changed (a handoff request allows a PR).
- [Epic checklist](../../concepts/planning.md#epic-checklist): used unchanged.

## Effort snapshot

- Checkpoint: Step 2 handoff · 2026-12-04T07:55Z · rater Claude (claude-opus-5-5), single exposed rater.
- Projected total: 0.35, unchanged from Step 1. The added `AGENTS.md` override (requirement 3) is one clause.
- Scope v1 unchanged. Reference: R1/P2.

*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*
