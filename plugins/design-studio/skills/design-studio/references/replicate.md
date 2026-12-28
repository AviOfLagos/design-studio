# Build from the board

Contents: [The rule](#the-rule) · [Reading an anchor](#reading-an-anchor) · [What is copied](#what-is-copied) · [What changes](#what-changes) · [What is never copied](#what-is-never-copied) · [The side-by-side check](#the-side-by-side-check) · [When the anchor does not fit](#when-the-anchor-does-not-fit) · [Where the difference comes from](#where-the-difference-comes-from)

## The rule

**Nothing is laid out from memory.** Every section of every page has one anchor pin from the
approved board, and the section is built to match it. Layouts recalled from memory are the average
of everything, which is the generic look. A layout copied from a chosen reference is specific.

If a section has no anchor, stop and find one (`moodboard.md` → *Building the project board*). Do
not fill the gap with a layout you already know.

## Reading an anchor

Open the pin full size, and the live site if it has one. Write the measurements down before
writing any markup. A vague read gives a vague copy.

```
Section: hero            Anchor: <link>
Container    full-bleed ground, content max ~1200px, 80px side padding
Grid         12 cols; text cols 1–5, visual cols 6–12, visual bleeds off right edge
Alignment    text left, vertically centred on the visual
Type         headline ~6x body size, 2 lines, tight; one line of support text; label above in small caps
Spacing      label→headline 16, headline→support 24, support→buttons 40; section 160 top, 120 bottom
Actions      two buttons, first filled, second text-only with arrow
Surface      flat; visual sits in a 1px bordered frame, 12px radius, no shadow
Visual       product screen, 16:10, cropped at right
Moves        visual rises 20px and fades in once; nothing else
```

Give sizes as ratios and steps when exact pixels cannot be read. Note what the section does
**not** have (no badge row, no logo strip): leaving things out is part of the copy.

## What is copied

Exactly, from the anchor:

- structure: what is in the section and in what order;
- grid, alignment and proportions;
- spacing rhythm: the relative gaps inside the section and around it;
- type scale: how big the headline is against the body, weight, case, line count;
- surface: flat, bordered or raised; radius; how things are divided;
- component shape: buttons, cards, inputs, tags;
- composition of the visual: where it sits, its ratio, how it is cropped;
- how much is there. If the anchor has eleven words in the hero, so does this.

## What changes

Only these:

- **Colours:** the project's palette from the board.
- **Typeface:** the project's faces, chosen to match the anchor's character.
- **Words:** the product's own, written to the anchor's lengths.
- **Visuals:** the product's own screens, widgets, images or illustration, in the anchor's place
  and ratio (`visuals.md`).
- **Brand:** logo, name, marks.
- **What people need:** contrast, focus rings, target sizes, reduced motion, and the small-screen
  layout. Access always wins over the anchor.

Three more things outrank the anchor: the page's **word budget** (the anchor's word count is a
ceiling, not a target), the **frame**, and any rule in this skill's other guides (for example no
fake browser bar around a widget). Note each such change in the anchor table.

If you want to change something not on this list, the anchor is wrong for the section. Change the
anchor, not the copy.

## What is never copied

- Text, logos, photos, illustrations, icons, characters, video or code from the reference.
- One site from top to bottom. A page's anchors come from at least three sources.
- A look that is someone's trademark, so that a visitor would think this is their product.

Layout, proportion and spacing are the craft every designer learns from others. Their pictures,
words and identity are theirs.

## The side-by-side check

For every section, at the anchor's width:

1. Screenshot the built section.
2. Put it beside the anchor.
3. List every difference. Each one is either on the *What changes* list or it is drift.
4. Fix the drift. Repeat until only allowed differences remain.

Common drift: headline smaller than the anchor's, gaps evened out, an extra row of badges or
icons added, cards given shadows the anchor does not have, the visual shrunk into a box, centred
text where the anchor is left-aligned. Agents drift toward their habits; this check is what stops
it.

Rate each section **close**, **medium** or **loose**, honestly. Medium and loose are not finished:
go back to the anchor image and fix them, or swap the anchor. A section built from a thumbnail is
loose by definition: open the pin full size first.

Record the result in the anchor table in `docs/MOODBOARD.md`.

## When the anchor does not fit

- **Different amount of content** (anchor shows three features, the product has five): keep the
  anchor's grid logic and card design; change the count; note it.
- **No small-screen version:** find a mobile anchor for the nav and hero; for other sections stack
  in reading order and keep the anchor's spacing ratios.
- **Neighbouring anchors clash:** keep each one's structure, and take ground, type and spacing from
  the frame so they read as one page.
- **The anchor breaks a rule people rely on** (hidden navigation, unreadable contrast): keep the
  composition, fix the rule (`ux-principles.md`).

## Where the difference comes from

Copying anchors does not produce a copy of anything, provided the board was built well. What makes
the result its own:

- **A new combination.** These anchors, from different makers and fields, have not been put
  together before. That is why the board needs spread.
- **Far references.** Pins from outside the category and outside the web bring in things rivals
  do not have. Near references make you look like the rivals (design fixation).
- **The personality.** The interaction comes from what the product is (`personality.md`), which
  no reference has.
- **The product's own material.** Real screens, real data, real words.
- **One signature move.** The single thing invented for this site, declared in DIRECTION.md. Keep
  everything else familiar and make one thing new: most advanced yet acceptable (MAYA), and the one
  different thing is what is remembered (Von Restorff effect).

Copy the structure; make the content, the personality and one move your own.
