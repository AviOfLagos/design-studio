# Mood board

Contents: [Why it comes first](#why-it-comes-first) · [Three cases](#three-cases) · [House boards](#house-boards) · [Reading a board](#reading-a-board) · [Translating to tokens](#translating-to-tokens) · [No board: assemble one](#no-board-assemble-one) · [Worked example](#worked-example)

## Why it comes first

Everything else in this skill reduces the odds of a generic result. The mood board is the input that
gives the result a taste of its own. Research tells you what the category does; a board tells you
what this person finds beautiful. A board the user gives you is explicit instruction under the
precedence rule, so it outranks your defaults and your references.

## Three cases

Design never starts from nothing, and it never waits on the user.

1. **The user gave a board, links or screenshots.** Read them. That is the board.
2. **No board, but house boards are set** (below). Pick the boards that fit this brief and read
   them. Treat them as the owner's taste.
3. **Nothing given, nothing set.** Assemble a board yourself from the reference sites
   (*No board: assemble one*). Do not stop to ask.

In cases 2 and 3, say what you did in one short message and keep going:

> No mood board came with this, so I pulled references from <sources> and wrote them up in
> docs/MOODBOARD.md. Send your own board any time and I'll redo the direction from it.

Add the build-in-public question to that same message (`social.md` → *The question*). Do not wait
for a reply to either.

## The project board

For a new site or a redesign, the board is a deliverable the owner sees **before** any design. It
overrides "never waits on the user" in the three cases above.

1. **Start from the owner's boards.** If one clearly fits the product, propose it. If none does, or
   the owner asks, make a new board for this project: a private Pinterest board when they asked for
   it or agreed and are signed in, otherwise a contact sheet image with source links.
2. **Fill it for this product, not the category's default.** 12-30 pins: some that carry the
   personality (the product's main character or object), some that carry the layout and surface.
   Do not let one motif take over the whole board.
3. **Show it and ask one question:** is this the taste? Wait. Change the board, not the design,
   until the answer is yes.
4. **Name 3-6 anchor pins**, each tied to a part of the page (hero, cards, proof, footer). Follow
   each pin's layout, spacing and surface closely, with the product's own words, art and brand.
   Never copy their text, logos, characters or images.
5. At the first screenshot, put each section beside its anchor pin and fix what drifted.

## House boards

The owner's own standing collection: a Pinterest profile, Are.na channels, a folder. Look for it, in
this order:

1. `docs/BRIEF.md` or `DESIGN.md` in the project.
2. A line beginning `Design Studio boards:` in the agent's instruction or memory files for the
   project or the user (`AGENTS.md`, `CLAUDE.md` or the tool's equivalent).

Example line:

```
Design Studio boards: https://www.pinterest.com/<name>/ (pick the boards that fit the brief)
```

A profile holds many boards. List them, choose the two to four whose names fit this product and
personality, and say which you chose. If none fits, use the reference sites as well.

## Reading a board

**Open it and scroll the whole thing.** The first screen of a board is what the platform ranked, not
what the user collected most of.

- **Pinterest:** use the browser tool. For a profile, open the list of boards first and choose by name. Private boards load when the user is signed in to Pinterest in
  that browser; if you hit a sign-in wall, ask them to sign in there, then continue. Scroll until no
  new pins load (boards lazy-load in batches). Open 5–10 pins full-size; thumbnails hide grain, type
  and detail. Prefer the text a11y tree or page text for pin titles and source domains, and
  screenshots only for the visual read.
- **Are.na:** channels are public by default and readable as a grid; note the source links, they
  often lead to the actual sites.
- **Figma:** read frames with the Figma tools if connected; otherwise ask for an export.
- **Screenshots folder:** read every image.

Note the source domains of pins: a board full of links to one studio or type foundry is a signal.

**Extract**, in this order, and write each as a concrete, buildable statement:

| Axis | What to write down | Bad | Good |
|---|---|---|---|
| Palette | 4–6 named colours with approximate values, and their proportions | "dark and moody" | "graphite #2A2B2E as ground (~70%), signal orange #FF5A1F for single marks (~3%)" |
| Type character | width, weight, contrast, case, era; serif/sans/mono; named candidates | "bold fonts" | "wide heavy grotesk, tight; numerals in dot-matrix; mono for specs" |
| Framing devices | how content is bounded | "techy" | "bracket corner marks instead of boxes; registration crosses" |
| Density | whitespace vs packed; grid visible or not | "clean" | "dense spec-sheet columns, small type, lots of labelled fields" |
| Imagery treatment | photo/illustration/3D, grade, crop, texture | "cool images" | "monochrome, high-contrast, scanlines, amber CRT glow" |
| Recurring motifs | anything appearing 3+ times | — | "serial numbers, hazard stripes, numbered callouts" |
| Motion hints | GIFs or video pins, implied movement | — | "flicker-on, typewriter reveal" |
| What's absent | what nobody pinned | — | "no gradients, no rounded cards, no people" |

Count rather than impress: "orange appears in 31 of 48 pins" beats "lots of orange". What's absent
is as useful as what's present: it tells you what to leave out.

## Translating to tokens

Write `docs/MOODBOARD.md` from `assets/MOODBOARD.md`, then map each finding to a decision in
DIRECTION.md, citing it:

```
Board: graphite ground in 70% of pins        → --bg: graphite, not black   (MOODBOARD §palette)
Board: bracket corner frames in 22 pins      → card component uses corner marks, no border box
Board: dot-matrix numerals                   → display numerals in a dot-matrix face, stats only
```

Every board finding either becomes a token, a component rule or a motion rule, or is explicitly
declined with a reason (it fights legibility, contrast, the trust level). Silent omission is not
allowed; the user will notice the thing they pinned is missing.

When the board conflicts with research (board says dense and dark, category is credibility-driven
health), the board still wins on taste. Spend your judgement on making it legible and trustworthy
inside that taste, and note the tension once.

## No board: assemble one

When there is no board and no house boards, build one. Open the sources in a browser tool; search
results and thumbnails are not enough.

**Sources, in this order:**

1. **Dark Mode Design** (darkmodedesign.com): well-made dark interfaces. Use it whenever a dark
   theme is likely, and for the dark half of any site that ships both themes.
2. **Awwwards** (www.awwwards.com/websites/): filter by category; look at Sites of the Day and
   the nominees. Strong on craft, motion and 3D. Weak on usability, so take the look and not the
   navigation.
3. **Pinterest search** (pinterest.com/search): `<category> website design`, `<category> ui`,
   `<personality word> poster`, `<material or era> typography`. For a security tool:
   `industrial spec sheet design`, `technical manual layout`, `hazard label typography`.
4. **Also good:** Godly (godly.website), Land-book (land-book.com), Siteinspire (siteinspire.com),
   Mobbin (mobbin.com) for real app screens, Are.na (search the personality words).
5. **Outside the web:** packaging, signage, record sleeves, manuals, maps and posters from the
   product's world. The most distinctive boards are rarely all websites.

**How:**

- Derive the personality first (Phase 1), then collect. Search with the personality words, not only
  the category, or you will collect the category's default look.
- Collect **12 to 20 references**. At least a third from outside the product's category, and at
  least three from outside the web.
- Use each site's own search, categories and tags. If a source shows nothing for this category,
  search it with the personality words instead, then move on; list sources that gave nothing.
- Pinterest may show a sign-in wall. Never sign in for the user. Try a web search for
  `pinterest <query>` to reach public pins, or note it as blocked and ask the user to sign in to
  Pinterest in the browser for next time.
- Skim all of them, then open the 5 to 8 strongest full size. For sites, visit the live site,
  scroll it and note how it moves.
- Keep only what agrees with the personality. Then read the set exactly like a user's board
  (*Reading a board*): count, name values, note what is absent.
- Write `docs/MOODBOARD.md` with every source link, and mark it at the top: **"Assembled by the
  agent from <sources>. Not the owner's own board."**
- The first screenshot review is the taste checkpoint: show the board summary beside the build and
  ask if the taste is right.

An assembled board is a starting taste, not the user's instruction. If the user later shares their
own, theirs replaces it and the direction is redone from theirs.

## Worked example

Avi's "Hack-vibe" board, for a security tool's site. Read as a whole it said **industrial spec
sheet**:

- **Palette:** graphite, not black; signal orange as the single mark colour; amber CRT as a
  secondary glow on imagery only.
- **Type:** a wide, heavy grotesk for display; dot-matrix numerals for figures; an IBM Plex-style
  mono for specs and labels.
- **Framing:** bracket corner frames instead of bordered boxes.
- **Density:** spec-sheet dense, labelled fields, small type held on a strict grid.

Translated directly into tokens and component rules, it produced a site the user called exemplary.
Note that several of these (mono labels, a dark ground, a single bright accent) appear on the
defaults list in `direction.md`. Here they are *chosen*, cited to the board and tuned (graphite with
a hue instead of neutral near-black; orange used for marks, not everywhere), which is exactly the
difference between a default and a decision.
