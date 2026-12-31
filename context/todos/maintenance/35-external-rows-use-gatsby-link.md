# External project rows use Gatsby `<Link>` with `href` instead of `<a>`

**Priority:** Medium

## Issue

`src/components/ProjectsListItem/index.js:2,24-26` renders external project URLs through
Gatsby's internal-navigation `Link`, passing `href` (not `to`). Reading `gatsby-link`'s
source: with `to === undefined` production falls through to rendering a plain `<a>` and the
`href` survives the prop spread — so it *works today by accident*. In development every row
double-warns ("`to` is marked as required", "External link undefined was detected in a Link
component"), and if Gatsby ever defaults `to`, clicking "New Product Campaign" SPA-navigates
inside the portfolio instead of leaving it. The featured cards already use plain `<a>`
(`ProjectsFeaturedSection/index.tsx:31-36`) — the list disagrees with its sibling.

## Fix

`import { Link, ... }` → drop `Link` from the import; line 24 becomes
`<a href={url} target="_blank" rel="noopener noreferrer">`. Fold into
[[12-extract-external-link-component]] so `ProjectsListItem` is converted once. Verify in dev:
console warnings disappear, links still open in new tabs.

## Found by

2026-12 senior-dev audit
