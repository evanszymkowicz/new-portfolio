# Drop the 1-second forced-reload fallback in SW update handling

**Priority:** Low

## Issue

`gatsby-browser.js:31-35` — after `onServiceWorkerUpdateReady`, a `setTimeout` reloads the page
1s later "if controllerchange doesn't fire". Practical effect: a visitor mid-read gets their
page reloaded ~1s after any deploy lands while they browse, and if activation actually didn't
happen, the reload is into the *old* site anyway (the next visit gets the update regardless).
The `controllerchange` listener above it already covers the normal path.

## Fix

Delete lines 31-35 (the `setTimeout` block and its comment). Keep the `SKIP_WAITING`
postMessage + `controllerchange` reload. Re-verify once with `npm run build && npm run serve`:
make a content edit, rebuild, the open tab should reload exactly once via controllerchange.

## Found by

2026-12 senior-dev audit
