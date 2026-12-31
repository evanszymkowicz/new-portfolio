# Point the site at the purchased domain — evanwolf.online

**Priority:** High

## Status

`evanwolf.online` was purchased 2026-12-31, unblocking the "when a new domain is bought" fix this
file was originally filed for. The interim "make pages.dev canonical" fix is **withdrawn** — moot.
The old domain (`www.evanwolf.tech`, still in `src/utils/constants.ts:2` and `gatsby-config.js:5`)
remains dead and will be replaced outright.

## Prerequisite — the domain is not on Cloudflare yet

Verified 2026-12-31: NS is `dns{1,2}.registrar-servers.com` (Namecheap) with the A record on
Namecheap's parking IP `162.255.119.229`. Cloudflare Pages custom domains require the zone to be
active on Cloudflare, so this leads every other step:

1. Cloudflare dashboard → Add site → `evanwolf.online` (Free plan is fine; registrar can stay
   Namecheap).
2. Copy the assigned Cloudflare nameservers into Namecheap → Custom DNS.
3. Wait for propagation (minutes–24h). Verify: DoH query for `type=NS` on `evanwolf.online`
   (`https://cloudflare-dns.com/dns-query?name=evanwolf.online&type=NS`) returns Cloudflare servers.

## Fix

1. Pages → `ews-tech` project → Custom domains: add `evanwolf.online` and `www.evanwolf.online`.
2. Canonical choice: apex `https://evanwolf.online` (www then just resolves, no redirect rule needed
   for a portfolio). Revisit only if duplicate-content reports ever surface.
3. Set both `siteUrl` sources to `https://evanwolf.online`:
   `src/utils/constants.ts:2` and `gatsby-config.js:5`.
4. `npm run build`; confirm `public/index.html` canonical/`og:url` and `sitemap-0.xml` `<loc>`
   entries use the new domain.
5. Update `README.md` URL references (line 112, including the `https::/ews-tech.pages.dev` typo, and
   any repo-name badges — see the repo-rename plan).
6. Optional: Cloudflare Redirect Rule with a hostname match on exactly `ews-tech.pages.dev` → 301 to
   the domain, so links shared before the swap keep working. Do not use a wildcard match — PR
   previews and commit deployments live at `<hash>.ews-tech.pages.dev` and must stay reachable.
7. Follow-on: `context/todos/maintenance/39-dead-sitemetadata-fields.md` samples `siteUrl` as
   `ews-tech.pages.dev`; its example should track this domain instead.

## Found by

2026-12 senior-dev audit; amended 2026-12-31 on domain purchase.
