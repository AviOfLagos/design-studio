# Mood board

Contents: [Why it comes first](#why-it-comes-first) · [The order of work](#the-order-of-work) · [The frame](#the-frame) · [The owner's taste](#the-owners-taste) · [Building the project board](#building-the-project-board) · [Cutting it](#cutting-it) · [Showing it](#showing-it) · [Anchors](#anchors) · [Reading a board](#reading-a-board) · [Translating to tokens](#translating-to-tokens) · [Worked example](#worked-example)

## Why it comes first

A design made from memory is the average of every site the designer has seen, which is why it
looks generic. A design made from a board is made from specific things someone chose. The board is
the input that gives the result a taste of its own, and it is what the build copies from
(`replicate.md`). A board the user gives you is explicit instruction under the precedence rule.

A random board gives a random design. The board has to be built on purpose: decide what you are
looking for, then look.

## The order of work

1. **Frame** (Phase 0): decide the common ground in words.
2. **Taste:** read what the owner already likes.
3. **Collect:** find new pins for this project, slot by slot, using the frame as the search list.
4. **Cut:** remove what does not agree.
5. **Show:** one question, is this the taste?
6. **Anchor:** one pin per section; the build copies them.

## The frame

Ten decisions, written in `docs/BRIEF.md` before any reference is opened. Each one is decided from
this product's context, and each has a one-line reason.

Start with the **material list**: what can this product truly show? Real screens, a working
feature, photos of the thing or the people, video, live data, a map, or only words. Most of the
frame follows from that list.

| Decision | How context decides it |
|---|---|
| **Style** in three words, plus the native object | From the personality. "Field manual, exact, quiet." |
| **Ground and colour** | The owner's taste and the category's trust level. Dark, light or both; how many colours; where the accent may appear. |
| **Type** | The personality's voice. A wide heavy grotesk shouts; a text serif explains; a mono measures. Name the character, not a font yet. |
| **Hero** | What is the strongest thing to show in the first screen? A working product → live widget. A beautiful object or place → full-bleed media. A new idea with nothing to show → statement only, large type. A product plus a claim → text beside a visual. A product that *is* an action (map, tracker, game) → interactive scene. |
| **Layout** | Left-aligned and split suits products with a lot to explain and things to show beside the words. Centred suits one message at a time and few words. Mixed is allowed with a rule: say which sections are which (for example: hero and closing centred, everything between split). |
| **Visual weight** | From the material list. Widget-led when the product has screens worth showing. Image-led or video-led only when real images or footage exist or can be made well. Illustration-led when the subject is abstract. Text-led when the words are the product (docs, essays, a manifesto). |
| **Density** | Who reads and how. Experts scanning specs take packed. A first-time visitor deciding in ten seconds needs airy. |
| **Shape and surface** | Sharp or soft corners; flat, bordered or raised. From the personality and the owner's taste. |
| **Motion** | From the motion budget in the brief. |
| **Never** | Two or three things this site will not have. As useful as what it will have. |

Rules:

- Do not choose what the product cannot supply. An image-led frame with no images ends in stock
  photos; a widget-led frame with no product ends in fake dashboards.
- The frame holds for every page. A page may be quieter or louder; it may not switch style.
- If the owner stated a preference, it fills that line as given.
- The frame is the search list and the test. A pin that fights a frame line is cut, however good
  it looks.

## The owner's taste

Read it before collecting. It comes from, in order:

1. **What they gave for this project:** a board, links, screenshots, a site they named.
2. **House boards**, their standing collection. Look in `docs/BRIEF.md` or `DESIGN.md`, then for a
   line beginning `Design Studio boards:` in the agent's instruction or memory files (`AGENTS.md`,
   `CLAUDE.md` or the tool's equivalent):

   ```
   Design Studio boards: https://www.pinterest.com/<name>/ (pick the boards that fit the brief)
   ```

   A profile holds many boards. List them, choose the two to four whose names fit this product, and
   say which you chose.

Read them as in *Reading a board* and write down what the owner likes: grounds, colours, type,
density, shapes, what is never there. This fills frame lines; it does not replace the frame.

**The owner's boards are taste, not the project board.** They were collected for other reasons.
Never screenshot them and call that the mood board. Never hand the owner back their own pins as the
result. At most a quarter of the project board may be pins reused from their boards, and only pins
that pass the frame and fill a slot.

A board the owner made **for this project** is different: it is the project board. Read it, check
it against the slots, and collect only for the slots it leaves empty.

## Building the project board

A new board, made for this product. 20 to 30 pins, every one found by searching for a frame line.

**Slots.** A board that is all hero shots cannot guide a whole site. Fill each slot:

| Slot | Pins | What it answers |
|---|---|---|
| Whole pages | 3–4 | The overall feel and how a page flows from top to bottom |
| Hero | 3 | The first screen, in the frame's hero model |
| Sections | 5–7 | Features, proof, pricing, steps, closing call, footer, nav: one or more each for the sections this site has |
| Type | 2–3 | The display and body character, set large and in a paragraph |
| Colour | 2–3 | The ground, the accent and how much of each |
| Visuals | 3–4 | How widgets, images, video or illustration are treated in the frame's visual weight |
| Details | 3–4 | Buttons, cards, inputs, toasts, small marks |
| Outside the web | 3 | Packaging, signage, manuals, record sleeves, maps, posters from the product's world |

**Searching.** Turn frame lines into queries; search by what you decided, not only by category.

- Pattern: `<frame words> + <slot> + website / ui / landing page`. For a dark, split, widget-led
  delivery tracker: `dark saas hero split dashboard`, `logistics landing page dark`,
  `pricing section dark minimal`, `map ui dark route`, `footer design dark grid`.
- Search the personality too: `<native object> design`, `<era or material> typography`. For a
  field-manual feel: `technical manual layout`, `spec sheet design`, `hazard label typography`.
- Category-only queries return the category's default look. Use them for one or two pins at most.

**Sources.**

1. **Pinterest search** (pinterest.com/search): the widest, and the best for single sections and
   details. Open pins full size; follow the pin to its source site when it has one.
2. **Dark Mode Design** (darkmodedesign.com): well-made dark interfaces; use for a dark ground.
3. **Awwwards** (www.awwwards.com/websites/): filter by category. Strong on craft, motion and 3D,
   weak on usability: take the look, not the navigation.
4. **Also:** Godly (godly.website), Land-book (land-book.com), Siteinspire (siteinspire.com),
   Mobbin (mobbin.com) for real app screens, Are.na (search the personality words).
5. **Outside the web** for the last slot.

If a source shows nothing for a query, change the query to frame or personality words, then move
on. List the sources that gave nothing.

**Save each kept pin** as a full-size screenshot, `docs/moodboard/pin-<n>.png`. Do not download
files from the source.

**For each pin write one line:** the link, the slot, the frame line it serves, and exactly what
will be taken from it ("three-column proof row with one tall card", not "nice layout"). A pin with
nothing to take is not a pin.

**Pinterest sign-in.** If a sign-in wall appears, ask the owner to sign in in that browser; never
sign in for them. Meanwhile reach public pins through a web search for `pinterest <query>`.

**Where the board lives.** Always as `docs/MOODBOARD.md` with every link, plus the pin images in
`docs/moodboard/` laid out as one contact sheet the owner can look at in ten seconds. Also as a
private Pinterest board named for the project when the owner asked or agreed and is signed in.

## Cutting it

Collecting is loose; cutting is strict. Lay the pins out together and remove:

- any pin that fights a frame line (a centred hero on a split-layout frame);
- any pin with no job, kept only because it is pretty;
- near-copies: keep the stronger of two;
- anything that makes one motif take over the board.

Then three checks:

- **One family.** Could all these pins belong to one site? If two looks are fighting, pick one and
  drop the other. Do not average them.
- **Squint.** With eyes half-closed the board has one ground, one accent and one weight of type.
- **Spread.** Pins come from at least five different sites or makers, a third from outside the
  product's category, and three from outside the web. A board drawn from one or two sources
  produces a copy of them.

If a slot is empty after cutting, search again for that slot.

## Showing it

Show the contact sheet with the frame above it and a three-line read of the board, then ask one
question: **is this the taste?**

- New site or redesign: wait for the answer. Change the board, not the design, until it is yes.
- Small component or fix: do not wait; follow the project's `DESIGN.md`.
- User away, or said not to ask: carry on, and write at the top of the result that the board was
  not approved.

Mark the top of MOODBOARD.md with whose it is: built by the agent from the frame, built on the
owner's project board, or the owner's project board alone.

## Anchors

After the yes, give every section of every key page **one anchor pin**: hero, each content section,
proof, pricing, closing call, footer, nav, and the form if there is one. Write the table in
MOODBOARD.md: section, pin, what is taken, what changes.

- Anchors come from at least three different sources across a page.
- Neighbouring sections' anchors must agree on ground, type weight and spacing, or the page will
  look stitched.
- A section with no anchor sends you back to search. It is never designed from memory.

How to copy an anchor, and what may differ: `replicate.md`.

## Reading a board

**Open it and scroll the whole thing.** The first screen of a board is what the platform ranked,
not what was collected most.

- **Pinterest:** use the browser tool. For a profile, open the list of boards first and choose by
  name. Private boards load when the owner is signed in in that browser. Scroll until no new pins
  load. Open 5–10 pins full size; thumbnails hide grain, type and detail. Prefer page text for pin
  titles and source domains, and screenshots only for the visual read.
- **Are.na:** channels are public by default; note the source links.
- **Figma:** read frames with the Figma tools if connected; otherwise ask for an export.
- **Screenshots folder:** read every image.

**Extract**, and write each as a concrete, buildable statement:

| Axis | What to write down | Bad | Good |
|---|---|---|---|
| Palette | 4–6 named colours with approximate values, and their proportions | "dark and moody" | "graphite #2A2B2E as ground (~70%), signal orange #FF5A1F for single marks (~3%)" |
| Type character | width, weight, contrast, case, era; serif/sans/mono; named candidates | "bold fonts" | "wide heavy grotesk, tight; numerals in dot-matrix; mono for specs" |
| Layout | alignment, columns, where the visual sits, how sections are divided | "modern layout" | "split 5/7, text left, visual bleeding off the right edge; sections divided by hairlines" |
| Framing devices | how content is bounded | "techy" | "bracket corner marks instead of boxes; registration crosses" |
| Density | whitespace vs packed; grid visible or not | "clean" | "dense spec-sheet columns, small type, lots of labelled fields" |
| Imagery treatment | photo/illustration/3D, grade, crop, texture | "cool images" | "monochrome, high-contrast, scanlines, amber CRT glow" |
| Recurring motifs | anything appearing 3+ times | — | "serial numbers, hazard stripes, numbered callouts" |
| Motion hints | GIFs or video pins, implied movement | — | "flicker-on, typewriter reveal" |
| What's absent | what nobody pinned | — | "no gradients, no rounded cards, no people" |

Count rather than impress: "orange appears in 31 of 48 pins" beats "lots of orange".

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
allowed; the owner will notice the thing they pinned is missing.

When the board conflicts with research (board says dense and dark, category is credibility-driven
health), the board still wins on taste. Spend your judgement on making it legible and trustworthy
inside that taste, and note the tension once.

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
Several of these (mono labels, a dark ground, a single bright accent) appear on the defaults list
in `direction.md`. Here they are *chosen*, cited to the board and tuned, which is the difference
between a default and a decision.
