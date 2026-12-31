# CHANGELOG claims features that don't exist in the code

**Priority:** Medium (docs accuracy)

## Issue

`CHANGELOG.md` `[Unreleased]` states:

- "Added: Pause/play button for the featured-projects carousel." — `ProjectsFeaturedSection/index.tsx`
  has no pause button and no autoplay state (`autoPlay={true}` static, line 57).
- "Changed: `ProjectsFeaturedSection` toggles carousel autoplay via React state." — no React
  state exists in that component.
- "Fixed: Nested `<main>` landmark ... removed." — one was removed;
  `ProfileIntroSection`'s `styled.main` still nests ([[32-nested-main-landmark]]).

Verified against the tree 2026-12-28. A changelog describing shipped-but-absent work is worse
than none: the next audit (or you, in six months) trusts it.

## Fix

Either restore the pause button (it's the fix for [[13-carousel-no-pause-control]] — ship it and
the line becomes true) or delete the two carousel claims and soften the `<main>` line to
"ProjectsListSection only". Do this when closing the linked todos, not before — the entries may
be leftovers of work reverted in `f4a2024`.

## Found by

2026-12 senior-dev audit (changelog-vs-code check)
