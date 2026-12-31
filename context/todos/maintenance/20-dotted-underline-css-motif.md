# Extract repeated dotted-underline CSS motif to a shared helper

**Priority:** Low

> Updated 2026-12-28 against current code: four occurrences (404 page added), line refs fresh.

## Issue

The same dotted-underline decoration is hand-composed in four styled components:

- `src/components/JobListItem/style.js:5` — `border-bottom: 1px dotted ${colors.darkRed}`
- `src/components/ProfileIntroSection/style.js:42` (link hover swaps to `darkYellow`)
- `src/components/ProjectsListSection/style.js:88` (`StyledEmailMe`)
- `src/pages/404.jsx:40` (`BackToHome`)

Three of the four also carry a near-copy hover treatment. Changing the motif means four edits.

## Fix

Extract to `src/style/shared.js` (next to `focusVisible`):

```js
export const dottedUnderline = css`
  border-bottom: 1px dotted ${colors.darkRed};
  &:hover { border-bottom-color: ${colors.darkYellow}; }
`;
```

and reference it at all four sites. Do it alongside the TS migration of the touched files
(`context/todos/ts-migration/02-shared-utils.md`).

## Found by

refactor-scanner (refreshed 2026-12 senior-dev audit)
