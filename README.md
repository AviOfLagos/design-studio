# design-studio

A skill for Claude that designs websites the way a studio would: it decides what the site is, builds **a mood board** for it on purpose, and copies its layouts from that board. Never from memory.

![Lead Engine, Vettika, Suture and Ava Copilot, built with design-studio](examples/showcase.png)

## Why

Ask an AI for a website and you get the same site everyone gets: a cream background with a serif font, or black with one neon accent, and content chopped into identical cards. That site is the average of everything the AI remembers. design-studio works from references instead: it builds a mood board for your project, you say yes to it, and every section is then copied from a pin on that board, with your colours, words and product in it.

## What it does

1. **Decides the common ground first.** Style, colours, type, how the hero looks, whether the layout is left-aligned or centred, and whether the site leans on widgets, images, video or words. Each one decided from what your product can really show.
1. **Builds a new mood board on purpose.** It reads your Pinterest boards for your taste, then searches Pinterest, darkmodedesign.com and awwwards.com for 20 to 30 new pins that fit those decisions, cuts the ones that don't agree, and shows you the board before designing.
1. **Copies from the board, not from memory.** Every section has one pin it follows for layout, spacing and shape. Only the colours, fonts, words, visuals and brand change. It never copies anyone's text, logo or images.
2. **Gives the product a personality.** A maps product should feel like a map you pan around. A car-tracking product becomes a trip you follow as you scroll. A kids' product uses very little text. A security tool reads like a field manual.
3. **Paces the page like music.** Every page gets a score: where it builds, where it rests, what repeats and the one surprise. No more pages where every section is the same size.
4. **Makes real visuals.** Working product widgets instead of screenshots, illustrations drawn in one system, and 3D where it earns its place, each with a fast fallback.
5. **Designs the small moments.** Its own forms, validation, toasts, dialogs and empty states, in your style. No stock pop-ups.
6. **Cuts the copy.** People don't read. Every page gets a word budget.
7. **Picks the right shape for each page.** A short home page, long reads with a reading time and progress rail, and separate pages for things like changelogs and bug reports.
8. **Finds the problems before you build them.** It reads app store reviews, Reddit, X, forums, Stack Overflow and GitHub issues for what users and developers keep running into, and lists the fixes.
9. **Writes the style guide.** A `DESIGN.md` in your repo, so the next person or agent keeps the design together instead of copying an old page or inventing a new style.
10. **Helps you build in public, if you want.** One question at the start. Say yes and it drafts posts and points you at the conversations worth joining. It never posts anything itself.
11. **Knows the UX laws by name.** Hick, Fitts, Jakob, Gestalt and the rest, picked per product and checked at the end.
12. **Builds and checks itself.** Design tokens, light and dark themes, accessibility, SEO, then screenshots at phone and desktop sizes, each section beside the pin it copied.

It loads one phase at a time, so an agent reads only the part it is working on.

## Built with it

| | |
|---|---|
| **[Lead Engine](https://leadengine.nexprove.com)**: finds leads in the hiring noise<br>![Lead Engine](examples/leadengine-home.png) | **[Vettika](https://tryvettika.com)**: AI first-round interviews<br>![Vettika](examples/vettika-home.png) |
| **[Suture](https://suture.nexprove.com)**: finds and fixes quiet AI failures<br>![Suture](examples/suture-home.png) | **[Ava Copilot](https://ava.nexprove.com)**: a browser copilot that waits for your click<br>![Ava Copilot](examples/ava-home.png) |

Four products, four looks. None of them is cream with a serif, or black with one neon accent.

## Before and after

The same site with and without a mood board: [snare](https://nexlabz.github.io/snare/), an open-source malware scanner. The home page went from 1,314 words to 292. See [EVIDENCE.md](EVIDENCE.md).

![snare before and after](examples/snare-before-after.png)

## Install

**Claude Code**

```
/plugin marketplace add AviOfLagos/design-studio
/plugin install design-studio@design-studio
```

Or copy `plugins/design-studio/skills/design-studio` into `~/.claude/skills/`.

**Cursor, Cline, Codex, Copilot, Gemini CLI and 40+ other agents** (needs the [GitHub CLI](https://cli.github.com))

```
gh skill install AviOfLagos/design-studio design-studio
```

**Claude.ai and the Claude app**

Download `design-studio.zip` from the [latest release](https://github.com/AviOfLagos/design-studio/releases/latest), then upload it under Settings → Capabilities → Skills.

## Use

Just ask for design work: "build me a landing page for X", "this looks generic, fix it", "here's my Pinterest board". With no board it collects references itself and tells you which.

**Your own boards as the default.** Add one line to your agent instructions (`CLAUDE.md`, `AGENTS.md`) and it will pick from your boards whenever a project has none:

```
Design Studio boards: https://www.pinterest.com/<your-name>/
```

A browser tool (Claude in Chrome, Playwright, or the built-in browser in the Claude app) makes the mood-board step much better. Without one, share screenshots of the board.

## Credits

By [David Olatunji](https://avi.nexprove.com). It merges my award-tier-ui skill with Anthropic's [frontend-design](https://github.com/anthropics/claude-plugins-official) skill (Apache-2.0); see `NOTICE.md`. MIT licence for everything else.
