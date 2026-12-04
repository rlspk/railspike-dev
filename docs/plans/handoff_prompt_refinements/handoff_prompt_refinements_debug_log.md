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
