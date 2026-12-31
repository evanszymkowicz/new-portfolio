# Fix heading hierarchy on /projects page

**Priority:** Low (a11y)

> Updated 2026-12-28: `ProjectsTitle` has since become an `<h2>`
> (`src/components/ProjectsListSection/style.js:15-18`), which makes the original problem
> different, not smaller: the page now has NO `<h1>` at all.

## Issue

On `/projects`, the only section headings are the `<h2>` "Other Work"
(`src/components/ProjectsListSection/index.js:29`) and the filter button block. The featured
grid + carousel (`src/components/ProjectsFeaturedSection/index.tsx:50-63`) render above it
with no heading at all. A screen-reader user lands on an unlabeled region of project links,
and the document has no `<h1>`.

## Fix

Add a page-level `<h1>` ("Featured" or "Projects") above `ProjectsFeaturedSection` — either
inside `ProjectsContent/index.tsx` or as the featured section's own title — and keep
"Other Work" as an `<h2>` under it. One element plus a styled heading; convert the touched
file per the TS rule.

## Found by

ui-reviewer (refreshed 2026-12 senior-dev audit)
