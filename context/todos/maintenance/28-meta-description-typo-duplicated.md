# "based inWashington, D.C." typo ships live — and the sentence is hardcoded 3×

**Priority:** Medium

## Issue

The homepage `<meta name="description">` renders "Software Developer based inWashington,
D.C." — confirmed in the built `public/index.html`. The same string is written independently in
three places, so fixing it once is not enough:

- `gatsby-config.js:4` (`siteMetadata.description` — dead after [[39-dead-sitemetadata-fields]])
- `src/utils/constants.ts:26` (`META.index.description` — the one that renders)
- `src/components/SEO/index.tsx:31` (the fallback `description` default re-types it again)

## Fix

1. Add the missing space at all three sites.
2. In `SEO/index.tsx`, replace the hardcoded fallback with `META.index.description` (already
   imports `META`) — one string, no re-typing.

## Found by

2026-12 senior-dev audit
