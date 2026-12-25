# Quality gates

Contents: [Build hygiene](#build-hygiene) · [Accessibility](#accessibility) · [Four states](#four-states) · [Error pages](#error-pages) · [Performance](#performance) · [Not covered here](#not-covered-here)

These are what gets skipped when building fast. The user may choose to skip them — but that should
be a decision they make, not an omission they discover. Generate the backlog (`assets/backlog.md`)
so each becomes tracked work.

## Build hygiene

Learned the hard way; cheap on day one.

- **Content-hashed asset URLs.** Every CSS and JS file is served at a URL that changes when its
  contents change: `app.3f9a1c.css` from the bundler, or `styles.css?v=<short-hash>` stamped by a
  build step on a static site. Otherwise previews and CDNs serve a stale stylesheet and every review
  round starts with "that's already fixed". Hashed files get long-lived immutable caching; HTML gets
  `no-cache`. `scripts/verify.mjs` flags unhashed same-origin assets.
- **Old URLs keep working.** Any restructure ships with its redirect map, as 301s or redirect stubs
  (`architecture.md` → *Restructuring and redirects*). A 404 on a shared link is a stop-ship.
- **CSS specificity.** Don't let a type or element selector (`section`, `.section`) and a component
  class (`.cta`) both set padding or margin; they cancel unpredictably and section rhythm goes
  uneven. Own spacing in one layer: layout utilities or the section wrapper, not both. Prefer
  `:where()` for low-specificity defaults and cascade `@layer` for ordering.
- **Screenshot review** at 375px and 1440px with overflow and console checks after every milestone,
  not only at the end (`verification.md`).

## Accessibility

Build to WCAG 2.2 AA by default; scoping exemptions is not worth the retrofit risk, and in several
jurisdictions commercial sites are now legally required to comply.

- Native HTML before ARIA. A `<div>` with a click handler is a defect, and no ARIA beats bad ARIA.
- Visible `:focus-visible` indicator with `outline-offset`, plus `scroll-margin-top` so sticky
  headers never obscure the focused element.
- Hit areas ≥ 24×24 CSS px (the WCAG 2.2 AA minimum), achieved with padding; 44px is comfortable
  on touch, larger for kids. Every drag interaction needs a click or keyboard alternative; a
  pannable canvas needs keyboard panning and a list view.
- Skip link, one `<main>`, one `<h1>`, labelled landmarks, programmatic `<label for>` on every input.
- Contrast ≥ 4.5:1 for body text, ≥ 3:1 for large display and UI boundaries — in every theme.
- Honour `prefers-reduced-motion`, and never gate content behind an animation.
- Allow paste and password managers on auth fields.
- **Focus management**, the most common real failure in SPA and App Router stacks: on client-side
  route change, move focus to the new page's heading or a skip target, or the screen-reader user
  stays silently parked in the old page. Trap focus inside modals, restore it to the trigger on
  close, and prefer native `<dialog>` which does both for free.
- **Announce what changes.** A visual four-state pattern is invisible to a screen reader unless the
  region is `aria-live="polite"`. Form errors need programmatic association with their field and an
  announcement; a red border communicates nothing to anyone not looking at it.
- `lang` on `<html>`, correct for the content. Headings in order with none skipped — they are the
  primary navigation mechanism for screen-reader users.
- Alt text policy: describe function, not appearance; decorative images get `alt=""` rather than a
  filename; complex images get a longer description nearby.
- `forced-colors: active` and `prefers-contrast: more` handled — see `references/design-system.md`.

Automated tools catch roughly a third of issues. Run axe in CI across opened modals and form error
states, and still do a keyboard-only pass and a screen-reader pass before release.

## Four states

**Every data surface renders four states: loading, empty, error, populated.** No exceptions. This is
the single most common gap in fast-built apps, and the failure is silent — the user sees a blank
region and nobody is told.

- Skeletons match final layout dimensions, and delay ~200ms to avoid flicker on fast responses.
- Zero-data and zero-results are different copy. "You haven't added anything yet" with a primary CTA
  is not "No results for that filter" with a clear-filters action.
- Every error message carries an error ID the user can copy and send to support.

How these states, forms and toasts should look and behave: `components.md`.

## Error pages

Design the 404 and the error page: the site's header and footer, the site's voice, and at least
three ways out. The framework default is a white page with black text and no exit. Make sure an
error in one part of a page shows an error state there and leaves the rest working (in Next.js,
`error.tsx` per segment, `global-error.tsx` for the root layout, `not-found.tsx`).

## Performance

One priority image above the fold, nothing lazy-loaded there. Fonts via the framework's font module
with `display: swap`, subsetting, preload on the primary face, at most two weights. Explicit
dimensions on every image and embed. Virtualise lists past ~100 rows. Bundle analysis on every
release with a per-route JS budget enforced in CI. Every third-party script needs a named owner, a
measured cost, and a non-blocking loading strategy.

## Not covered here

Security, type checking, state management and automated tests matter, and they are not design. This
skill leaves them to the project's own engineering checks. Say so in the handover, so nobody
assumes a designed site has been security-reviewed.
