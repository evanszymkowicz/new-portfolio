# Featured project without an image vanishes instead of showing the CTA fallback

**Priority:** Medium

## Issue

`src/components/ProjectsFeaturedSection/index.tsx:16-22` filters out any featured edge lacking
`imageData` before rendering. But `docs/specs/per-category-featured-projects.md` explicitly
promises the opposite:

> "Project with `featuredCategories` but no `imageRelativePath`: Shows CTA fallback card
> (existing behavior in `ProjectsFeaturedSection`)" — and "DevMemory remains without an image —
> it will show the More Info CTA fallback."

Concrete case: mark a new project `featured: true`, forget the PNG, ship — it is silently absent
from the grid with no build error and no dev symptom. (That was DevMemory's state when the spec
was written; its PNG arrived later, hiding the divergence.)

## Fix

Pick one and make spec + code agree:

- **Smaller:** declare images required — update the spec's Edge Cases section to say image-less
  featured entries are dropped, and leave the filter.
- **Original intent:** render a text/CTA card when `!imageData && url` (reuse the existing
  `<a className="image-link">` + `.card` structure with the title, ~6 lines).

## Found by

2026-12 senior-dev audit
