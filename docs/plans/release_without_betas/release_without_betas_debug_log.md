# release_without_betas debug log

## 2026-12-04T09:26Z — One-shot closeout
*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*

Necessary/useful instructions
- `docs/maintainers/RELEASES.md`, version confirmation: stopping after preparation turned a generic "please continue" into an explicit "Confirm v1" before the tag. Retain.
- `RELEASES.md` step 4, check the peeled commit before pushing: the handed-over commands carried the check, and the readback confirmed it. Retain.

Redundant/unnecessary instructions
- No supported findings.

Inapplicable instructions
- `docs/workflow/one_shot.md`, "Establish a feature branch before writing the plan": the host develops in line on `main`.

Uncertain assessments
- `RELEASES.md` step 5 names `gh release create --verify-tag`, which needs a newer `gh` than the maintainer's 2.4.0. `gh api` with `make_latest=true` worked. The procedure could name that fallback; left as a note, not changed in this cycle.
- Claude's session can create but not push tags (HTTP 403 from the git proxy), for the second release in a row. The procedure has no step for handing publication to the maintainer.
