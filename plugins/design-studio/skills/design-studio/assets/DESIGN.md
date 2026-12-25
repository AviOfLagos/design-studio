# Design style guide: <project>

> The style guide for this project. Read it before any design or UI work, by a person or an agent.
> It says how this product looks, moves and speaks, so new work fits what is already here.
> Lives at the repo root as `DESIGN.md`. Written after Phase 5, corrected after Phase 7, and updated
> in the same change whenever the design changes. The reasons behind it are in `docs/DIRECTION.md`.

## How to use this guide

1. **Reuse first.** If a component or pattern below already does the job, use it as it is.
2. **Extend second.** If it nearly fits, add a variant to the existing component. Do not build a
   second component for the same job.
3. **New last.** Something truly new is designed with the design-studio skill, inside the rules
   below: semantic tokens only, the same type roles, the same shape and motion rules. Then add it to
   this guide.
4. **Do not repeat a layout out of habit.** The patterns below are a kit, not a template. A new page
   gets its own rhythm (see *Rhythm*), not a copy of the last page.
5. **Do not invent a second style.** No new colours, fonts, radii, shadows or easing outside the
   tokens. If the design needs one, change the token and this guide together.

## The product in one line

Personality: <the sentence from docs/BRIEF.md>

It behaves like: <the native object: a map, a manual, a ledger>

## The look in five rules

The five things that make this site this site. If a new screen breaks one, it is wrong.

1.
2.
3.
4.
5.

## Never here

What this design leaves out on purpose (from the mood board's "what's absent" and the direction).

-

## Colour

Tokens live in `<path>`. Components use the semantic names only.

| Token | Light | Dark | Used for |
|---|---|---|---|
| `--bg` | | | |
| `--bg-soft` | | | |
| `--ink` | | | |
| `--muted` | | | |
| `--accent` | | | <the only places the accent may appear> |
| `--line` | | | |
| `--danger` / `--ok` / `--warn` | | | messages only |

## Type

| Role | Face | Size token | Weight | Used for |
|---|---|---|---|---|
| Display | | | | |
| Heading | | | | |
| Body | | | | |
| Small / meta | | | | |
| Mono (if any) | | | | |

Case, tracking and line-length rules:

## Space and shape

- **Spacing scale:** <values>. Section gaps use only: <two or three values>.
- **Grid and widths:** <wide container, text container>.
- **Radius rule:** <which radius on which kind of thing>.
- **Lines and borders:** <weight, colour token, when used>.
- **Depth:** <shadow or surface-shift rule, light direction>.
- **Framing device:** <how content is bounded: corner marks, rules, cards>.

## Rhythm

How pages are paced (`references/rhythm.md`): the motif that repeats, where the peak sits, how quiet
sections look. Score of the home page for reference:

```
<section — intensity 1–5>
```

**The signature move:** <what it is and where it lives>. It appears once. Do not reuse it on other
pages; a new page needs its own single surprise or none.

## Components

Each is built once. Add variants; do not fork.

| Component | File | Variants | Notes |
|---|---|---|---|
| Button | | | |
| Input / textarea | | | |
| Select | | | |
| Checkbox / radio / switch | | | |
| Toast | | done · info · warning · failed | position: <where>; duration: <ms> |
| Dialog | | | |
| Tooltip / popover | | | |
| Skeleton | | | |
| Empty state | | | |
| Error state / 404 | | | |
| <project components: nav, card, widget…> | | | |

All states exist for each: default, hover, focus-visible, active, disabled, loading, error, success.

**Forms:** validate when a field is left, re-check while fixing, message under the field, focus the
first error on submit, submit button stays enabled. Details: `references/components.md`.

## Patterns in use

Page-level patterns already established. Reuse these for the same job.

| Pattern | Where it is used | Use it when |
|---|---|---|
| | | |

## Illustration, icons, widgets, 3D

- **Illustration system:** line, colours, shape language, perspective, detail level.
- **Icons:** set, stroke, size grid; which ones are custom.
- **Product widgets:** how they are framed; what data they show.
- **3D / media:** route used, lighting, poster and fallback rule.
- **Image treatment:** the one treatment applied to every image.

## Motion

- **Budget:** <how much motion this product allows>.
- **Allowed effects:** <the two or three in use, with file>.
- **Values:** response <ms>, entrance <ms>, easing <curve>, spring <values>.
- **The one orchestrated moment:** <what and where>.
- Reduced motion: opacity only or none.

## Interaction

From the personality: cursor, hover meaning, scroll behaviour, page model, target sizes.

## Voice

- Sentence case. Buttons say what happens. An action keeps its name from button to toast.
- Word budget per page type: <budgets>.
- Words we use / words we avoid:

## Themes and access

Themes shipped: <light, dark, system>. Contrast, focus ring style, minimum target size, keyboard
rules that every new screen must meet.

## Checking new work

Screenshot at 375px and 1440px in every theme and compare with the existing pages side by side. It
should look like the same hand made it, and not like a copy of the page next to it.

## Changes

| Date | What changed | Why |
|---|---|---|
| | | |
