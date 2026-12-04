# Evidence: does it work?

Everything below was measured on 2026-11-14 against the live sites.

## Before and after

![Before and after](examples/snare-before-after.png)

| | Before (no mood board) | After (design-studio + mood board) |
|---|---|---|
| Home page words | 1,314 | 292 (−78%) |
| Structure | one long page | 9 pages: a short home, long reads with a reading-time rail, a real changelog and a bug-report form |
| Look | cream background, rounded cards | graphite, signal orange, dot-matrix type, taken from a Pinterest board |

"Before" is the same site at commit `f4747ea` of nexlabz/snare. Claude built it without this skill. "After" is commit `7a712f8`.

## Four live sites built with it

![Showcase](examples/showcase.png)

Each home page was checked at 375 px and 1440 px:

| Site | HTTP | Sideways scroll | Console errors |
|---|---|---|---|
| [leadengine.nexprove.com](https://leadengine.nexprove.com) | 200 | none | 0 |
| [suture.nexprove.com](https://suture.nexprove.com) | 200 | none | 0 |
| [ava.nexprove.com](https://ava.nexprove.com) | 200 | none | 0 |
| [tryvettika.com](https://tryvettika.com) | 200 | none | 6, all from a hosting move rather than the design: sign-in is paused (503), the Vercel analytics scripts aren't on the new host, and three page prefetches return 404 |

Phone screenshots: `examples/*-mobile.png`.

## 2.1.0 on snare: problem research to shipped copy

On 2026-12-04 the new Phase 2 step read Hacker News threads, victim write-ups and the GitHub issues of
GuardDog, OSV-Scanner and LavaMoat. It kept 7 user problems and 4 build problems, each with a rate and
its sources ([PROBLEMS.md](https://github.com/nexlabz/snare/blob/main/design/PROBLEMS.md)).

The top finding was that people meet this attack through fake take-home repos, and they click through
the editor's trust prompt. The site now says what to do about that on the home page: check the repo in quarantine
before the real clone, with no account and no upload
([PR #68](https://github.com/nexlabz/snare/pull/68), live at nexlabz.github.io/snare).
It was checked at 375 and 1440 px, in light and dark, with no overflow and no console errors.
The build-in-public drafts went to
[SOCIAL.md](https://github.com/nexlabz/snare/blob/main/design/SOCIAL.md). None of them was posted.

## The stop-ship check on snare (`scripts/verify.mjs`)

All 9 pages were checked at 375 px and 1440 px, 18 loads in total:

- every page returned HTTP 200;
- no page scrolls sideways at either width;
- no console errors, except the comments widget on /community, whose GitHub app isn't installed yet (snare issue #62).

Screenshots of every page are in [`examples/`](examples/).

## Reproduce it

```bash
cd plugins/design-studio/skills/design-studio/scripts
node verify.mjs https://nexlabz.github.io/snare / /attack.html /check.html /docs.html /changelog.html /security.html
```
