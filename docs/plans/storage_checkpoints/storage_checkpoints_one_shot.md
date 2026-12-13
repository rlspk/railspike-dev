Cycle: `storage_checkpoints`; Mode: one-shot; Record/index: this file, [plan index](../README.md)
Debug mode: enabled (host marker present)
Effort study: `railspike-effort` / `railspike/storage_checkpoints`; [standing enrollment and ledger](../../research/effort_estimation/collection.md)
Extended estimates: enabled

**Cycle estimate: 0.25**

Storage changes: none. This cycle changes product instruction text only.

Status: planned; implementation not started; next permitted action: product edits on `feat/storage-checkpoints`.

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
Planning commit: pending.

## Dated execution history

- 2026-12-13: planned.

Attribution: Claude, 2026-12-13 UTC.
