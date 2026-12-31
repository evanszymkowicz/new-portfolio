# npm audit: 1 critical + 50 high — run `npm audit fix`

**Priority:** Low (static site)

## Issue

`npm audit` 2026-12-28: **83 vulnerabilities (1 critical, 50 high)**. The critical is
`cross-spawn` (command/argument injection — Windows-only vectors); the highs are transitive
Gatsby build dependencies (`immutable`, `lodash` prototype pollution via the
`@graphql-tools`/codegen chain, `body-parser`, `cookie`, `axios`).

Exposure note: this site ships only static files — none of these packages run for visitors.
The real surface is the GitHub Actions runner (`npm ci` + `gatsby build` on every push and
every fork-adjacent PR), i.e. build-time supply chain.

## Fix

Run `npm audit fix` (non-breaking), confirm `npm run build` still passes, commit the
`package-lock.json` delta. Whatever remains is waiting on Gatsby 5 upstream — record that in
this todo's file rather than chasing it per-PR. Dependabot's weekly group updates will keep it
from rotting.

## Found by

2026-12 senior-dev audit (package-lock check)
