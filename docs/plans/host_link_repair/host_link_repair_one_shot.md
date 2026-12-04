Cycle: `host_link_repair`; Mode: one-shot; Record/index: this file, [plan index](../README.md)
Debug mode: enabled (host marker present)
Effort study: `railspike-effort` / `railspike/host_link_repair`; [standing enrollment and ledger](../../research/effort_estimation/collection.md)
Extended estimates: enabled

**Cycle estimate: 0.25**

Status: complete, on `railspike-dev` `main`; next permitted action: none for this cycle.

## Original request

At the close of `handoff_prompt_refinements`, Claude reported that the whole-repository link check fails with 112 links that predate that cycle, and asked whether to fix them as a one-shot using GitHub links. The maintainer replied: "yes, please fix them as one-shot right after this, use github for now."

## Authorization

2026-12-04, from the maintainer in chat. Scope: make `python3 scripts/check-markdown-links.py .` pass in `railspike-dev` by rewriting broken local links. Where the target exists on GitHub, link to it there. Excluded: changing what any record says, product or site changes, pushing to anything but `main` (in-line), tags and releases.

## Outcome and work type

Documentation-only. Allowed files: the `railspike-dev` Markdown files the link check names (about seven: `docs/research/railspike_paper/evidence.md`, `docs/research/effort_estimation/report.md`, `docs/research/durable_handoffs/evidence.md`, `docs/plans/mermaid_diagram_conditions_analysis.md`, two `installation_process_improvements` plans, `railspike_paper` Step 1), this record, its debug log, the plan index and the ledger. Reader outcome: every link in the repository opens something.

## Approach and risks

Map each broken link to the repository it came from (v3, product, others), check that the path exists on that repository's default branch, and point the link at its GitHub `blob/main` URL. Change only the link target; keep link text and surrounding words.

- **Target not on GitHub.** Files on the maintainer's machine (`installation_log.txt`, `railspike.txt`) or deleted plans have no URL. Early check: verify every mapped path before editing. Mitigation: turn the link into plain code text naming the file, so the record keeps where it was, and list each one here.
- **Changing records.** Evidence and research files are records. Mitigation: target-only edits, checked by a diff that shows no text change outside link targets.
- **Moving targets.** `main` URLs can break later if files move. Accepted "for now", per the request.

## Reuse decisions

`scripts/check-markdown-links.py` is the check; no new tool. Repository identities come from the records' own source tables (for example `v3/docs/plans/…` in `evidence.md`).

## Completion conditions

The host link check passes with zero broken links; every new URL resolves to a file on its repository's default branch; the diff touches only link targets. Correction path: a later commit on `main`. Handoff: this record's closeout.

## Concepts touched

None.

## Verification and recovery plan

Host link check before and after; a scripted check that each new GitHub path exists in a fresh clone of its repository; a diff check that only link targets changed; `git diff --check`. Runtime, website, deployment and release checks are inapplicable.

## Starting revisions and branch

`railspike-dev` `main` at `ab8b585`; in-line, no branch.

Planning commit: `56d1481` (confirmed before any link edit).

## Dated execution history

- 2026-12-04T08:00Z: record written. The 112-link count and the rough split (91 in the paper evidence, 12 in the effort report, 5 in the mermaid analysis, 4 others) were seen before intake, during `handoff_prompt_refinements` Stage 3.

- 2026-12-04T08:10Z: mapped every broken link with a script that resolves each link from the file it was written in. Excerpts in the paper evidence file resolve against their own `- Repository:`/`- Path:` source, not the evidence file. Each target was checked against a fresh file list of its repository's default branch: `gulkily/v3` `main`, `gulkily/fdp` `master`, `rlspk/railspike` `main`, `rlspk/railspike-dev` `main`. Railspike plans captured from the old product layout now live in `railspike-dev`.
- 2026-12-04T08:15Z, correction: the first dry run matched two FDP Step 4 links by file name to Railspike files inside v3, the wrong documents. The cause was a missing `docs/fdp/` submodule prefix; with it added, they point to `gulkily/fdp`. The only remaining name matches are the `startup_dependency_recovery` files, which the evidence file's own "Post-capture source movement" note says moved into that folder.
- 2026-12-04T08:20Z: applied. 109 links now point to GitHub. Three links to `installation_log.txt` and `railspike.txt` became plain text, because those files are on the maintainer's machine and in no repository or tag.
- Discovery, not fixed (outside the request): `installation_process_improvements_failure_modes_checklist.md` links `../../../README.md#installation-checks`. Written in the product, it now resolves to this repository's README, which has no such heading. The checker doesn't test anchors. Left for a follow-up. Fixed 2026-12-04 in follow-up one-shot [readme_anchor_link](../readme_anchor_link/readme_anchor_link_one_shot.md).
- Note: the paper evidence appendix is a frozen copy of its sources. Only link targets in it changed; its text, and the source hashes it records, are untouched.

## Study history

- Intake 2026-12-04T08:00Z: **0.25**, single exposed Claude rater, R1/P2. Exposed to the link count and categories above; no target mapping done yet.
- Execution entry: not recorded separately. The intake was written together with the full plan, just before the planning commit, so no separate reaffirmation was made. Recorded as missed, not backfilled.
- Closeout 2026-12-04T08:25Z, P3: **Retrospective scope assessment: 0.25.** Fit judgment (implementing Claude agent): comfortable for one cycle. Acceptance: on `main` in line, no merge; the acceptance rule has no in-line case.

## Outcome

All 112 broken links fixed: 109 point to the file on GitHub, 3 name a local file in plain text. Limitation: `main`/`master` URLs break if those files move ("for now", as asked).

## Verification

- Passed: `python3 scripts/check-markdown-links.py .` checks 279 files with no broken links (112 before).
- Passed: every new URL's path is in its repository's default-branch file list (script, zero unresolved).
- Passed: a line-by-line comparison with link targets masked shows no other text change, except the three local-file links.
- Passed: `git diff --check`.
- Inapplicable: runtime, website, deployment, release; anchors are not checked by the tool.

## Final review

Seven files changed, 59 lines, all link targets; no duplication; within the authorized files. No concepts touched.

## Commit/merge/publication status

Planning `56d1481`; completion commit pending at writing, then on `main` and pushed. No tag or release.

*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*
