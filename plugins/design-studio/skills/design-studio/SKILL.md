---
name: design-studio
description: 'Studio-grade web design from mood board to verified build. Reads the user''s mood board (Pinterest, Are.na, Figma, screenshots) or assembles one from reference sites, gives the product a personality that shapes interaction, paces each page like music, then handles research, art direction, illustration, product widgets and 3D, word budgets, stack, design tokens and themes, custom forms, validation, toasts and states, a DESIGN.md style guide, accessibility, SEO and screenshot checks. Use for any web UI work: building, redesigning or planning a site, landing page, portfolio, docs, dashboard, app screen or component, or adding to a project that has a DESIGN.md. Trigger on casual phrasings too: "build me a site for X", "make this look better", "this looks generic or AI-generated", "give it personality", "add animation, illustrations or 3D", "design the form or toast", "write a style guide", "pick fonts or colours", "here''s my Pinterest board". Not for backend-only work or chart styling.'
license: MIT; portions Apache-2.0, see NOTICE.md
compatibility: Tool-agnostic; every phase can run by hand. Optional scripts need Node with Playwright (verification) and the GitHub CLI (issue creation). A browser tool makes the mood-board step far better; without one, ask for screenshots.
metadata:
  author: David Olatunji
  version: '2.2.0'
  homepage: https://avi.nexprove.com
  merged-from: award-tier-ui 1.0.0 + Anthropic frontend-design 1.1.1 (Apache-2.0)
---

# Design studio

Handed a brief, an agent starts writing markup and makes a thousand design decisions implicitly, each
at the moment of least information. The result is competent and anonymous. This skill moves those
decisions in front of the code and grounds them in three things: **taste** (a mood board), **the
product's own nature** (its personality, users and market) and **pacing** (a page that builds, rests,
repeats and surprises, like a piece of music).

The blunt test at every stage: **could this be any other product's site?** If yes, you defaulted
rather than decided. `references/direction.md` names the specific defaults to check against.

## Precedence

Higher wins:

1. **The user's explicit instruction.** Their own mood board counts as explicit instruction.
2. **The project's `DESIGN.md`** and the existing codebase's conventions.
3. **This skill's defaults.**

If they want purple and brutalist, build purple and brutalist and spend your judgement on doing it
well. Say once what you'd have chosen and why, then commit. That includes the looks this skill
calls defaults: when the brief or board asks for one, it is a choice, not a default.

## Working style

Decide and disclose rather than asking. Never wait on the user for taste: with no mood board,
assemble one and say so. Stop for the user only for irreversible actions, facts you cannot obtain,
and the single open question in Phase 3. If the user is absent, make the call, state it in the
deliverable and continue.

A thin brief is not a reason to ask. "Build me a site for my bakery" is enough: choose the audience,
the job and the feel yourself, say what you chose in one line each, and start. Do not reply with a
list of questions about product details, references or vibe.

Never invent evidence. A reference is a page you opened, with its URL. A colour from a board is a
value you saw. If you could not open something, say so.

## Routing

| Situation | Go to |
|---|---|
| New project, PRD, "build me a site" | Phase 0, run the loop |
| Project already has a `DESIGN.md` | Read it first and follow it. Reuse, then extend, then add new inside its rules (`assets/DESIGN.md` → *How to use this guide*). Skip Phases 0–3 unless asked to redesign. Update the guide with what you add |
| Redesign or restyle | Phase 0, then Phase 4's content check **before** touching styles; treat the current site as a competitor |
| "Make this look better / less generic" | Phase 0, then `references/direction.md` → *The defaults* and `references/rhythm.md` → *Common flat pages* |
| Small component or single screen | Compact path: personality → plan → critique → build → screenshot. Design the whole component, not the one case asked for: every kind (a toast has done, info, warning, failed) and every state (`references/components.md` → *States*) |
| Form, toast, dialog, empty or error state | `references/components.md` |
| Illustration, product widget or 3D | `references/visuals.md` |
| "Write a style guide" for an existing site | Read the code and the live site, then fill `assets/DESIGN.md` |
| "What stack should this be?" | `references/architecture.md` → *The rendering question* |
| Chart styling, or backend-only work | Not this skill. Say so in one line. For a chart, at most apply the project's existing tokens; run no phases |
| Direction agreed, ready to build | Phase 6, then `assets/BUILD-KICKOFF.md` |
| Built, wants it checked | Phase 7 and `scripts/verify.mjs` |

---

## Phase 0 — Mood board

Design starts from references, never from nothing.

**A new site or a redesign gets its own project board, approved before any design.** Pick the
owner's board that fits, or propose one for this project, show it, get a yes, then name 3-6 anchor
pins and follow their layouts. Small components and fixes skip the wait.
Details: `references/moodboard.md` -> *The project board*.

- **Given** (a Pinterest board, Are.na channel, Figma file, links, screenshots): open it, scroll the
  whole thing, and extract palette, type character, framing devices, density, imagery treatment and
  recurring motifs into `docs/MOODBOARD.md` (`assets/MOODBOARD.md`).
- **Not given, but house boards are set** (a `Design Studio boards:` line in the agent's instruction
  files, or in the project's BRIEF.md or DESIGN.md): choose the boards that fit and read them.
- **Nothing given or set:** write the brief and personality first (Phase 1), then assemble a board
  yourself, in this order: **darkmodedesign.com**,
  **www.awwwards.com**, **Pinterest search**, then the other sources in the reference. Collect
  12–20 references chosen by the product's personality, read them the same way, and mark
  MOODBOARD.md as assembled by the agent.
- In the last two cases, tell the user in **one short message** what you used, that they can send
  their own board at any time, and ask once whether they want build-in-public help
  (`references/social.md`; it only drafts, never posts). Do not wait for the reply.

Assembling means opening the sites in a browser. Every reference in MOODBOARD.md has its URL and
the concrete things taken from it: colours as values, type described precisely, how content is
framed. A description with no source is not a reference. **With no browser tool:** say so, ask for
screenshots in the same one message, and carry on from the personality and research alone; write
"No mood board: no browser available" in MOODBOARD.md and do not describe sites you did not open.

Method, sources, house boards and a worked example: `references/moodboard.md`.

**Exit:** `docs/MOODBOARD.md` written with its sources and whose board it is.

## Phase 1 — Brief and personality

Read what exists: PRD, spec, deck, current site, brand assets, connected docs. If the subject isn't
stated, choose one concrete subject, audience and job, state it and carry on; the user can correct it. Fill `assets/BRIEF.md`:
product, audience, primary task, trust level, motion budget, constraints, success, out of scope.
Write it before looking at competitors, so their designs don't steer it.

Then derive the **product personality** from the core of what the product *is*, and let it drive
interaction and structure, not only colour: cursor, hover, scroll behaviour, page model (scroll,
pages, canvas, journey), small interactions, how much text. A maps product becomes a map you pan
around; a vehicle-tracking product becomes a trip you follow as you scroll; a kids product talks
less and uses big targets; a security tool reads like a field manual. `references/personality.md`.

**Exit:** `docs/BRIEF.md` with a personality section; you can state product, user, task, motion
budget and personality without hedging.

## Phase 2 — Research

Competitors as **constraints** (5–8, proposed back to the user), 2–3 **ideas from other
industries** with what maps to what written down, **craft references** that pass a 3-of-6 evidence
test, and **user reviews** turned into named recommendations. Method: `references/discovery.md`.

Then **problem research**, for a feature or the whole product: what goes wrong for people doing this
task (app stores, Reddit, X, forums) and for developers building it (Stack Overflow, GitHub issues).
Keep 5–8 problems, each with links, a rate and what this build does differently.
`references/problem-research.md`. If the owner opted into build in public, write `docs/SOCIAL.md`
from `assets/SOCIAL.md` now, reusing those threads.

**Exit:** validated references, each with its signature move, what is worth taking and what is too
much here; the look you are avoiding, named; review themes converted to recommendations; 5–8 known
problems with sources and a fix each; `docs/SOCIAL.md` if opted in.

## Phase 3 — Direction

One proposal the user can accept in thirty seconds, not five options. Fill `assets/DIRECTION.md`:
mood-board citations, references, ideas from other industries, conventions you won't break, the look
being avoided, the mix, the personality's interaction rules, **typography chosen for this brief**
(and why not the default faces), the one signature move where boldness is spent, the supporting
system, tokens, themes, motion budget and the known user problems with how this build avoids each.
Plus three things that decide whether the page is remembered:

- **Rhythm.** Score each key page section by section, 1 (quiet) to 5 (loud): where it builds, where
  it rests, what repeats, and the one surprise. `references/rhythm.md`.
- **Visuals.** Decide per section what is shown: a working product widget, an illustration, 3D, an
  image or nothing, and one system for each kind. `references/visuals.md`.
- **Feedback components.** How toasts, form errors, dialogs and empty states look and speak in this
  product. `references/components.md`.

Then the **plan-then-critique pass**: write the compact plan (palette as 4–6 named values, type
roles, layout as one-line prose plus ASCII wireframes, rhythm score, principles), then work the
brief a second time as if fresh. Any part that matches the defaults list or that you'd produce for
any similar brief gets revised, and you say what changed. Only then build.

Close with **one question** about whatever the mood board left open. Colour, type scale and easing
are yours to decide and defend. Detail: `references/direction.md`.

**Exit:** `docs/DIRECTION.md` written and critiqued; direction agreed, or stated and proceeding.

## Phase 4 — Content and architecture, then stack

**Content first** (`references/content.md`): decide per content type what is a short page, what is a
long read (chapters, contents with reading times, progress rail) and what must be its own page
(changelog, report-a-bug with real actions, install). Neither one giant document nor nine thin
pages. Give every page a **word budget**; cut copy that doesn't help someone act.

Then the page inventory, content model and rendering decision (`references/architecture.md`):
*will any URL be read by a machine that does not run JavaScript?* Also settle metadata per route
(`references/seo.md`), quality gates in scope (`references/quality-gates.md`), responsive strategy,
and redirects for any URL that moves.

**Exit:** `docs/ARCHITECTURE.md` with content-type decisions, word budgets, inventory, content
model, stack decision record, metadata plan, scoped gates, redirect map, known build problems.

## Phase 5 — Design system and style guide

Tokens locked before the first component: primitive → semantic → component, components touch
semantic only. One accent, typefaces from Phase 3, fluid sizes, and light/dark/system from the
start, plus forced-colors and high-contrast. `references/design-system.md`.

Then the **project's own feedback components**, in every state, before the pages that use them:
button, inputs, select, checkbox/radio/switch, toast, dialog, tooltip, skeleton, empty and error
states. Build the ones this project needs; skip the ones it has no use for. A library
may supply the behaviour, never the look. Every colour, radius, shadow and spacing value in them
comes from the project's semantic tokens: a stock utility colour or a framework's default ring
(`border-red-500`, `ring-2`) on an error state is library styling, not design. The check: would
this component look the same in another project that uses the same library? If yes, redesign it.
`references/components.md`.

Then write **`DESIGN.md`** at the repo root from `assets/DESIGN.md`: the style guide any later
person or agent reads before designing, so new work fits without copying an old page or inventing a
second style. Point the project's agent instructions at it.

**Exit:** changing the accent and the two ground colours reskins the site with no other edit; every
theme passes contrast; the feedback components exist in every state; `DESIGN.md` is written.

## Phase 6 — Build

Fill `assets/BUILD-KICKOFF.md` and build, or hand it to another session. Build order: tokens →
feedback components → layout shell → content model → routes → page components → visuals → motion →
metadata. Finish one route completely before starting the next.

While building: follow the rhythm score, and do not even the sections out; motion within budget and
spent in one orchestrated moment (`references/motion.md`); visuals in their one system, with stills
and fallbacks (`references/visuals.md`); forms validated the considerate way
(`references/components.md`); copy within its word budget (`references/content.md`); quality gates
and build hygiene from `references/quality-gates.md`.

**Everything not scoped for v1 becomes tracked work**: `scripts/create-issues.sh` against
`assets/backlog.md`, or one briefed subagent per area. Skipping is the user's decision; unmentioned
is not.

**Exit:** the scoped routes build and render; the deferred backlog exists as issues or briefed work.

## Phase 7 — Verify

**Screenshot it and read the images**, at **375px mobile and 1440px desktop**, in every theme.
Check horizontal overflow and console errors on every route. Run `scripts/verify.mjs`, then the
checklist in `references/verification.md`. Zoom the full page out and check the rhythm. Trigger
every feedback moment (field error, failed submit, success, each toast, dialog, empty, failed load,
404) and look at it. Look cold, or hand the images to a subagent; fix the real defects, re-check
what changed, stop. Before calling it done, remove one accessory, then correct `DESIGN.md` to match
what was built. If the board was assembled by the agent, show its summary beside the result and ask
whether the taste is right. If the owner opted into build in public, add the shipped screenshots and
a "shipped" post to `docs/SOCIAL.md`.

**Do not ship while** any of these holds: a console error, horizontal overflow, unreadable text at
any breakpoint, a route that 404s (including old URLs), focus that disappears, contrast below
threshold in any theme, motion that ignores `prefers-reduced-motion`, a stock-styled toast, alert
or validation bubble, or a preview serving a stale stylesheet.

---

## Reference files

Read the one the phase needs.

| File | Phase |
|---|---|
| `references/moodboard.md` | 0 — reading a board, house boards, assembling one, worked example |
| `references/personality.md` | 1 — personality → cursor, hover, scroll, page model, density |
| `references/discovery.md` | 2 — competitors, other industries, reference validation, reviews |
| `references/problem-research.md` | 2 — forums, app stores, Reddit, X, Stack Overflow: known problems and fixes |
| `references/social.md` | 0, 2, 7 — optional build in public: draft posts, conversations to join |
| `references/direction.md` | 3 — the defaults, typography, boldness, art direction, budget, critique |
| `references/rhythm.md` | 3, 6, 7 — pacing a page: beat, tension, relief, repeat, surprise |
| `references/visuals.md` | 3 and 6 — illustration, icons, product widgets, 3D, generated images |
| `references/components.md` | 3, 5, 6 — custom forms, validation, toasts, dialogs, states |
| `references/content.md` | 4 and 6 — content types, word budgets, writing in design |
| `references/architecture.md` | 4 — inventory, content model, rendering and stack, redirects |
| `references/seo.md` | 4 and 6 — metadata, OG, sitemap, JSON-LD, Core Web Vitals |
| `references/design-system.md` | 5 — tokens, theming, type setting, depth, the style guide |
| `references/motion.md` | 6 — restraint, values, effects, failure modes |
| `references/quality-gates.md` | 6 — build hygiene, accessibility, states, error pages, performance |
| `references/verification.md` | 7 — screenshot loop and pre-ship checklist |

## Assets and scripts

| Path | Purpose |
|---|---|
| `assets/MOODBOARD.md` | Phase 0 → `docs/MOODBOARD.md` |
| `assets/BRIEF.md` | Phase 1 → `docs/BRIEF.md` |
| `assets/DIRECTION.md` | Phase 3 → `docs/DIRECTION.md` |
| `assets/ARCHITECTURE.md` | Phase 4 → `docs/ARCHITECTURE.md` |
| `assets/DESIGN.md` | Phase 5 → `DESIGN.md` at the repo root: the style guide |
| `assets/SOCIAL.md` | Phase 2, if opted in → `docs/SOCIAL.md` |
| `assets/BUILD-KICKOFF.md` | Phase 6 — the prompt that starts a building session |
| `assets/backlog.md` | Quality backlog with acceptance criteria |
| `scripts/create-issues.sh` | Files the backlog via `gh`; idempotent, `--dry-run`, `--yes` |
| `scripts/verify.mjs` | Playwright sweep: routes × 375/1440 × themes, overflow, console, reduced motion, stale assets |

The `docs/` files record why the design is what it is. `DESIGN.md` is what the next person or agent
reads to keep it that way.

## Framework note

Phase 4 can choose Astro, SvelteKit, Nuxt, Remix, plain static HTML or a SPA. Examples use Next.js
App Router conventions because it is the most common choice. The principles port; the file names
don't. Translate the mechanism and keep the requirement.
