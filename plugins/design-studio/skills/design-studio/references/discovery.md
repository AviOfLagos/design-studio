# Discovery

Contents: [Intake](#intake) · [Competitors](#competitors) · [Ideas from other industries](#ideas-from-other-industries) · [Validating a reference](#validating-a-reference) · [Mining user reviews](#mining-user-reviews) · [Problem research](#problem-research)

## Intake

Read everything the user has before searching for anything: PRD, spec, pitch deck, existing site,
brand assets, résumé, competitor list. Connected tools (Drive, Notion, GitHub) often hold the real
brief. Ask for what's missing only if the user is present and the gap is load-bearing.

Then write the brief (product, audience, primary task, trust level, motion budget,
personality and the frame) *before* looking at a single competitor or craft reference. Design fixation is well
documented: exposure to examples causes designers to reproduce their features unconsciously,
including their flaws. The brief is what you filter references through, so it has to exist first.

The project's mood board is different, and it comes earlier (Phase 1): its pins were chosen on
purpose, from many sources, and the build copies their layouts (`replicate.md`). What fixation warns
against is drifting into one competitor's or one award winner's look without having chosen it.

## Competitors

Identify 5–8 direct competitors (3 is enough for a single page). List them in the proposal so the
user can add or drop one; do not stop to ask.

Extract only two things:

- **Conventions you must not break.** Nav position, primary flow order, form patterns, what the
  pricing page is called. People spend most of their time on other sites, so yours should work
  the way those do. Breaking a learned affordance costs comprehension and buys nothing.
- **The category's visual default.** What everyone in this niche looks like. You need it named
  precisely so you can decide, deliberately, how far from it to sit. Going too far off costs
  credibility in conservative categories and wins attention in creative ones.

Label the list **constraints, not inspiration**, cap the time you spend here, and do not return to
it during ideation. Near-field examples maximise fixation and minimise novelty.

## Ideas from other industries

The uncommon step, and the one that produces ideas competitors don't have: borrow how a different
industry solved the same kind of problem. An unusual example from a nearby field beats a random one
from a far field.

Pick the industries to borrow from by:

1. **Same shape of task.** The same underlying problem in a different business. A big commitment
   that cannot be undone: airline booking ↔ money transfer ↔ buying insurance. Comparing options
   that differ in many ways: property ↔ business software ↔ hotels. Trust built step by step:
   dating ↔ marketplaces ↔ freelancer platforms. Watching dense live data: cockpits ↔ trading
   screens ↔ server monitoring.
2. **Higher stakes than yours.** Failure costs more there, so the patterns are more refined.
3. **Older and more competitive.** Shop checkouts have twenty years of testing behind them, which
   is why they are the standard source for any sign-up or payment flow.
4. **Strict rules.** Government, healthcare and banking were forced to be clear.

Then **write down what maps to what**:

```
their thing        → our thing
their constraint   → our constraint
their goal         → our goal
```

Anything that doesn't map is only surface, and copying surface gains nothing.

**The limit:** borrow structure, order, tone, density and moments of delight. Do not borrow where
the navigation sits, what the cart icon looks like or how forms work. Novelty in the basic controls
is only cost.

## Validating a reference

Search results for "best design inspiration" are dominated by affiliate listicles, and award sites
have their own biases — juries weight visual craft far above usability, and submission is paid,
which selects for agencies with marketing budgets. So a reference earns its place only on evidence.

Require **at least 3 of 6**:

1. Independent sightings across venues that don't share a curator.
2. A jury award with disclosed criteria (Awwwards publishes weights and eliminates outlier scores).
3. A named practitioner citing it. Search `site:news.ycombinator.com "<domain>"` and the same on
   reddit.com. Adversarial venues surface the performance and accessibility problems jury sites miss.
4. Corroboration in a shipped-flow library (Mobbin, Refero, Page Flows) — proof it's a real product,
   not a concept shot.
5. Survives a Lighthouse run and a keyboard-only pass.
6. Still live and structurally unchanged 12+ months on. Anything that lasted is load-bearing.

Sort survivors into two buckets and keep them separate:

- **Benchmark** — borrow structure, flow and interaction.
- **Visual reference only** — borrow art direction; ignore its UX entirely.

Conflating these is how a site ends up beautiful and unusable.

## Mining user reviews

Only when the product or its competitors have users. This is where feature decisions stop being
guesses.

1. **Frame the sample first.** Sources, date window (last two product versions — older reviews
   describe a product that no longer exists), rating strata, target N.
2. **Stratify; never use the default sort.** Platform default is ranked by helpfulness, which is
   popularity. Sample across 1★–5★ and **oversample 2★ and 4★** — they carry the most diagnostic
   detail. 1★ skews to rage and billing; 5★ to content-free praise.
3. **Pull every source, not just app stores.** App Store and Play for product friction; G2,
   Capterra, TrustRadius for B2B buying criteria and switching reasons; Trustpilot for billing,
   support and trust; **Reddit and Discord for the most honest signal**, including what people
   switched *to*; public issue trackers for reproducible bugs.
4. **Find the themes first.** Read 100–150 reviews and group them into themes. Fix that list,
   then sort the rest into it. If more than about 10% fit no theme, the list is wrong.
5. **Tag four axes:** theme, sentiment, severity (0–4, as frequency × impact × persistence), and
   frequency. Tag lifecycle stage separately — the same complaint means different things during
   evaluation versus cancellation.
6. **Rank by severity × frequency**, then read the verbatims of the top themes. Counts tell you
   where; verbatims tell you why.
7. **Weight competitor 2★–3★ reviews highest.** Unmet demand from people already in-market, in their
   own words. Competitor 5★ reviews give you the table stakes you cannot omit.

Pitfalls worth stating in your writeup: mostly very happy and very unhappy people write reviews, so
the average rating is not the average experience; churned users don't review, so the corpus systematically excludes the
people whose problems were fatal; incentivised reviews are common enough that regulators wrote rules
about them (watch for date bursts, single-review accounts, identical phrasing, generic praise naming
no feature); rating is not severity, so code the text rather than the star; and English-only
sampling drops exactly the markets with the worst localisation.

Report frequencies as rates against corpus size, never raw counts, and triangulate any theme against
analytics or a few interviews before it becomes a roadmap item.

## Problem research

After competitors and reviews, research the problem itself across forums, app stores, Reddit, X,
Stack Overflow and GitHub issues: `problem-research.md`.
