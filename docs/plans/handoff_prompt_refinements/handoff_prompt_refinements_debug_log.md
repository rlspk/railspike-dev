# handoff_prompt_refinements debug log

## 2026-11-30T16:45Z — Step 1
*— Claude · 2026-11-30 UTC · Model: claude-opus-5-5*

Necessary/useful instructions
- `RAILSPIKE.md`, Handoff prompts: the nine named items are the evidence for "prompts run long", so the rule was the main input. Retain.
- `docs/workflow/epic_checklist.md`, "Each cycle's first artifact links back to the checklist": gave the epic line in the header. Retain.
- `docs/workflow/step1_solution_assessment.md`, Original Query: the request was only "please next step" plus answers to other items; preserving it made clear the scope comes from the checklist. Retain.

Redundant/unnecessary instructions
- No supported findings.

Inapplicable instructions
- `docs/workflow/step1_solution_assessment.md`, the /new reminder: discussion before this Step 1 was checklist maintenance, but the cycle had not started. Treated as prior discussion and included it once.

Uncertain assessments
- The epic checklist lives on an unmerged branch, while the item's plans should link back to it and to concept entries that exist only on `main`. `epic_checklist.md` doesn't say which branch an item's plans start from when the checklist isn't on `main` yet. Draft links assume a base with both.
- The intake estimate came from the checklist, written by another cycle. The effort rules don't say whether an epic item's estimate counts as that item's intake. Recorded it as intake with exposure disclosed.

## 2026-12-04T08:00Z — Step 2
*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*

Necessary/useful instructions
- `RAILSPIKE.md`, approval commit gate: organizing into the folder and committing approved Step 1 before drafting kept the unapproved Step 2 out of `9998351`. Retain.
- `docs/workflow/step2_feature_description.md`, documentation-only scope must name allowed files: listing the product files exposed that the PR ban may sit in more than one sentence, which became a risk. Retain.

Redundant/unnecessary instructions
- No supported findings.

Inapplicable instructions
- `RAILSPIKE.md`, directory rule "create the host feature branch" at the first approval: the host's `AGENTS.md` now develops in line, so the approval commit went on `main`. The product rule has no in-line host case.
- `docs/workflow/step2_feature_description.md`, Known user or environment: no user or environment was named.

Uncertain assessments
- The host `AGENTS.md` still held a semver and beta-series paragraph after the Nov 30 rewrite; found on reload and removed in `d48a878`. Nothing in the rewrite flow prompted a search for leftovers.

## 2026-12-04T08:10Z — Step 3
*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*

Necessary/useful instructions
- `docs/workflow/step3_development_plan_do.md`, Completion Contract for documentation-only work: naming the allowed files showed Step 1 and the epic checklist already link the rule, cutting the new links from six to four. Retain.
- Step 2's "earliest check" for conflicting PR rules: running it before planning found one sentence, so the risk became a recheck rather than an open question. Retain.

Redundant/unnecessary instructions
- No supported findings.

Inapplicable instructions
- `docs/workflow/step3_development_plan_do.md`, known-user replay stage: no user or environment was named. The Stage 3 replay serves the reader outcome instead.

Uncertain assessments
- The replay needs the maintainer to paste a prompt into a new chat. The workflow has no rule for a check that only the maintainer can run, so Stage 3 marks it pending until reported.

## 2026-12-04T08:45Z — Step 4
*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*

Necessary/useful instructions
- `docs/workflow/step4_implementation_do.md`, stage boundary protocol: one product commit and one summary commit per stage kept each stage's evidence next to its product hash. Retain.
- Step 3's README/template comparison: diffing the example against the rule showed both share their last two lines exactly. Retain.

Redundant/unnecessary instructions
- No supported findings.

Inapplicable instructions
- `docs/workflow/step4_implementation_before.md`, "Establish the product feature branch before product edits": the host develops in line, so product edits went on `main`. The product has no in-line case.
- `docs/workflow/step4_implementation_after.md`, acceptance "only from a merge into the host's main branch or a published release": in-line work reaches `main` without a merge. Recorded as on `main`, not as accepted.

Uncertain assessments
- The whole-repository host link check fails with 112 old links. The maintainer's standing rule is to fix failures we find that predate our changes, but these sit outside the approved files and need a format choice, so they were logged and asked about rather than fixed.
- The replay can only be run by the maintainer; the cycle reports it pending.
