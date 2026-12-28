---
name: design-studio
description: 'Studio-grade web design from mood board to verified build. Decides the common ground first (style, colour, type, hero, layout, visual weight), builds a new mood board for the project from Pinterest and reference sites, then copies layouts from chosen pins instead of designing from memory. Gives the product a personality, paces pages like music, and handles research, illustration, widgets and 3D, word budgets, stack, tokens and themes, custom forms and toasts, named UX principles, a DESIGN.md style guide, accessibility, SEO and screenshot checks. Use for any web UI work: building, redesigning or planning a site, landing page, portfolio, docs, dashboard, app screen or component, or adding to a project that has a DESIGN.md. Trigger on casual phrasings too: "build me a site for X", "make this look better", "this looks generic or AI-generated", "make a mood board", "give it personality", "design the form or toast", "write a style guide", "here''s my Pinterest board". Not for backend-only work or chart styling.'
license: MIT; portions Apache-2.0, see NOTICE.md
compatibility: Tool-agnostic; every phase can run by hand. Optional scripts need Node with Playwright (verification) and the GitHub CLI (issue creation). A browser tool makes the mood-board step far better; without one, ask for screenshots.
metadata:
  author: David Olatunji
  version: '2.4.0'
  homepage: https://avi.nexprove.com
  merged-from: award-tier-ui 1.0.0 + Anthropic frontend-design 1.1.1 (Apache-2.0)
---

# Design studio

Handed a brief, an agent starts writing markup from memory, and memory is the average of every
site it has seen. The result is competent and generic. This skill replaces memory with four things,
in order: **a definition** (what this is and its common ground), **a mood board built on purpose**,
**layouts copied from that board**, and **the product's own personality** for everything a
reference cannot supply.

The blunt test at every stage: **could this be any other product's site?** If yes, you worked from
habit, not from the board.

## How to use this skill

**Load one part at a time.** This file is the map. Each phase has one short file in `phases/`.
Open only the phase you are in, do it, meet its exit line, then open the next. A phase file names
the reference files it needs; open each one only when you reach the step that uses it. Do not read ahead and do not read
everything first.

## The phases

| # | Phase | Open | It produces |
|---|---|---|---|
| 0 | **Define**: brief, personality and the frame (style, colour, type, hero, layout, visual weight) | `phases/0-define.md` | `docs/BRIEF.md` |
| 1 | **Mood board**: a new board for this project, cut, approved, with an anchor pin per section | `phases/1-moodboard.md` | `docs/MOODBOARD.md` |
| 2 | **Research**: competitors, other industries, what goes wrong for users | `phases/2-research.md` | notes for the direction |
| 3 | **Direction**: one proposal: section anchors, rhythm, visuals, type, signature move | `phases/3-direction.md` | `docs/DIRECTION.md` |
| 4 | **Content and architecture**: word budgets, pages, stack | `phases/4-content-architecture.md` | `docs/ARCHITECTURE.md` |
| 5 | **Design system**: tokens, own components, the style guide | `phases/5-design-system.md` | `DESIGN.md` |
| 6 | **Build**: each section copied from its anchor | `phases/6-build.md` | the site |
| 7 | **Verify**: screenshots beside the board | `phases/7-verify.md` | a checked site |

## Routing

| Situation | Go to |
|---|---|
| New project, PRD, "build me a site" | Phase 0, then every phase in order |
| "Make a mood board" only | Phases 0 and 1, then stop |
| Project already has a `DESIGN.md` | Read it first and follow it. Reuse, then extend, then add new inside its rules (`assets/DESIGN.md` → *How to use this guide*). Skip Phases 0–3 unless asked to redesign. A new section still gets an anchor pin. Update the guide with what you add |
| Redesign or restyle | Phase 0, then Phase 4's content check **before** touching styles; treat the current site as a competitor |
| "Make this look better / less generic" | Phases 0 and 1, then `references/replicate.md` and `references/rhythm.md` → *Common flat pages* |
| Small component or single screen | Compact path: personality → one anchor pin → build → side-by-side screenshot. Design the whole component, not the one case asked for: every kind (a toast has done, info, warning, failed) and every state (`references/components.md` → *States*) |
| Form, toast, dialog, empty or error state | `references/components.md` |
| Illustration, product widget or 3D | `references/visuals.md` |
| "Write a style guide" for an existing site | Read the code and the live site, then fill `assets/DESIGN.md` |
| "What stack should this be?" | `references/architecture.md` → *The rendering question* |
| Chart styling, or backend-only work | Not this skill. Say so in one line. For a chart, at most apply the project's existing tokens; run no phases |
| Direction agreed, ready to build | Phase 6, then `assets/BUILD-KICKOFF.md` |
| Built, wants it checked | Phase 7 and `scripts/verify.mjs` |

## Rules that hold in every phase

**Precedence.** Higher wins: (1) the user's explicit instruction, which includes a mood board they
made for this project; (2) the project's `DESIGN.md` and the codebase's conventions; (3) this
skill's defaults. If they want purple and brutalist, build purple and brutalist and spend your
judgement on doing it well. Say once what you'd have chosen and why, then commit.

**Nothing from memory.** Every section is built from an anchor pin on the approved board. Only
colours, typeface, words, visuals, brand and what access needs may differ. A section with no anchor
sends you back to search. Never copy a reference's text, logo, images or characters, or one site
from top to bottom. `references/replicate.md`.

**A new board, made on purpose.** Decide the frame, then search for it. The owner's existing boards
show their taste; they are never screenshotted and handed back as the project's board.

**Decide and disclose.** A thin brief is not a reason to ask. "Build me a site for my bakery" is
enough: choose the audience, the job and the frame yourself, say what you chose in one line each,
and start. Stop for the user only for irreversible actions, facts you cannot obtain, the mood board
approval on a new site or redesign, and the single open question in Phase 3. If the user is away,
make the call, say so in the result and continue.

**Never invent evidence.** A reference is a page you opened, with its URL. A colour from a board is
a value you saw. If you could not open something, say so.

**Plain words** in everything the user reads.

## Reference files

Open one only when a phase or the routing table sends you to it.

| File | For |
|---|---|
| `references/personality.md` | 0 — personality → cursor, hover, scroll, page model, density |
| `references/moodboard.md` | 0, 1 — the frame, the owner's taste, building, cutting and showing the board, anchors |
| `references/replicate.md` | 1, 3, 6, 7 — copying a layout from an anchor; what may change; where the difference comes from |
| `references/discovery.md` | 2 — competitors, other industries, reference validation, reviews |
| `references/problem-research.md` | 2 — forums, app stores, Reddit, X, Stack Overflow: known problems and fixes |
| `references/social.md` | 1, 2, 7 — optional build in public: draft posts, conversations to join |
| `references/direction.md` | 3 — the defaults, typography, boldness, art direction, budget, critique |
| `references/rhythm.md` | 3, 6, 7 — pacing a page: beat, tension, relief, repeat, surprise |
| `references/visuals.md` | 3, 6 — illustration, icons, product widgets, 3D, generated images |
| `references/components.md` | 3, 5, 6 — custom forms, validation, toasts, dialogs, states |
| `references/ux-principles.md` | 3, 7 — UX laws and heuristics by name, grouped by decision |
| `references/content.md` | 4, 6 — content types, word budgets, writing in design |
| `references/architecture.md` | 4 — inventory, content model, rendering and stack, redirects |
| `references/seo.md` | 4, 6 — metadata, OG, sitemap, JSON-LD, Core Web Vitals |
| `references/design-system.md` | 5 — tokens, theming, type setting, depth, the style guide |
| `references/motion.md` | 6 — restraint, values, effects, failure modes |
| `references/quality-gates.md` | 6 — build hygiene, accessibility, states, error pages, performance |
| `references/verification.md` | 7 — screenshot loop and pre-ship checklist |

## Assets and scripts

| Path | Purpose |
|---|---|
| `assets/BRIEF.md` | Phase 0 → `docs/BRIEF.md` |
| `assets/MOODBOARD.md` | Phase 1 → `docs/MOODBOARD.md` |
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
