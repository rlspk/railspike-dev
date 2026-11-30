# Railspike development guidance

Product changes belong in `../railspike`; development records belong here. Preserve unrelated local work. Follow the release policy in `docs/maintainers/RELEASES.md`. When a change spans the product and a consuming project's `AGENTS.md`, follow `docs/maintainers/cross-repo-changes.md`.

## Development style

Since 2026-11-30 we develop in line, the way v3 does. Work lands on `main` in each repository when it is reasonably done. A Railspike cycle may still use a short feature branch, but merge it to `main` when the work is reasonably done. Do not leave it waiting for a release. There are no betas, pre-releases or release branches. The maintainer's words: "develop in line and merge it to main when it's reasonably done."

Releases are plain tags on product `main` with one number, `vN`, each one higher than the last. See [RELEASES.md](docs/maintainers/RELEASES.md).

Before minting any release, finish preparation, propose the exact version number, and stop for the user's explicit confirmation before creating a tag or publishing. A generic request for a new release or a version increment is not confirmation of an exact version.

Never increment the major version unless the user specifically asks. Avoid incrementing the minor version unless the user specifically asks. Increment the revision (patch component) only for a new functionality addition. Continue the current beta series by changing its beta suffix when requested; workflow-contract changes alone do not authorize a major or minor increment.

## Continuing effort study

The maintainer enrolled every future Railspike cycle in the same `railspike-effort` data collection on 2026-10-21. Follow [the collection protocol](docs/research/effort_estimation/collection.md), retaining R1 and append-only score/scope histories. Collect independently of debug mode and include incomplete, paused and abandoned cycles. No per-cycle study selection question is needed. This authorizes collection, not implementation, uploads or release publication.
