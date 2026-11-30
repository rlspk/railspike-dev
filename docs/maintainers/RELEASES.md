# Releases and Versioning

Railspike releases use one number, `vN`, such as `v1` or `v2`. Each release is the next whole number after the last one. There are no betas, pre-releases, patch or minor numbers. Adopted 2026-11-30, when the maintainer asked to "just have releases" and "keep a simple 1-number version number".

Earlier tags (`v0.2.0-beta.1` through `v0.7.0-beta.2`, and stable `v0.6.1`) stay as they are. Never move or reuse a published tag. The first one-number release still needs its exact number confirmed.

**Version confirmation (required).** For every release, complete candidate verification and release-note preparation, then propose the exact version and stop for explicit user confirmation before creating any tag or publishing a release. A generic request to mint a release, or permission to merge, does not confirm the exact version. Record the confirmed version and approval in the release evidence. If the proposed version changes, obtain fresh confirmation; do not ask again for an unchanged version already explicitly confirmed for that publication.

Current ownership: releases and tags belong to `rlspk/railspike`; development records/checks live in `rlspk/railspike-dev`; the website is `https://railspike.dev/`. The rename note below is historical; current installation is a reviewed copy by default, with submodules on explicit request.

Publish an annotated Git tag `vN` on a verified commit of product `main`, after the README links, examples, and Markdown checks pass. Signing is optional until a maintainer signing identity is established; an unsigned annotated tag is permitted. Record whether the tag is signed, its object ID, and the exact product commit ID. An unsigned tag identifies a revision but does not provide cryptographic signer authentication. Create a GitHub release from that tag with a concise list of workflow changes and any migration note, and mark it Latest. Consumers pinned through a submodule choose when to update; they should review release notes before updating.

## Where development happens

We develop in line, the way v3 does. Plan in `~/railspike-dev`, then edit the product files in `~/railspike`. Work lands on each repository's `main` when it is reasonably done. A cycle may use a short feature branch, but it merges to `main` when the work is reasonably done, not at release time. An agent working from the development directory can edit `../railspike`; this is a workspace split, not a build or export pipeline.

| Checkout | What belongs here |
| --- | --- |
| `~/railspike-dev` | Plans, debug logs, research, test scripts, verification records, and release notes. |
| `~/railspike` | The shipped workflow instructions, welcome, user documentation, and license. Make and review product changes here. |
| `~/rlspk.github.io` | Website source and assets. |

Do not maintain a second copy of the product files in `railspike-dev` and copy it over at release time. Product `main` holds the latest reasonably done work; a release tags a verified commit of it. Merging to `main` does not publish a release. The default install resolves `main`, so merged work reaches new installs before it is tagged. Development-tool changes are made directly in `railspike-dev`.

Keep each repository's changes in its own commits. Store the feature summary in `railspike-dev` and record the corresponding product or website commit IDs. Retain the Railspike planning approvals and stage-commit requirements.

## Publishing a product update

1. Plan the change in `railspike-dev`; implement the approved product changes in `railspike`, on `main` or a short branch. Keep plans, logs, and tooling out of the product tree.
2. Run the product checks from `railspike-dev`, review the changes, and make sure they are on `rlspk/railspike`'s `main`. Commit the associated development records separately. Publish any development evidence linked from the release notes before releasing.
3. Check out the merged product revision and verify it before tagging. From a clean product checkout, the following brings local `main` up to date; if local `main` does not yet exist, `git switch main` normally creates it from `origin/main`.

   ```bash
   cd ~/railspike
   git fetch origin --tags
   git switch main
   git pull --ff-only origin main
   git status --short
   git log -1 --oneline

   cd ~/railspike-dev
   python scripts/check-markdown-links.py ../railspike
   bash scripts/check-railspike-git-workflow.sh ../railspike
   git -C ../railspike diff --check
   ```

   Resolve failures and confirm the product checkout is clean. When shared checker behavior changes, also run all three runtime variants as documented in the [development README](../../README.md#checks). For installation or source-migration changes, run the repository-separation fixture documented there against the published candidate revision. These checks do not require copying development files into the product.

4. Choose the version using the policy above and write release notes in `railspike-dev` describing user-visible changes, compatibility, any migration steps, and signing status. Tag the exact product commit that passed verification with an annotated tag. For example, **only if `v1` is the chosen, unused version**, create an unsigned annotated tag:

   ```bash
   cd ~/railspike
   git -c tag.gpgSign=false tag -a v1 HEAD -m "Railspike v1"
   git cat-file -t refs/tags/v1
   git rev-parse refs/tags/v1
   git rev-parse 'refs/tags/v1^{commit}'
   git push origin v1
   ```

   Before pushing, confirm the object type is `tag` and the peeled commit matches the reviewed commit on published `main`; record both object IDs. If using an established maintainer signing key, use `git tag -s -u <fingerprint>` instead and require `git tag -v` to pass before pushing. Do not reuse or move a published tag; publish a new version for corrections. If publication is interrupted, inspect the remote tag and release before retrying.

5. In **`rlspk/railspike` → Releases**, create a release using the existing tag and the prepared notes. Review it before publishing. See [GitHub's release instructions](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository). If using the CLI, authenticate it separately and use `gh release create --verify-tag` so it requires the already-pushed tag; see the [CLI reference](https://cli.github.com/manual/gh_release_create).

Tags and releases belong to the product repository. Copied installations and submodule pins do not update automatically: consumers deliberately review and update their installed revision using the product README. Website updates are committed to `rlspk.github.io`; its configured Pages deployment publishes changes to `main` independently of product tags.

## Historical Railspike rename note (unreleased at the time)

Feature Development Process (FDP) is now Railspike. This is a breaking rename with no backwards compatibility: the maintainer is the only known user. The canonical repository is `gulkily/railspike`, host installations use `docs/railspike`, the main instructions are `RAILSPIKE.md`, and per-step instructions live in `docs/workflow/`. The agent shorthand is `@railspike`; select `@RAILSPIKE.md` when available. Legacy entrypoints and aliases are not provided.

The four-step workflow and approval rules are unchanged. Installation remains one `git submodule add` command. An agent handles Git updates, outlines the changes, and asks whether to commit the pointer or leave it for review. The proposed `rsp` utility was abandoned.

Publish the first release only after the rename and GitHub Pages website are ready. Version selection, the signed annotated tag, and GitHub release are follow-up work; no release is declared by this note.
