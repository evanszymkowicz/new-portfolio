# Convey active project filter state beyond color

**Priority:** Medium (a11y)

> Updated 2026-12-28: the `aria-pressed` half of this todo is DONE (buttons expose
> `aria-pressed` in `src/components/ProjectsListSection/index.js:27,33`). What remains is
> the color-only active state.

## Issue

`src/components/ProjectsListSection/index.js:23-36` + `style.js:27-58` — the category filter
buttons (currently `My Work`, `Client Delivery`, `HTML Emails`, plus `all`) signal the active
filter only by text color (`darkYellow` vs `creamMuted`, `style.js:48-57`). A color-blind user
cannot tell which filter is on. The stale `web`/`code`/`email` names and the removed
`[[07-low-text-contrast]]` reference from the original todo no longer apply.

## Fix

Add a non-color indicator to the `$active` rule in `ProjectsListSection/style.js` — e.g.
`text-decoration: underline` or a `font-weight` bump (two lines of CSS).

## Found by

ui-reviewer (refreshed 2026-12 senior-dev audit)
