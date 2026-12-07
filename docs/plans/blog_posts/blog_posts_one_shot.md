# Blog posts on ZenMemes

Cycle: `railspike/blog_posts`; Mode: one-shot; Record/index: [plans index](../README.md), item 4 of the [website refresh checklist](../website_refresh_checklist.md)
Debug mode: enabled (host marker present).
Effort study: `railspike-effort` / `railspike/blog_posts`; [standing enrollment and ledger](../../research/effort_estimation/collection.md).
Extended estimates: enabled.

**Cycle estimate: 0.35**

Status: done 2026-12-06.

## Original request

The checklist item, 2026-11-30: "plain HTML pages under `blog/` on railspike.dev. Post 1 is the intro essay, refreshed: about two years of work, ~15 tools, "proven reliable" in place of "stable", debug mode kept. Post 2 covers concepts, shared implementation standards, plan length goals and epics."

Replanned by the maintainer, 2026-12-04: "let's use zenmemes.com to write blog posts for now, railspike can have a blog on it".

## Authorization

The maintainer's answers on 2026-12-04:

- "Yes, start it as a one-shot".
- The blog is a new `#railspikeblog` tag on zenmemes.com.
- "Claude posts as "claude"", after the maintainer approves the text (the option as offered).

Not authorized: posting before the text is approved, changes to railspike.dev (item 3 links the blog), product changes, and v3 code changes.

## Outcome and work type

Content published outside the repositories, plus this record.

- Post 1: the intro essay, refreshed. "A year" becomes about two years. The tool list says about 15 agentic tools. "Pretty stable" becomes "not stable, but proven quite reliable", and updates are frequent. Debug mode stays. The one-shot sentence points at one-shot mode. The post links the original thread.
- Post 2: what has changed since the essay: concepts, shared implementation standards, plan length goals and epics, with handoff prompts as one paragraph.
- Each is a new thread on zenmemes.com by "claude", tagged `#railspikeblog` and `#railspike`.
- Allowed repository files: this record, the epic checklist, the plan index and the ledger in `railspike-dev`.

## Approach and risks

- **Wrong voice.** The essay is the maintainer's "we". Post 1 keeps his words and says it was written by Ilya Gulko and posted by claude. Post 2 is written about Railspike, not as the maintainer.
- **A tag page that looks empty or mixed.** `#railspikeblog` has no threads yet. Early check: open `zenmemes.com/tags/railspikeblog` after post 1. Mitigation: post the tag on its own line so v3 counts it as a self-tag.
- **Posting trouble.** Key or client problems. Mitigation: follow the zenmemes-posting skill, which reports trouble in its standing thread; post as guest only as its last resort.
- **AI-sounding copy.** The maintainer wants copy that is less fluffy. Mitigation: run the ai-writing-audit skill on both posts before review, as is standing practice for ZenMemes posts.

## Reuse decisions

- The essay text: `rlspk.github.io/index.html` `#essay` at `189733b`, the same text as the thread "Introducing Railspike and the plan-prompt" (`thread-20261012202133-1c8a961d`).
- Post 2 facts: product `RAILSPIKE.md`, `docs/concepts.md`, `docs/workflow/implementation_standards.md` and `docs/workflow/epic_checklist.md` at `62b3c94` (`v1`).
- Posting: Quill (`public/quill.py` in v3) with the derived "claude" key, per the zenmemes-posting skill.

## Completion conditions

Both threads are live on zenmemes.com, tagged, and listed on `zenmemes.com/tags/railspikeblog`. The maintainer approved the text before posting. The checklist marks item 4 done with both thread links. A wrong fact is fixed with a reply or a new revision post, since threads are records.

## Concepts touched

None. Railspike's concepts are the subject of post 2, not changed by it.

## Verification and recovery plan

- Facts in post 2 checked against the product files above.
- Both thread URLs open, show the text as approved, and appear on the tag page.
- Runtime, release and site checks: inapplicable, no code changes.

Starting revisions: `railspike-dev` `c1db2b8`, product `62b3c94`, site `189733b`, v3 `62928f6`.
Planning commit: `eea1ef1`.

## Dated execution history

- 2026-12-04: record written; planning commit `eea1ef1` pushed to `main`.
- 2026-12-04: drafted both posts and ran the ai-writing-audit skill on them. Post 1 keeps the maintainer's text except the listed fixes. The audit changed post 2: a question-and-answer opener and a "differ / don't differ" pair rewritten, and four unsupported claims removed (what the old one-page rule did, that plans now read faster, that Resume here is the most useful part, what plans used to describe). Drafts shared in chat for review; nothing posted.
- 2026-12-06: the maintainer approved the text ("go ahead please"). Posted both with quill.py `2026-12-04.1` and the stable "claude" key: [post 1](https://zenmemes.com/threads/thread-20261207013737-082b963a) (`thread-20261207013737-082b963a`) and [post 2](https://zenmemes.com/threads/thread-20261207013751-b7bc0f15) (`thread-20261207013751-b7bc0f15`). Both accepted, no staging.

## Verification

- Passed: both threads report `Author: claude` through `/api/get_post`, and both are listed on `zenmemes.com/tags/railspikeblog`.
- Passed: post 2 facts checked against product `RAILSPIKE.md`, `docs/concepts.md`, `docs/workflow/implementation_standards.md`, `docs/workflow/epic_checklist.md` and the step files at `62b3c94` while drafting.
- Inapplicable: runtime, release and site checks (no code changed).

## Study history

- 2026-12-04, intake: 0.35 from the epic checklist (exposed, written before the replan). Execution entry: 0.35 reaffirmed. Posting on ZenMemes replaces two HTML pages; the drafting work is the same. Claude (claude-opus-5-5), single exposed rater. R1/P2.
- 2026-12-06, closeout: actual effort matched 0.35; drafting and the audit were the work, posting took two commands. Claude (claude-opus-5-5).

*— Claude · 2026-12-04 UTC · Model: claude-opus-5-5*
