Cycle: `readme_anchor_link`; Mode: one-shot; Record/index: this file, [plan index](../README.md)
Debug mode: enabled (host marker present)
Effort study: `railspike-effort` / `railspike/readme_anchor_link`; [standing enrollment and ledger](../../research/effort_estimation/collection.md)
Extended estimates: enabled

**Cycle estimate: 0.05**

Status: planned; next permitted action: edit the one link.

## Original request

`host_link_repair` recorded a discovery it left for a follow-up: `installation_process_improvements_failure_modes_checklist.md` links `../../../README.md#installation-checks`. The plan was written in the product, so the link now opens this repository's README, which has no such heading. The maintainer chose on 2026-12-04: "GitHub URL, one-shot now".

## Authorization

2026-12-04, from the maintainer in chat. Scope: point that one link at the product README section on GitHub. Excluded: any other text change, product or site changes, pushing to anything but `main` (in-line), tags and releases.

## Outcome and work type

Documentation-only. Allowed files: the failure-modes checklist, this record, its debug log, the plan index, the ledger, and the `host_link_repair` record's discovery line (to name its outcome). Reader outcome: the link opens the "Installation checks" section of the product README.

## Approach and risks

Replace the target with `https://github.com/rlspk/railspike/blob/main/README.md#installation-checks`, matching the GitHub links `host_link_repair` used in the same sentence.

- **Heading moves.** A `main` URL breaks if the heading is renamed. Accepted "for now", as in `host_link_repair`.

## Reuse decisions

The URL form from `host_link_repair`; `scripts/check-markdown-links.py` for the link check. No new tool.

## Completion conditions

The heading `## Installation checks` exists in product `main` `README.md`; the link points there; the host link check passes; the diff changes only the link target. Correction path: a later commit on `main`. Handoff: this record's closeout.

## Concepts touched

None.

## Verification and recovery plan

Confirm the heading in a fresh product clone at `main`; host link check; diff review; `git diff --check`. Runtime, website, deployment and release checks are inapplicable.

## Starting revisions and branch

`railspike-dev` `main` at `ea13ac3` plus the open-question commit; product `main` at `62b3c94`. In-line, no branch.

## Study history

- Intake 2026-12-04, **0.05**, single exposed Claude rater, R1/P2. Exposed to the one-link discovery and the product heading. Execution entry: reaffirmed at the planning commit, 0.05.

*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*
