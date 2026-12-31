# Serve owned portfolio projects on evanwolf.online subdomains

**Priority:** Medium

## Issue

Projects in `src/data/projects.json` link out to vendor URLs — `homestand.pages.dev`,
`devmem-chi.vercel.app`, Netlify hosts — while the portfolio itself moves to `evanwolf.online`
(per `26-canonical-domain-unregistered.md`). Portfolio items served from a personal domain
(`homestand.evanwolf.online`) look intentional instead of like trial deployments.

**Depends on:** the domain being active on Cloudflare (prerequisite in todo 26).

## Fix — Homestand first (only item already on Cloudflare Pages)

1. Confirm the `homestand` Pages project lives in the same Cloudflare account; share/move it if not.
2. Pages → `homestand` → Custom domains → add `homestand.evanwolf.online`. DNS record and universal
   SSL are provisioned automatically once the zone is on Cloudflare.
3. Verify `https://homestand.evanwolf.online` serves the app.
4. Update `url` in `src/data/projects.json:15` → `https://homestand.evanwolf.online`; rebuild.

This is a data-only change on the portfolio side: link text is the project title and `url` is only
the `href` (`src/components/ProjectsListItem/index.js:24`,
`src/components/ProjectsFeaturedSection/index.tsx:33`) — no component work.

## Backlog candidates (each needs a platform move first — not committed)

- DevMemory — Vercel (`devmem-chi.vercel.app`); redeploy to Pages, then `devmemory.evanwolf.online`.
- Sparks Group, Interactive Strategies, Washington Design Center — Netlify; same pattern.
- HTML email demos — GitHub Pages file paths under `evanszymkowicz.github.io/emails/`; a subdomain
  does not map cleanly onto per-file URLs. Leave unless the whole set is moved.

Third-party/client items (ACF, NHLBI, DocGuide, OVHcloud, ALLRISE DC) are not owned — never
re-host these.

## Found by

Owner request 2026-12-31.
