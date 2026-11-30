# website_refresh_checklist debug log

## 2026-11-30T05:40Z — One-shot closeout
*— Claude · 2026-11-30 UTC · Model: claude-opus-5-5*

Necessary/useful instructions
- `docs/workflow/epic_checklist.md`, Rules ("Writing the checklist is a documentation-only one-shot"): settled the mode at once, so no mode question was needed. Retain.
- `docs/workflow/epic_checklist.md`, Template: gave the section order directly. Retain.
- `docs/workflow/one_shot.md`, Planning commit gate: produced a real pre-checklist commit. Retain.

Redundant/unnecessary instructions
- `docs/workflow/one_shot.md`, Concepts touched: required for a coordination record in a workspace with no concept inventory; answered "none". Consider exempting epic checklists.

Inapplicable instructions
- `docs/workflow/one_shot.md`, Execution and evidence (runtime verification): no code or site changed.

Uncertain assessments
- The epic rules live only on `feat/v0.7.0-beta.2`, while `railspike-dev` work otherwise follows `main`. The instructions don't say which product revision a development cycle should follow when it uses an unmerged feature. I used the branch and named it in the checklist.
