# Delete `static/readme/` — 3.2 MB of unreferenced screenshots

**Priority:** Low

## Issue

`static/readme/` holds 13 PNGs (3.2 MB) of screenshots for a previous README. Grep across
`README.md`, `docs/`, `context/`, and `.github/`: zero references to `readme/` or any of the
filenames (`2019_1.png` … `boba_fett.jpg`). Gatsby copies the entire `static/` tree into every
build and every Pages deploy, so CI uploads and Cloudflare stores dead weight forever.

## Fix

`git rm -r static/readme/` (they stay in history — this is the project's own retire-artifacts
pattern, same as the deleted legacy `Image` component). Rebuild; diff `public/` to confirm only
`readme/` disappeared.

## Found by

2026-12 senior-dev audit
