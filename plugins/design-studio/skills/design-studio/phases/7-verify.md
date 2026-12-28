# Phase 7 — Verify

**Screenshot it and read the images**, at **375px mobile and 1440px desktop**, in every theme.
Check horizontal overflow and console errors on every route. Run `scripts/verify.mjs` if Node and Playwright are
already there; if not, take the screenshots with whatever browser is to hand (headless Chrome's
`--screenshot` and `--window-size` work) and do not install anything for it. Then the checklist in
`references/verification.md`.

- **Against the board:** each section beside its anchor pin. Any difference that is not colour,
  type, words, visuals or brand is drift: fix it.
- **Against the frame:** read the ten frame lines in `docs/BRIEF.md` and confirm each is true of
  what was built.
- **Rhythm:** zoom the full page out and find the peak, the rests and the motif returning.
- **Feedback:** trigger every moment (field error, failed submit, success, each toast, dialog,
  empty, failed load, 404) and look at it.
- **Principles:** walk the main task once against the principles chosen in DIRECTION.md.

Look cold, or hand the images to a subagent; fix the real defects, re-check what changed, stop.
Before calling it done, remove one accessory, then correct `DESIGN.md` to match what was built. If
the owner opted into build in public, add the shipped screenshots and a "shipped" post to
`docs/SOCIAL.md`.

**Do not ship while** any of these holds: a console error, horizontal overflow, unreadable text at
any breakpoint, a route that 404s (including old URLs), focus that disappears, contrast below
threshold in any theme, motion that ignores `prefers-reduced-motion`, a stock-styled toast, alert
or validation bubble, a section with no anchor, or a preview serving a stale stylesheet.

**Exit:** the checklist passes and the result was shown to the user beside the board.
