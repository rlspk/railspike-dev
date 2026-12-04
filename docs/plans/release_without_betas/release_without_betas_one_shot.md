Cycle: `release_without_betas`; Mode: one-shot; Record/index: this file, [plan index](../README.md)
Debug mode: enabled (host marker present)
Effort study: `railspike-effort` / `railspike/release_without_betas`; [standing enrollment and ledger](../../research/effort_estimation/collection.md)
Extended estimates: enabled
Epic: item 2 of the [website refresh checklist](../website_refresh_checklist.md).

**Cycle estimate: 0.30**

Status: complete; `v1` published 2026-12-04 and marked Latest; next permitted action: none for this cycle.

## Original request

Website refresh item 2: replace the beta and pre-release policy with plain one-number releases, update the README upgrade text, and ship the beta.2 work plus item 1 as one release on `main`. The maintainer chose the number `v1` on 2026-12-04 (open question 1) and said "go ahead please" after Claude offered to prepare it and stop before tagging.

## Authorization

2026-12-04, from the maintainer in chat: prepare the `v1` release. Under `AGENTS.md` and `RELEASES.md`, creating the tag and publishing the release need a separate explicit confirmation of the exact version after preparation. This session's prompt also excludes tags and releases. Excluded: product edits, force-pushes, host upgrades.

## Outcome and work type

Release preparation, documentation only. Allowed files: this record, its debug log, [the v1 release notes](../../maintainers/releases/v1.md), the plan index, the epic checklist and the ledger. Reader outcome: a maintainer can tag and publish `v1` from verified notes, and a user reading the release knows what changed since `v0.6.1` and `v0.7.0-beta.2`.

## Approach and risks

The policy (`RELEASES.md`, `AGENTS.md`, 2026-11-30) and the README text (product `f03e312`) were already done, so this cycle verifies the candidate and writes the notes.

- **Wrong candidate.** Tagging a commit other than the verified one. Mitigation: notes name the full commit ID; the tag commands check the peeled commit before pushing.
- **Tag permissions.** For `v0.7.0-beta.2` the Claude session could not push tags or create releases (HTTP 403), and the maintainer did it locally. Mitigation: hand over exact commands.

## Reuse decisions

The `RELEASES.md` procedure and the `v0.7.0-beta.2` notes and publication record formats. No new tool.

## Completion conditions

Candidate checks pass on product `main`; `v1` is unused; notes are written and committed; the maintainer confirms the exact version; the tag and release exist and read back; a publication record is committed. Correction path: a new version, never a moved tag. Handoff: this record.

## Concepts touched

None.

## Verification and recovery plan

From `railspike-dev`: product link check, Git workflow fixture, whitespace check from `v0.7.0-beta.2` to the candidate, a clean product checkout, and `git ls-remote` showing no `v1`. After publication: remote tag type, peeled commit and release readback.

## Starting revisions and branch

Product `main` `62b3c94816a284c2dd10df61afcdfe85416c5d36`; `railspike-dev` `main` `07b81e9`. In-line, no branch.

## Dated execution history

- 2026-12-04: candidate verified on product `main` `62b3c94` (clean checkout, equal to `origin/main`). Product links pass (19 files); Git workflow fixture passes; whitespace check from `v0.7.0-beta.2` passes; no `v1` tag on the remote. Nine product files changed since `v0.7.0-beta.2`. Notes written. Stopped for version confirmation.
- 2026-12-04: the maintainer confirmed "Confirm v1" (tag `v1` on product `main` `62b3c94`, release marked Latest), in answer to the exact proposal. This lifts the session prompt's "no tags, releases" for this publication only.
- 2026-12-04: re-checked `origin/main` = `62b3c94` and no remote `v1`. Created the unsigned annotated tag locally (object `39493eebd203f08b60b8196e6a3ab468a3c167a5`, type `tag`, peeled `62b3c94`). The push was refused by the session's git proxy with HTTP 403, twice, as for `v0.7.0-beta.2`. Not routed around. Handed to the maintainer to tag and publish locally; the local Claude tag was never published.
- 2026-12-04T09:24Z: the maintainer pushed annotated tag `v1` (object `9fa71d2`, tagger Ilya Gulko, unsigned) and, because `gh` 2.4.0 lacks `--verify-tag`, created the release with `gh api` (`make_latest=true`). Release `468931659`.
- 2026-12-04T09:26Z: verified. Remote tag type `tag`, peeled `62b3c94`; `releases/latest` is `v1`, not draft or pre-release; body matches the notes except a trailing newline. [Publication record](../../maintainers/releases/v1-publication.json).

## Study history

- Intake 2026-12-04, **0.30** from the epic checklist (exposed), single exposed Claude rater, R1/P2. Scope now narrower than at checklist time: the policy and README parts landed earlier. Execution entry: reaffirmed 0.30 with that exposure noted.
- Closeout 2026-12-04, P3: **Retrospective scope assessment: 0.20.** Lower than intake because the policy and README parts had landed before this cycle; the work was verification, notes and publication handling. Fit judgment (implementing Claude agent): comfortable for one cycle. Acceptance: **accepted by release** (`v1`).

## Commit/merge/publication status

Notes and record on `railspike-dev` `main`. Tag `v1` and release `468931659` published by the maintainer after Claude's tag push was refused (403). Marked Latest, replacing `v0.6.1`.

## Outcome

Railspike `v1`, the first one-number release, is published from product `main` `62b3c94` and marked Latest. It carries the `v0.7.0` beta work and item 1. Host installations were not updated.

## Verification

- Passed: product links (19 files), Git workflow fixture, whitespace from `v0.7.0-beta.2`, clean candidate checkout.
- Passed: remote `v1` is an annotated tag peeling to `62b3c94`; the Latest release is `v1`; its body matches the notes.
- Inapplicable: runtime, website and deployment checks. The tag is unsigned, so it carries no signer authentication.

## Final review

Within the allowed files plus the publication record, which `RELEASES.md` requires. No product edits. No concepts touched.

*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*
