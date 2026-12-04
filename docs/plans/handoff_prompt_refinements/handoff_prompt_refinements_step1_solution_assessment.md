> **Feature plan:** [Step 1](./handoff_prompt_refinements_step1_solution_assessment.md) · [Step 2](./handoff_prompt_refinements_step2_feature_description.md) · [Step 3](./handoff_prompt_refinements_step3_development_plan.md) · [Step 4](./handoff_prompt_refinements_step4_implementation_summary.md)

Debug mode: enabled (host marker present at intake).
Effort study: `railspike-effort` / `railspike/handoff_prompt_refinements`; [standing enrollment and ledger](../../research/effort_estimation/collection.md).
Extended estimates: enabled.
Epic: item 1 of the [website refresh checklist](../website_refresh_checklist.md).

**Cycle estimate: 0.35**

## Original Query

[Answering the checklist's open questions:] Where the example plans come from (v3 repo?): yes, anywhere Railspike is used, probably v3, where it is used most. Whether "multiple blogs" means several posts on one blog: it means multiple blog posts.

Please next step.

## Understood Intent

"Next step" is item 1 of the epic, Step 1. The checklist gives its scope: shorter handoff prompts that pre-allow cloning the repository, pushing the feature branch and opening a PR. They never allow a merge or a push to `main`. Handoff prompts also go in places that lack them, starting with the README. Open question 3 belongs here: does a handoff prompt always pre-allow a PR? This request authorizes Step 1 only.

## Problem

The [Handoff prompts](../../../../railspike/RAILSPIKE.md#handoff-prompts) rule asks for nine items and forbids a PR, so prompts run long and the new chat must stop to ask for routine actions. Only `RAILSPIKE.md`, Step 1 and the epic rules mention them.

## Option A — Shorten the rule in place

**Estimate: 0.20**

Rewrite the one paragraph in `RAILSPIKE.md`. The prompt names the repository, branch, plan path and next action. One fixed line allows clone, branch push and a PR, and forbids merges and pushes to `main`. Add one README sentence.

- Pros: smallest change; one place to read.
- Cons: no example, so prompt length still varies by agent. Step 2–4 handoffs and one-shot closeouts still never mention the prompt.
- Driver/uncertainty: wording only; low.

*— Claude · 2026-11-30 UTC · Model: claude-opus-5-5*

## Option B — A short template, a README section and links at each handoff (recommended)

**Estimate: 0.35**

Replace the paragraph with a template of about eight lines. The record holds approvals, so the prompt only points at it: repository, branch, plan or checklist path, step and next action, plus the fixed allow/forbid line. Add a README section, "Continue in a new chat", with a filled example. Add one sentence to the Step 2, Step 3 and Step 4 handoffs and the one-shot closeout. Update the failure-modes entry and the handoff concept entry.

- Pros: every handoff point names the prompt; the template keeps length steady. The site's later Handoff tab (item 3) can reuse the README example.
- Cons: touches about seven product files, so it needs a release (item 2).
- Driver/uncertainty: wording across several files; replay in a new chat may show missing fields.

*— Claude · 2026-11-30 UTC · Model: claude-opus-5-5*

## Option C — B plus a resume line in every artifact

**Estimate: 0.60**

Do B, and also add a "Resume:" line to every Step 1–4 artifact and one-shot record. The line holds the next action and what waits on approval. The prompt then shrinks to three lines: repository, branch and file.

- Pros: shortest prompt; any artifact is a resume point.
- Cons: a new required field in every artifact, kept current at every handoff. It overlaps the one-shot status line and the epic's Resume here.
- Driver/uncertainty: changes every step file; stale lines are a new failure mode.

*— Claude · 2026-11-30 UTC · Model: claude-opus-5-5*

## Open question 3: the PR pre-allow

I recommend that every prompt pre-allows a PR by default. The maintainer asked for "pre-allowing things like clone repo and PR/push". A PR is visible and easy to close, and it merges nothing. The user can delete the PR words from a prompt before pasting it. This reverses the current rule, which says a handoff request "never" allows a PR.

## Recommendation

Option B. It shortens prompts through a fixed template and puts them at every handoff, without a new artifact field. It is a releasable slice on its own: item 2 can ship it as the next release. Option C's resume line can follow later if prompts still run long.

## Concepts touched

- [Handoff prompt](../../concepts/planning.md#handoff-prompt): changed (allowed actions, template).
- [Approval and scope boundary](../../concepts/planning.md#approval-and-scope-boundary): changed (a handoff request now allows a PR).
- Option C only: [Planning record](../../concepts/planning.md#planning-record) changed (new resume line).

## Effort snapshot

- Checkpoint: intake and Step 1 handoff · 2026-11-30T16:42Z · rater Claude (claude-opus-5-5), single rater.
- Intake: 0.35, written in the epic checklist on 2026-11-30 before detailed inspection; exposed to the maintainer's review notes.
- Step 1: recommended B 0.35 (A 0.20, C 0.60); alternatives, not summed.
- Scope v1: item 1 as the checklist states it, with the PR pre-allow recommended. Start: `railspike` `main` `f09445c`.
- Reference: R1/P2; all three frozen hashes verified.

*— Claude · 2026-11-30 UTC · Model: claude-opus-5-5*
