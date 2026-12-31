# Add pause/stop control to auto-advancing featured projects carousel

**Priority:** Medium (a11y — WCAG 2.2.2)

> Updated 2026-12-28 against current code (line refs refreshed; CHANGELOG discrepancy noted).

## Issue

`src/components/ProjectsFeaturedSection/index.tsx:52-63` — on mobile (<768px) the featured
projects render as a `react-responsive-carousel` with `autoPlay={true}` and `interval={10000}`,
`showArrows={false}`, `showStatus={false}`. There is no way to pause or stop it.

Two related facts:

- `CHANGELOG.md` `[Unreleased]` claims a "Pause/play button for the featured-projects
  carousel" and "toggles carousel autoplay via React state" — neither exists in the code.
  Either restore the feature or fix the changelog; see [[34-changelog-claims-unshipped-features]].
- The carousel is `display: none` on desktop but stays mounted with its 10-second timer
  running forever, re-rendering hidden cards — wasted work on every desktop session.

## Fix

Expose a pause/stop control (a small visible button, or pause-on-hover/focus plus a toggle),
or drop `autoPlay` entirely and let users advance manually. Any state added must stay in
`index.tsx` (TypeScript), not reintroduce JS breakpoint state for the grid/carousel switch
(`AGENTS.md` rule).

## Found by

ui-reviewer (refreshed 2026-12 senior-dev audit)
