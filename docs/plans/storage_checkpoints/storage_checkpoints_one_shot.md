Cycle: `storage_checkpoints`; Mode: one-shot; Record/index: this file, [plan index](../README.md)
Debug mode: enabled (host marker present)
Effort study: `railspike-effort` / `railspike/storage_checkpoints`; [standing enrollment and ledger](../../research/effort_estimation/collection.md)
Extended estimates: enabled

**Cycle estimate: 0.25**

Storage changes: none. This cycle changes product instruction text only.

Status: implemented; product PR open for review; next permitted action: maintainer merge.

## Original request

"please make the pr to railspike, note that we've changed it since then" (maintainer, 2026-12-13). That refers to the upstream half of v3 cycle `schema_change_visibility` (gulkily/v3 #556, merged). On 2026-12-04 the maintainer chose "v3 now, upstream later" for these four suggested instruction changes:

- In `implementation_standards.md`, replace "where possible" with a requirement: any new column, table or index must name the existing fields checked and say why they can't serve, and a column for a single attribute or a single tag isn't allowed when generic tag data covers it.
- In the Step 3 template, add a required Storage changes line (or "none") that the approver sees, so a schema change is never hidden in a stage's expected changes.
- In Step 4, count any schema difference from the approved plan as a plan change that needs renewed approval, not just a note.
- In CONTRIBUTING, add one sentence to the read-model section saying the procedure is how to make a justified change, not permission to make one.

He also said "we should make it highly visible that we're updating schema."

## Understood intent

Bring the generic parts into Railspike so every host gets them. "We've changed it since then" applies in two directions, and the PR says so:

- **Railspike changed since 2026-12-04.** Product `73372a7` (2026-12-13, planned in v3 `open_cycles`) commits each planning step when it is written and records approval in a `Status:` line. The storage checkpoints are written against that: the `Storage changes:` line sits beside the `Status:` line, and an approval covers only the storage the step names.
- **v3 went first and is more specific.** v3's version (AGENTS.md "Read-model schema changes are loud", CONTRIBUTING, `ReadModelSchemaVersionTest`) is unchanged since #556. Railspike gets the generic rules. The v3-specific pieces stay in v3: the `⚠ Schema N:` PR title, the fingerprint test, and the CONTRIBUTING "procedure is not permission" sentence (v3's own read-model section). Railspike only says hosts may add such pieces.

## Authorization

From the maintainer in chat, 2026-12-13: make the PR to rlspk/railspike. Railspike's CONTRIBUTING asks for an issue or discussion before a material workflow change. The maintainer's direct request stands in for that. Excluded: merging, tagging a release, editing the v3 vendored copy or v3's bridge sentence, and website changes.

## Outcome and work type

Documentation only, in the product. Allowed product files:

- `RAILSPIKE.md`: a new `### Storage changes` section under Planning Artifacts, and the matching Key Rules line
- `docs/workflow/implementation_standards.md`
- `docs/workflow/step1_solution_assessment.md`
- `docs/workflow/step3_development_plan_do.md`
- `docs/workflow/step3_development_plan_after.md`
- `docs/workflow/step4_implementation_do.md`
- `docs/workflow/one_shot.md`

Allowed records here: this record, its debug log, the plan index and the effort ledger row.

Reader outcome: an agent following Railspike in any host can't add, change or remove stored data without the approver seeing it in the plan and approving it. Any unplanned storage stops implementation until approved again.

## Approach and risks

The rule is defined once, in `RAILSPIKE.md#storage-changes`. Each step file adds one short pointer where the agent acts on it. Nothing is restated.

- **Over-reach into non-database hosts.** "Schema" means little to a static site. Mitigation: define storage broadly (database tables, columns, indexes, stored record or file formats that other code reads) and make `none` the normal answer.
- **Conflict with Step 1's "no implementation details" guardrail.** Mitigation: Step 1 names storage at a high level ("adds a stored flag for X"), not as DDL.
- **Duplication.** Mitigation: the step files link to the section, and the final diff review checks for restated rules.

## Reuse decisions

- `implementation_standards.md` already has the "use existing models/fields instead of schema changes where possible" clause. It is replaced, not supplemented.
- `RAILSPIKE.md` Key Rules already says "Prefer solutions that avoid database migrations". That line now points to the section.
- One-shot boundary rules (line 35, "If work exceeds the boundary, stop dependent implementation") and Step 4's "changed scope still needs renewed approval" already exist. The new text names storage drift as an instance of them and adds no new mechanism.
- The approval `Status:` line from `73372a7` is reused as is.

## Completion conditions

The PR is open against `rlspk/railspike` `main`, the links check passes, and the git-workflow check passes. A host syncing the release gets the rule in every step it reads. v3 can then drop its AGENTS.md bridge sentence ("Until Railspike itself carries these checkpoints…"), which is follow-up work in v3.

## Concepts touched

None. This is workflow instruction text.

## Verification and recovery plan

- `python scripts/check-markdown-links.py ../railspike` and the Perl/Node equivalents.
- `bash scripts/check-railspike-git-workflow.sh ../railspike`.
- `git diff --check`, and a review of the authorized file scope.
- Runtime, UI, deployment and release checks are inapplicable (instruction text, no release cut).

Starting revisions and branch: product `a60ce65` on `feat/storage-checkpoints`; dev `7c27d5f` on `plans/storage-checkpoints`.
Planning commit: `03a9047` (dev), before any product edit.

## Dated execution history

- 2026-12-13: planned (`03a9047`).
- 2026-12-13: implemented in product `6c2ea71` on `feat/storage-checkpoints`. `RAILSPIKE.md` has the new `### Storage changes` section under Planning Artifacts (between the plan navigation template and Agent attribution) and a revised Key Rules line. One-line pointers were added to `implementation_standards.md`, Step 1 (per-option line), Step 3 Do (line beside `Status:`; stages may not exceed it), Step 3 After (repeat it in the approval request), Step 4 Do (unnamed storage is changed scope; each stage summary lists its storage) and `one_shot.md` (template line beside `Status:`; unnamed storage exceeds the boundary).
- Correction during implementation: the first insert put the section between two paragraphs of the approval commit gate, which detached the gate's product/development paragraph. It was moved before Agent attribution, and the template line was moved beside `Status:` to match the section's wording.
- 2026-12-13, scope addition (pre-existing failure, fixed under the maintainer's standing rule that a check failing on the base commit is fixed as part of the work): the dev repo's own link check failed on `main` `7c27d5f` with all three runtimes. All 80 entries in `docs/maintainers/historical-link-baseline.txt` were stale, because `host_link_repair` (`1d28191`) pointed those links at GitHub. With an empty baseline every link resolves (293 files), so all entries were removed, keeping the two header comments. `REPOSITORY_SPLIT.md` says the list is now empty. Committed separately from the closeout.

## Outcome

Delivered as planned. The four v3 suggestions map as follows: implementation standards (requirement, not "where possible"); Step 3 storage line seen by the approver (plus Step 1 and one-shot); Step 4 drift needs renewed approval. The CONTRIBUTING sentence stays v3's own, since Railspike has no read-model section. Host-specific markers are left to hosts by one sentence.

Follow-up outside this cycle: after a release containing `6c2ea71` is synced into v3, drop v3's AGENTS.md bridge sentence ("Until Railspike itself carries these checkpoints…") and keep the v3-specific rules.

## Verification

- `python3 scripts/check-markdown-links.py ../railspike`, `perl …pl`, `node …mjs`: passed, 19 Markdown files, local links valid.
- `bash scripts/check-railspike-git-workflow.sh ../railspike`: passed.
- `git diff --check` (product): passed. File scope: the seven allowed product files only.
- Dev self-check, `check-markdown-links.{py,pl,mjs} . docs/maintainers/historical-link-baseline.txt`: failed on base `7c27d5f` (80 stale entries, exit 1 in all three); passes after the fix (293 files, exit 0 in all three).
- Runtime, UI, deployment and release checks: inapplicable (instruction text; no release cut).

## Final review

Diff read in full. The rule is stated once (`RAILSPIKE.md#storage-changes`), and each step file adds only the action at that point plus a link. No concepts touched.

Commit/merge/publication status: dev `03a9047` plus this closeout on `plans/storage-checkpoints`; product `6c2ea71` on `feat/storage-checkpoints`, PR open, not merged; no release.

## Study history

- 2026-12-13 intake and execution entry **0.25**, R1/P2, single exposed Claude rater (wrote the v3 root-cause findings and the v3 rules).
- 2026-12-13 closeout: retrospective scope assessment **0.20**; delivered scope matches the plan. Maintainer judgment pending.

Attribution: Claude, 2026-12-13 UTC.
