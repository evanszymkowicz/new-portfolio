# Extract shared ExternalLink component

**Priority:** Medium

> Updated 2026-12-28 against current code (line refs refreshed, EmailMe claim removed).

## Issue

`target="_blank" rel="noopener noreferrer"` is hand-written in 6 places:

- `src/components/Menu/index.js:10-13,18-21`
- `src/components/ProfileContent/index.js:11-15`
- `src/components/ProfileListItem/index.js:6`
- `src/components/ProjectsListItem/index.js:24` — this one is worse: it uses Gatsby's
  internal `<Link>` with an `href` prop instead of a plain `<a>`; see [[35-external-rows-use-gatsby-link]].
- `src/components/ProjectsFeaturedSection/index.tsx:31-36`

An `ExternalLink` component means one place to keep `rel` correct. (`EmailMe` used to be on
this list; it is now a plain `mailto:` anchor with no `target`, so it no longer applies.)

## Fix

Create `src/components/ExternalLink/index.tsx` (`.tsx` per the migration rule):

```tsx
export default function ExternalLink({ href, children, className }: {
  href: string; children: ReactNode; className?: string;
}) {
  return <a className={className} href={href} target="_blank"
    rel="noopener noreferrer">{children}</a>;
}
```

Replace the call sites above. Do it together with [[35-external-rows-use-gatsby-link]] so
`ProjectsListItem` converts once.

## Found by

refactor-scanner (refreshed 2026-12 senior-dev audit)
