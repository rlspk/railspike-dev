Cycle: `railspike/website_refresh_checklist`; Mode: one-shot; Record/index: [plan index](../README.md); epic checklist: [website_refresh_checklist.md](../website_refresh_checklist.md)

Debug mode: enabled

Effort study: `railspike-effort / railspike/website_refresh_checklist`; standing enrollment (AGENTS.md, 2026-10-21); [ledger](../../research/effort_estimation/collection.md)

Extended estimates: enabled (no real alternatives or work units)

**Cycle estimate: 0.15**

Status: technically complete; next permitted action: the maintainer reviews the checklist. No epic item has started.

## Original request

The maintainer reviewed the website gap list in a Claude Doc and left notes on it. My reply proposed an epic with an epic checklist in railspike-dev and listed three open questions. The maintainer answered:

> please begin

## Authorization

- 2026-11-30: "please begin" answers my proposal to write the epic checklist. Under `docs/workflow/epic_checklist.md` (on `feat/v0.7.0-beta.2`), writing a checklist is a documentation-only one-shot.
- The three open questions are still unanswered. They go into the checklist as open questions and block no part of it.
- Exclusions:
  - Any item of the epic. The checklist approves nothing, and each item needs its own authorization.
  - Product, website and release changes.
  - Pushing, PRs and merges.

## Outcome and work type

Documentation only, in `railspike-dev`:

- New `docs/plans/website_refresh_checklist.md`: the epic checklist.
- This record and its debug log.
- One entry in `docs/plans/README.md`.
- One row in `docs/research/effort_estimation/collection.md`.

Reader outcome: the maintainer, or a new chat, can open the checklist and know the next item, its step, what it waits on and which questions are open.

## Approach and risks

- Follow the epic checklist template. Fill Resume here, Reuse inventory, Items, Decisions so far, Open questions and Later, not planned.
- Record the maintainer's decisions in their own words from the doc notes (2026-11-29).
- Risk: the checklist could read as approval for its items. Mitigation: state in its first lines that it approves nothing, and mark each mode as a lean.
- Risk: the epic template is not on `main` yet. Mitigation: name the branch it comes from.

## Reuse decisions

- Template and rules: `railspike` `docs/workflow/epic_checklist.md` at `4c0072b`.
- Record shape: `docs/plans/homepage_uninstall_concealment/homepage_uninstall_concealment_one_shot.md`.
- No new components.

## Completion conditions

The checklist exists, every item has an ID, cycle name, mode lean and link target, and Resume here names the next action. The index and ledger link to the record.

## Concepts touched

None. `railspike-dev` keeps no concept inventory, and a coordination record adds no product concept.

## Verification and recovery plan

- Local link check over the changed files.
- `git diff --check`.
- Scope check: only the four paths above changed.
- Recovery: delete the branch.
- Runtime checks: inapplicable, since no code or site changes.

## Starting revisions and branch

- `railspike-dev` `dd45cb9` (`main`); branch `feat/website-refresh-checklist`
- `railspike` `50a4a79` (`main`); `feat/v0.7.0-beta.2` at `4c0072b`
- `rlspk.github.io` `189733b` (live)

Planning commit: `f16163d` (confirmed with Git before the checklist was written).

## Study history

| Checkpoint (UTC) | Estimate | Scope, rater and reason |
| --- | ---: | --- |
| 2026-11-30 — Intake | 0.15 | One coordination document plus index and ledger rows. Exposed rater: I wrote the gap list and the proposal. Single Claude rater, R1/P2. |
| 2026-11-30 — Execution entry | 0.15 | Reaffirmed. |
| 2026-11-30 — Closeout (retrospective scope) | 0.15 | Delivered as scoped; not measured labor. Maintainer fit/acceptance pending. |

## Execution history

- 2026-11-30: Record created before the checklist; planning commit `f16163d`.
- 2026-11-30: Wrote `docs/plans/website_refresh_checklist.md` with four items, the decisions from the doc notes in the maintainer's words, four open questions and two later candidates. Added the ledger row.
- 2026-11-30, addition: open question 4 (does "multiple blogs" mean several posts). It came from the doc notes, not from my earlier list of three.

## Outcome

The checklist exists and names the next item. It approves nothing; items 1–4 each need their own authorization. Open questions 1–3 from the proposal are recorded unanswered.

## Verification

- Passed: link check over the repository. No broken links in changed files; the 112 reported links are the existing historical baseline.
- Passed: `git diff --check`.
- Passed: scope check. Only the checklist, this record, its debug log, `docs/plans/README.md` and the ledger changed.
- Inapplicable: runtime and site checks, since nothing outside `railspike-dev` changed.

## Final review

The diff has no duplicate records. Every item has an ID, a cycle name, a mode lean, an estimate and a pending link. The checklist cites the template's branch because the template is not on `main`.

## Commit/merge/publication status

Completion commit: pending at writing; its hash is reported in the handoff. Branch `feat/website-refresh-checklist` is local and unpushed. No PR, merge or publication.

*— Claude · 2026-11-30 UTC · Model: claude-opus-5-5*
