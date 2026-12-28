# Phase 5 — Design system and style guide

Tokens locked before the first component: primitive → semantic → component, components touch
semantic only. One accent, typefaces from Phase 3, fluid sizes, and light/dark/system from the
start, plus forced-colors and high-contrast. Spacing, radius and type steps are read off the anchor
pins, not picked from habit. `references/design-system.md`.

Then the **project's own feedback components**, in every state, before the pages that use them:
button, inputs, select, checkbox/radio/switch, toast, dialog, tooltip, skeleton, empty and error
states. Build the ones this project needs; skip the ones it has no use for. Their shape comes from
the board's detail pins. A library may supply the behaviour, never the look. Every colour, radius,
shadow and spacing value in them comes from the project's semantic tokens: a stock utility colour
or a framework's default ring (`border-red-500`, `ring-2`) on an error state is library styling,
not design. The check: would this component look the same in another project that uses the same
library? If yes, redesign it. `references/components.md`.

Then write **`DESIGN.md`** at the repo root from `assets/DESIGN.md`: the style guide any later
person or agent reads before designing, so new work fits without copying an old page or inventing a
second style. Point the project's agent instructions at it.

**Exit:** changing the accent and the two ground colours reskins the site with no other edit; every
theme passes contrast; the feedback components exist in every state; `DESIGN.md` is written.

**Next:** `phases/6-build.md`.
