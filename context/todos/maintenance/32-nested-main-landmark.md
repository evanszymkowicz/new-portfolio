# Nested `<main>` landmarks on home and /profile

**Priority:** Medium (a11y)

## Issue

`src/components/Layout.tsx:53` wraps every page in `<main id="main">` (the skip-link target —
that part is correct). `src/components/ProfileIntroSection/style.js:33` then styles `Content`
as `styled.main`, so on `/` (and `/profile`, while [[27-profile-page-unreachable]] stands) the
built HTML contains `<main>` inside `<main>` — confirmed: two `<main` tags in
`public/index.html`. A second main landmark nested in the first is invalid (AT exposes an
extra, ambiguous "main" region).

`CHANGELOG.md` `[Unreleased]` claims "Nested `<main>` landmark in `ProjectsListSection` removed"
— true for that one; this one survived under a different component.

## Fix

`Content = styled.main` → `styled.div` (or `styled.section`) in
`src/components/ProfileIntroSection/style.js:33`. One word; `main id="main"` stays the single
main. Verify with `grep -c "<main" public/index.html` after a rebuild.

## Found by

2026-12 senior-dev audit (found while checking CHANGELOG claims)
