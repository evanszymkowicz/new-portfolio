# /profile page is unreachable from the site

**Priority:** High

## Issue

`src/pages/profile.tsx` is one of the four built pages (it is the ONLY place the skills list
renders — the homepage passes `showSkills={false}` at `src/pages/index.tsx:40`), but nothing
links to it: the nav offers Home and Featured only (`src/components/Menu/index.js:29-34`).
Verified by grepping the built `public/` HTML for `href="/profile"` — zero matches. A visitor
can never reach it except by typing the URL (which, until [[26-canonical-domain-unregistered]]
is fixed, also fails).

## Fix

Owner call, then one line either way:

- **Keep:** add `<NavLink to="/profile">Profile</NavLink>` to the first `Nav` block in
  `src/components/Menu/index.js` (matches the existing `NavLink` pattern).
- **Delete:** remove `src/pages/profile.tsx`, `META.profile` in `src/utils/constants.ts`,
  and the `showSkills` prop plumbing in `ProfileContent` — or flip the homepage to
  `showSkills` so skills stay visible.

## Found by

2026-12 senior-dev audit
