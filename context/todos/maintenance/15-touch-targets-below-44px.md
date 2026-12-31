# Increase remaining mobile touch targets to 44px minimum

**Priority:** Medium (a11y)

> Updated 2026-12-28: Logo and FilterButton are now compliant; two targets remain.

## Already fixed since this todo was filed

- `Logo`: anchor has a 44px hit pad via `&::after { inset: -11px; }`
  (`src/components/Logo/style.js:39-41`).
- `FilterButton`: `min-height: 44px` (`src/components/ProjectsListSection/style.js:36`).

## Issue

Still below the 44×44px recommendation:

- `ToggleMenu`: 36×36px — `src/components/ToggleMenu/style.js:14-15`. Needs +8px.
- Mobile drawer links: `NavItem` gives a ~0.9rem line (~14px) only 0.5rem vertical padding
  (≈30px tap height) — `src/components/Menu/style.js:71-78`.

## Fix

Bump `min-width`/`min-height` to `44px` on ToggleMenu, and `padding: 0.75rem 0` on `NavItem`
(hit area only, visual size unchanged).

## Found by

ui-reviewer (refreshed 2026-12 senior-dev audit)
