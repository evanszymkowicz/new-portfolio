# Inline `getCurrentYear` and delete `src/utils/functions.js`

**Priority:** Low

## Issue

`src/utils/functions.js:1` exports a single one-liner, `getCurrentYear = () => new
Date().getFullYear()`, with exactly one call site: `src/components/Footer/index.js:1,7`.
A whole module (plus its import) to name a stdlib call. It is also a scheduled chore in
`context/todos/ts-migration/02-shared-utils.md`, which plans to convert the file to TS —
deleting it makes that section disappear instead.

## Fix

`src/components/Footer/index.js`: replace `getCurrentYear()` with `new Date().getFullYear()`,
drop the import, `git rm src/utils/functions.js`, and mark ts-migration section 02 done by
deletion. Footer year correctness is a visual check in `npm run dev`.

## Found by

2026-12 senior-dev audit
