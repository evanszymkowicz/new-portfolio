# Magic hex values left in code — and the critical-style color actually mismatches the theme

**Priority:** Medium

> Rewritten 2026-12-28. The original todo listed `#e4e6ec` in `Menu/style.js`,
> `ProfileList/style.js` and `ProjectsListSection/style.js` — those sites now use theme
> tokens, so the original complaint is fixed. Re-grepping the tree found worse.

## Issue

1. `gatsby-ssr.js:22-29` injects a critical inline style `color: #E4E6EC` (blue-white) on
   `html`/`body`, but `GlobalStyle` (`src/style/global.js:159`) paints body text
   `colors.cream` (`#F5E9C8`, `src/style/theme.js:8`). Every page load renders text in one
   color, then jumps to another the moment the styled-components CSS applies — and `#E4E6EC`
   is not a theme token anywhere, so nothing keeps the two in sync.
2. `src/components/ProjectsFeaturedSection/style.js:35` (`background: #ffffff`) and
   `:49` (`background: #0a0a0a`) are raw hexes, violating the "no magic values" standard in
   `context/coding-standards.md`.

The `fill="#E4E6EC"` inside `Logo/circle.svg` / `assets/favicon.svg` is fine — asset files,
not CSS.

## Fix

1. Import `colors` from `src/style/theme.js` in `gatsby-ssr.js` and use `${colors.cream}` in
   the critical style (a plain string concat, it already imports from `src/`). One color,
   one source; the paint jump disappears with it.
2. Add `cardWhite`/`cardInk` tokens (or reuse `cream` if the design intent is off-white) to
   `theme.js` and reference them at both featured-card sites.

## Found by

refactor-scanner; escalated by the 2026-12 senior-dev audit
