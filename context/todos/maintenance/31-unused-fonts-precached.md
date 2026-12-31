# ~550 KB of never-rendered font variants precached on every first visit

**Priority:** Medium (performance)

## Issue

`src/style/global.js:6-134` declares 17 `@font-face` rules: Roboto 300/400/700 plus **14**
Roboto Mono variants (weights 100–700, every one with an italic partner). `gatsby-config.js:69`
precaches every `woff2` in the build (`globPatterns: [... "woff", "woff2", "ttf"]`), and the
generated `public/sw.js` confirms all 16 files in the install manifest — so each new visitor's
service worker downloads ~712 KB of fonts during install.

Grepping the whole tree: no `font-style: italic`, no weight 100/200/500/600, and the only
`font-weight` in component styles is 400 (`ProfileList/style.js:7`; globals set headings to 300).
Roughly 11–12 of the 14 mono variants can never render.

## Fix

Delete the unused `static/fonts/*.woff2` files and their `@font-face` blocks (keep at minimum
RobotoMono-Regular, Roboto-Regular, Roboto-Light; decide Bold by eye). Then `npm run build`,
check `sw.js` size, and skim headings/body at 1200/768/480 widths to confirm nothing reflows to
a fallback font.

## Found by

2026-12 senior-dev audit
