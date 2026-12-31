# Dead `siteMetadata` fields — only `siteUrl` is consumed

**Priority:** Low

## Issue

`gatsby-config.js:2-8` defines `title`, `description`, `author`, `image` alongside `siteUrl`.
Grep over `src/`: no GraphQL query reads `site { siteMetadata }` anywhere — pages get their
strings from `src/utils/constants.ts` (`SITE_CONFIG`/`META`), and `SEO` never touches the
GraphQL layer. The only consumer of `siteMetadata` is `gatsby-plugin-sitemap` (for `siteUrl`).
The dead `description` is also one of the three copies of the typo in
[[28-meta-description-typo-duplicated]] — two sources of the same strings is how drift happens.

## Fix

Reduce to:

```js
siteMetadata: {
  siteUrl: "https://ews-tech.pages.dev", // per [[26-canonical-domain-unregistered]]
},
```

`npm run build` still emits a correct sitemap — confirm one `<loc>` in `public/sitemap-0.xml`.

## Found by

2026-12 senior-dev audit
