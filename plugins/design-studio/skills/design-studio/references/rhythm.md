# Rhythm

Contents: [The idea](#the-idea) · [Five moves](#five-moves) · [Scoring a page](#scoring-a-page) · [Common flat pages](#common-flat-pages) · [Checking it](#checking-it)

## The idea

A good page works like a good piece of music. It has a beat you can feel, it builds tension, it
gives relief, it repeats what you should remember and it surprises you once. A page where every
section has the same size, weight and layout is a song played on one note: nothing is wrong with any
bar, and nobody remembers it.

Rhythm is decided per page in Phase 3, before build, and checked on the full-page screenshot in
Phase 7.

## Five moves

| Move | What it is on a page | How to build it |
|---|---|---|
| **Beat** | The steady pulse under everything | One spacing scale and one grid, kept everywhere. Section gaps come from two or three values, not ten. The beat is what makes a break noticeable |
| **Tension** | The reader leans in | Density rises, type gets larger or tighter, contrast goes up, a question is posed and not yet answered, an image is cropped so it continues off-screen |
| **Relief** | The reader breathes | A near-empty section after a dense one: one line, one image, lots of space. A calm ground after a loud one. Relief only works if tension came first |
| **Repeat** | The thing they will remember | One motif that returns three or more times in the same form: a shape, a frame, a phrase, a colour used for one job. Repeat the motif, not the layout |
| **Surprise** | The one break in the pattern | A single section that breaks the grid, the scale or the scroll direction. This is usually the signature move from `direction.md`. One per page; two cancel out |

Sections also need different **lengths**. Short, short, long reads better than three sections of
equal height. A section may be a single sentence.

## Scoring a page

For each key page, write the sections in order and give each an intensity from 1 (quiet) to 5
(loud). Intensity is the sum of size, density, contrast and motion. Then look at the line it draws.

```
Home
1  Hero: one line, the live widget         4
2  Three facts, small type, lots of space  2   relief
3  How it works, dense, numbered steps     3   building
4  Full-bleed demo that breaks the grid    5   surprise, the peak
5  One customer line, alone                1   relief
6  Pricing table                           3
7  Closing call to action, motif returns   4   repeat
```

Rules for the line:

- No three neighbours with the same number.
- One peak, placed after the midpoint or at the hero, never both at full strength.
- Every 4 or 5 is followed by a 1 or 2.
- The motif appears at the start, at the peak or just after, and at the end.
- The page ends higher than its quietest point: it closes on an action, not a fade.

Put the score in `docs/DIRECTION.md` under *Rhythm*. The builder follows it the way a player follows
sheet music: the notes are the content, the score says how loud.

**Journeys.** When the personality gives the page a route to follow (see the tracking example in
`personality.md`), the journey is the rhythm: stops are sections, the stretch between stops is
relief, and arrival is the peak.

**Apps and dashboards** have rhythm inside a screen rather than down a page: one loud element per
view (the number or action that matters), quiet everything else, and the same beat across views so
moving between them feels like one product.

## Common flat pages

- **The stack of equals.** Heading, paragraph, three cards, repeated six times. Fix: change section
  length and intensity; merge two sections; make one section a single line.
- **All loud.** Every section has an animation, a gradient and a big number. Fix: choose the peak,
  turn the rest down two steps.
- **All quiet.** Tasteful, even, forgettable. Fix: add the one surprise and let one section get
  dense.
- **Zebra.** Alternating image-left, image-right all the way down. It is a pattern, but it has no
  build-up. Fix: break it once at the peak.
- **No return.** A strong motif in the hero that never appears again. Fix: bring it back at the
  peak and the close.

## Checking it

On the full-page screenshot at 1440px, zoomed out until the text is unreadable:

- Can you point at the peak in one second?
- Do light and dark, dense and open areas alternate, or is it one grey band?
- Can you see the motif at least three times?
- Are section heights visibly different?

Then at 375px: relief sections must stay short. A quiet one-line section that becomes two screens
of padding on a phone is dead air, so reduce its spacing there.
