# Visuals: illustration, widgets, 3D

Contents: [Choose per section](#choose-per-section) · [Illustration](#illustration) · [Icons](#icons) · [Product widgets](#product-widgets) · [3D](#3d) · [Generated images](#generated-images) · [Rules for all of them](#rules-for-all-of-them)

Text and boxes alone make a page that reads fine and looks like every other page. The visuals are
where a site becomes its own. They are also where a site most often looks cheap, so each kind has
one rule: **make it a system, and make it from the product.**

## Choose per section

Decide in Phase 3, per section, what the visual is. Write it in DIRECTION.md.

| The section needs to | Use | Not |
|---|---|---|
| Show what the product does | A **product widget**: a small working piece of the real interface | A flat screenshot in a browser frame |
| Explain an idea or a process | **Illustration** or a diagram drawn in the site's system | Stock icons in circles |
| Show a physical or spatial thing | **3D**, a photo, or a turntable video | A floating abstract blob |
| Give a moment of feeling | One strong image, treated to the palette | A decorative gradient |
| Do nothing visual | Type and space | A picture added because the section "felt empty" |

Not every section gets a visual. An empty-feeling section is often a relief section doing its job
(`rhythm.md`).

## Illustration

An illustration system is five decisions, written once and never broken:

1. **Line:** one stroke weight (or none, shapes only), one cap and join style.
2. **Colour:** a subset of the site palette, usually ink plus the accent plus one tint. No colours
   that are not tokens.
3. **Shape language:** geometric, hand-drawn, technical drawing, cut paper. Taken from the mood
   board or the product's world.
4. **Perspective:** flat, isometric or one fixed angle. Never mixed.
5. **Detail level:** how much is drawn. A spot illustration and a hero must look like the same hand.

How to make them:

- **Draw them as SVG in code.** Inline SVG that uses `currentColor` and the CSS tokens follows the
  theme for free, scales cleanly and weighs little. For technical, diagram or geometric styles this
  is the best route and needs no other tool.
- **From the product's world.** A map product is illustrated with contour lines and survey marks; a
  finance product with ledger rules and stamps; a security tool with exploded diagrams and callouts.
  Start from real objects and documents of that world.
- **From the owner's assets** when they exist. Trace, crop and treat them to the system.
- **Animated illustration:** animate the SVG's own strokes and transforms (a line that draws, a part
  that moves). Lottie or Rive only when the motion is complex and someone will maintain the file.

Avoid: mixed sources, the flat-people corporate style, illustrations that could sit on any site, and
any image with visible AI artefacts.

## Icons

One set, one stroke weight, one size grid. Match the stroke to the body text weight. Draw the three
to six icons the product is known by yourself; take the rest from a single library. An icon beside a
word must add something; if the word is enough, drop the icon.

## Product widgets

The strongest hero for a product is the product, small and working. A widget is a piece of the real
interface, rebuilt as a component with believable data, that a visitor can touch.

- **Build it from the real design tokens and components,** not a picture. It then stays sharp at
  every size, follows the theme and can move.
- **Believable data:** real names, real numbers in realistic ranges, the actual states. Never
  "Lorem" or "User 1".
- **One job each.** A widget shows one thing the product does: a message being sorted, a route
  being tracked, a score being worked out. Three small widgets beat one screenshot of a full
  dashboard.
- **Let it move once or respond.** Play the action when it scrolls into view, or let the visitor
  click, type or drag. Motion follows `motion.md`; it stops under reduced motion and shows the end
  state.
- **Frame it in the site's way,** using the framing device from the mood board, not a fake browser
  bar.
- **Sizes:** design it at the width it will have on a phone first. A widget that only works at
  1200px gets replaced by a still on mobile, which is a second design to maintain.
- **Not interactive means not focusable.** A widget that is only a demonstration is `aria-hidden`
  with a text description beside it. One that can be used must work by keyboard.

Grids of widgets of different sizes work when each cell holds a different working thing. A grid of
cells that each hold an icon, a heading and a sentence is the card kit from the defaults list.

## 3D

Use 3D when the thing is a real object or a real space, or for the one surprise on the page. Never
as background decoration.

Pick the cheapest route that gives the effect:

| Route | Use when | Cost |
|---|---|---|
| **CSS 3D transforms** | Cards, layers, tilting a widget, a simple turn | Almost none. Try this first |
| **Pre-rendered video or image sequence** | A fixed turntable or a scroll-driven spin of a product | A media file. No runtime 3D, works everywhere |
| **`<model-viewer>`** | Showing one model the visitor can turn | Small script, handles loading, touch and AR |
| **Spline or a similar hosted scene** | A designer supplies the scene | Heavy runtime; check the weight before agreeing |
| **Three.js / React Three Fiber** | The scene reacts to data, scroll or input in ways video cannot | Largest. Needs real care |

Rules for anything using WebGL:

- **A still image first.** Render a poster of the scene, show it at once, and swap in the live scene
  when loaded. The poster is also what shows with reduced motion, no WebGL or a slow device.
- **Load late.** Dynamic-import the 3D code; never in the main bundle. Start loading when the
  section is near the viewport.
- **Stop when unseen.** Pause the render loop when the canvas is off-screen or the tab is hidden.
- **Cap the cost.** Device pixel ratio at most 2, at most 1.5 on phones. Models as compressed GLB
  (Draco or Meshopt), textures as KTX2 or WebP, each scene ideally under 2 MB.
- **Light it like the site.** Light direction and colour come from the supporting system in
  DIRECTION.md, and materials use the palette. A scene with default grey lighting looks pasted in.
- **It must not hold the page.** The headline and the main action are readable and usable before
  the scene arrives, and the scene never traps scroll or touch.
- **Describe it.** The canvas gets a text alternative; anything the scene tells the visitor is also
  in the text.

Where models come from: the owner's CAD or product files, a model made for the project, or a
licensed library. Check the licence. Simple forms (a card, a coin, a phone, a box, a globe) are
better built from basic shapes in code than downloaded.

## Generated images

If an image tool is available, it may be used for textures, backgrounds and photographic stills,
under these rules: one written style prompt reused for every image, colours graded to the palette
afterwards, no text inside the image, no people's faces presented as real customers, and every image
checked at full size for artefacts. Illustrations with a strict system are better drawn as SVG than
generated.

## Rules for all of them

- One system per kind, written in DIRECTION.md and copied into `DESIGN.md`.
- Everything uses palette tokens and survives light and dark.
- Explicit width and height or aspect ratio on every image, video and canvas, so nothing jumps.
- Only one visual above the fold loads with priority; the rest load lazily.
- Each visual has a still, accessible fallback.
- Before shipping, remove the weakest visual on each page.
