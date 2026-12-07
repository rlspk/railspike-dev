# Website refresh checklist

Coordination record for bringing railspike.dev up to date with Railspike as it now works, and for the two product changes the site will show. It is not a Railspike artifact and approves no implementation. Each item is its own Railspike cycle. Requested by Ilya Gulko on 2026-11-30 ("please begin"). Approver: Ilya Gulko; no delegation.

Rules come from `docs/workflow/epic_checklist.md` on `railspike` `feat/v0.7.0-beta.2` (`4c0072b`). Since 2026-11-30 they are also on `railspike` `main` (`f09445c`, same tree as tag `v0.7.0-beta.2`). Written by the one-shot [website_refresh_checklist](./website_refresh_checklist/website_refresh_checklist_one_shot.md).

## Resume here

Next: item 3 `homepage_modes` at Step 4 (Step 3 approved 2026-12-06). Examples come from v3 (`gulkily/v3`, public). Item 4 is done: both posts are live on zenmemes.com under #railspikeblog, so item 3 links `https://zenmemes.com/tags/railspikeblog` as the blog. Items 1 and 2 are done: `v1` was published 2026-12-04 from product `62b3c94`. Work happens on `main` in each repository (in-line development since 2026-11-30; see `AGENTS.md`). Product base `railspike` `main` at `62b3c94` (tag `v1`). Site base `rlspk.github.io` `main` at `189733b`. This checklist and all earlier unmerged `railspike-dev` branches are merged into `main`. Last session: 2026-12-06.

## Reuse inventory

Read at `rlspk.github.io` `189733b`, `railspike` `50a4a79` and `4c0072b`, `railspike-dev` `dd45cb9`. Each item re-checks its own part before planning.

- `rlspk.github.io/index.html`: the Formatted/Markdown tab component (`.views`, `.tablist` and its keyboard script) can carry mode tabs. The copy-button script, the four-step `.line` block and the `<details class="reveal">` toggle are reusable as they are.
- `rlspk.github.io/slides/index.html`: a second plain HTML page with the same no-generator approach, a model for `blog/` pages.
- `railspike` `RAILSPIKE.md` on `feat/v0.7.0-beta.2`: the Handoff prompts section and the labeled draft commit. The README mentions handoff prompts only in its file tree.
- `railspike-dev/docs/maintainers/RELEASES.md`: the beta and pre-release policy that item 2 replaces.
- `railspike` `README.md`: upgrade text that tells users how to pick a beta tag.
- Example candidates: railspike-dev plans from after v0.6.1, such as `epic_checklists`, `plain_language_plans` and `homepage_uninstall_concealment`. v3 plans are probably better but not yet available in this session.

## Items

- [x] **1. `handoff_prompt_refinements`** (staged; estimate 0.35): shorter handoff prompts. They pre-allow cloning the repository, pushing the feature branch and opening a PR. They never allow a merge or a push to `main`. Fill in the places that still lack handoff prompts, starting with the README. Built on `feat/v0.7.0-beta.2`, now `railspike` `main` (2026-11-30). Plans: [Step 1](./handoff_prompt_refinements/handoff_prompt_refinements_step1_solution_assessment.md).
  - Status: built and on product `main` 2026-12-04 (`67865af`, `918c2cf`, `62b3c94`); replay passed 2026-12-04; released in `v1`
- [x] **2. `release_without_betas`** (one-shot; estimate 0.30): replace the beta and pre-release policy in `RELEASES.md` with plain releases. Update the README upgrade text to match. Ship the beta.2 work plus item 1 as one release on `main`, numbered `v1`. Creating the tag still needs explicit confirmation under `AGENTS.md`. Record: [one-shot](./release_without_betas/release_without_betas_one_shot.md).
  - Update 2026-11-30: `v0.7.0-beta.2` was published as a pre-release on 2026-11-24, and its work is on `main`. Item 2 is now the first plain release after it. Stable Latest is still `v0.6.1`.
  - Update 2026-11-30: the maintainer switched the project to in-line development with "a simple 1-number version number". The `RELEASES.md` and `AGENTS.md` part is done in `railspike-dev` `main`. Left: the product README upgrade text, which still describes beta tags, and the first one-number release.
  - Update 2026-12-04: the README upgrade text was already done on product `main` in `f03e312` ("Releases use one number, such as `v1`"), before item 1 started. Left: the first one-number release.
  - Status: done 2026-12-04. [`v1`](https://github.com/rlspk/railspike/releases/tag/v1) published from product `62b3c94` and marked Latest ([notes](../maintainers/releases/v1.md), [publication](../maintainers/releases/v1-publication.json)).
- [ ] **3. `homepage_modes`** (staged from Step 2; estimate 0.60): make the homepage the place to learn how Railspike works:
  - Mode tabs for Staged, One-shot and Handoff, each with two or three sentences and one real example. The staged example shows its estimate lines.
  - A sentence on the commit at each approval.
  - Fixes to the lines that are wrong: stability, submodule updates, the year count and the tool count.
  - A current-release link.
  - A link to the blog in place of the essay.

  The Handoff tab waits on item 2 reaching `main`. The examples wait on open question 2. Plans: [Step 2](./homepage_modes/homepage_modes_step2_feature_description.md), [Step 3](./homepage_modes/homepage_modes_step3_development_plan.md).
  - Status: Step 2 approved 2026-12-04; Step 3 approved 2026-12-06 (content committed as draft `3fe42c3`); Step 4 in progress
- [x] **4. `blog_posts`** (one-shot; estimate 0.35): plain HTML pages under `blog/` on railspike.dev. Post 1 is the intro essay, refreshed: about two years of work, ~15 tools, "proven reliable" in place of "stable", debug mode kept. Post 2 covers concepts, shared implementation standards, plan length goals and epics. Lands with or before item 3 removes the essay from the homepage. Record: [one-shot](./blog_posts/blog_posts_one_shot.md).
  - Update 2026-12-04: replanned by the maintainer: "let's use zenmemes.com to write blog posts for now, railspike can have a blog on it". The posts become ZenMemes threads, not pages under `blog/` on railspike.dev. The essay is already there as the thread "Introducing Railspike and the plan-prompt" (`thread-20261012202133-1c8a961d`, tagged #railspike). Open: the blog's address, who posts, and authorization (open question 5).
  - Status: done 2026-12-06. Both posts are live as "claude", tagged #railspikeblog: [post 1](https://zenmemes.com/threads/thread-20261207013737-082b963a), [post 2](https://zenmemes.com/threads/thread-20261207013751-b7bc0f15). The blog is `https://zenmemes.com/tags/railspikeblog`.
- MVP line: items 1–4.

## Decisions so far

From the maintainer's notes in the review doc, 2026-11-29:

- The homepage should be "maximum information absorption material".
- The essay moves to a blog: "maybe like a blog post in a new blog?" and "multiple blogs probably".
- Examples: "we need examples of each, perhaps as a selector/tabbed interface". The staged example should include estimation numbers.
- Debug mode may appear in public copy: "it's well tested enough now".
- Wording on stability: "it's not stable, but it's proven quite reliably".
- The commit sentence: "please make this sound really good".
- Betas: "do away with the beta system and just have releases".
- Handoff prompts: "keep working on them, especially shortening a bit maybe, and also pre-allowing things like clone repo and PR/push".
- Handoff prompts on the site as a separate small piece: "yes, please".
- No changelog: "i don't think we need the changelog yet".

From the maintainer, 2026-11-30:

- Example plans come from wherever Railspike is used, "probably v3, where it is used most".
- "Multiple blogs" means multiple posts on one blog.
- Develop in line, like v3: "develop in line and merge it to main when it's reasonably done". Merge everything made so far into `main`. Use "a simple 1-number version number".

From the maintainer, 2026-12-04:

- The blog lives on ZenMemes for now: "let's use zenmemes.com to write blog posts for now, railspike can have a blog on it".

## Open questions

1. ~~Does the beta.2 work (`4c0072b`) ship as plain `v0.7.0` (or `v0.7.0` with item 1 included)? Do release notes drop the beta exit criteria?~~ Superseded 2026-11-30: `v0.7.0-beta.2` is published, so the question is what comes after it. ~~Is the next release plain `v0.7.0`, with item 1 included? Is `v0.7.0-beta.2` the last beta? Do release notes drop the beta exit criteria?~~ Answered 2026-11-30: no more betas; releases use one number. ~~Still open: the first number (`v1`, or `v8` to continue from 0.7).~~ Answered 2026-12-04: `v1`. This picks the number; it does not confirm creating the tag. (item 2)
2. ~~Which example plans? Should I look in the v3 repo for recent plans written under the writing rules, with estimates? It needs to be attached to the session.~~ Answered 2026-11-30: "yes, anywhere railspike is used, probably v3, where it is used most." (item 3)
3. Should handoff prompts always pre-allow opening a PR, or only when the prompt says so? (item 1) Answered 2026-12-04 by approving item 1 Step 1: every handoff prompt allows a PR by default, and the user can delete it from a prompt.
4. ~~Does "multiple blogs" mean several posts on one blog, which is what this checklist assumes?~~ Answered 2026-11-30: "it means multiple blog posts." (item 4)

5. ~~For item 4 on ZenMemes: which address is the blog (the #railspike tag page mixes posts with todos and questions), does Claude post as "claude" or does the maintainer post, and is item 4 authorized as a one-shot?~~ Answered 2026-12-04: a new #railspikeblog tag, Claude posts as "claude" after text approval, and yes, as a one-shot. (item 4)

## Later, not planned

- A changelog or "what's new" page.
- A longer reference page for features that aren't first-visit material, if the second blog post isn't enough.
