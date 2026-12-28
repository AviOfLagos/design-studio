# Phase 0 — Define

Decide what this is and what it will look like in words, before looking at a single reference.
Everything later is tested against this page.

## 1. The brief

Read what exists: PRD, spec, deck, current site, brand assets, connected docs. If the subject isn't
stated, choose one concrete subject, audience and job, state it and carry on; the user can correct
it. Fill `assets/BRIEF.md`: product, audience, primary task, trust level, motion budget,
constraints, success, out of scope.

## 2. The personality

Derive it from what the product *is*, and let it drive interaction and structure, not only colour:
cursor, hover, scroll behaviour, page model (scroll, pages, canvas, journey), small interactions,
how much text. A maps product becomes a map you pan around; a vehicle-tracking product becomes a
trip you follow as you scroll; a kids product talks less and uses big targets; a security tool reads
like a field manual. Read `references/personality.md`.

## 3. The frame

The common ground for every page. Ten short decisions, each with its reason from this product's
context. First list **what the product can actually show** (real screens, photos, video, data,
people, or only words), because that decides most of the rest.

| Decide | Choices |
|---|---|
| Style | three plain words, plus the personality's native object |
| Ground and colour | dark, light or both; how many colours; where the accent is allowed |
| Type | the character of the display face and the body face |
| Hero | statement only · text beside a visual · full-bleed media · live product widget · interactive scene |
| Layout | mostly left-aligned and split · mostly centred · mixed, with the rule for which sections |
| Visual weight | widget-led · image-led · video-led · illustration-led · text-led |
| Density | airy · medium · packed |
| Shape and surface | sharp or soft corners; flat, bordered or raised |
| Motion | from the motion budget |
| Never | two or three things this site will not have |

Do not pick what the product cannot supply: no image-led frame without images, no widget-led frame
without a product to show. A product not built yet may be widget-led with sample data, marked as
sample. A frame that says one ground (light only, dark only) means one theme is built. How to decide each line: `references/moodboard.md` → *The frame*.

Write the frame into `docs/BRIEF.md`. It becomes the search list for the mood board and the test
every reference must pass.

**Exit:** `docs/BRIEF.md` has the brief, the personality and the frame, each stated without hedging.

**Next:** `phases/1-moodboard.md`.
