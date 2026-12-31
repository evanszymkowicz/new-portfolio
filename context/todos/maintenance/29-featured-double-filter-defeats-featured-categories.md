# Featured double-filter silently defeats `featuredCategories`

**Priority:** Medium

## Issue

`src/components/ProjectsContent/index.tsx:48-61` builds the featured list category-aware
(including projects whose `featuredCategories` contains the filter — the whole point of the
field, per `docs/specs/per-category-featured-projects.md`), then line 72 pipes the result
through `filterByCategory` **again**, which requires `category.includes(filter)`.

Concrete case: add `"featuredCategories": ["My Work"]` to a `Client Delivery` project — exactly
the cross-category feature the spec designed for. It passes the featured filter, then the second
filter drops it; it appears in no view. Nothing today breaks only because every
`featuredCategories` value happens to also be in `category` — the data and the mechanism can
diverge at any edit with no symptom until someone notices a "featured" entry that never shows.

## Fix

Pass `featured` straight through: line 72 becomes
`<ProjectsFeaturedSection projects={featured} />` (the featured predicate already does category
logic; `others` at line 74 keeps its filter). One deleted call. Re-verify all category buttons on
`/projects` afterward — the current-data render must be pixel-identical.

## Found by

2026-12 senior-dev audit
