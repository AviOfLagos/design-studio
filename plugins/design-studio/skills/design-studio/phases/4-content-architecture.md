# Phase 4 — Content and architecture, then stack

**Content first** (`references/content.md`): decide per content type what is a short page, what is
a long read (chapters, contents with reading times, progress rail) and what must be its own page
(changelog, report-a-bug with real actions, install). Neither one giant document nor nine thin
pages. Give every page a **word budget**; cut copy that doesn't help someone act.

Then the page inventory, content model and rendering decision (`references/architecture.md`):
*will any URL be read by a machine that does not run JavaScript?* Also settle metadata per route
(`references/seo.md`), quality gates in scope (`references/quality-gates.md`), responsive strategy,
and redirects for any URL that moves.

**Exit:** `docs/ARCHITECTURE.md` (from `assets/ARCHITECTURE.md`) with content-type decisions, word
budgets, inventory, content model, stack decision record, metadata plan, scoped gates, redirect
map, known build problems.

**Next:** `phases/5-design-system.md`.
