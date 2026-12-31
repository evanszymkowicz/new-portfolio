# Retire remaining migration artifacts once TS conversion lands

**Priority:** Low (do last, after sections 01-06)

## Scope

> Refreshed 2026-12-28: most of this section is done — `src/components/Image/` is deleted and
> `grep -rn prop-types src package.json` returns nothing. What remains:

- Re-run the JS/TS file count (`find src -name "*.js" -o -name "*.jsx" | wc -l` vs the
  `.ts`/`.tsx` count) and update the figures in `AGENTS.md`'s "Known state" and
  `README.md` (line 49: "94.2% JavaScript") once sections 01-06 are merged — the "~94% / 6%"
  claim in `AGENTS.md` is already stale (32 JS / 13 TS files as of 2026-12-28).
- With `src/utils/functions.js` slated for deletion by
  [[41-inline-getcurrentyear-delete-functions]], section 02 may vanish by deletion instead of
  conversion.

## Verify

- `npm run lint`, `npm run type-check`, `npm run build` must stay clean after deletions
  (no `npm test` exists — see `AGENTS.md` "Known state").
