# Risky filter/normalization logic has no test (and the spec tests a command that doesn't exist)

**Priority:** Low

## Issue

`src/components/ProjectsContent/index.tsx` holds the code that decides which projects a hiring
manager sees: `cleanRelativePath` (line 9, three-order prefix stripping), `buildEdges`' image
map (line 20), and the featured predicate (line 48). Findings [[29-featured-double-filter-defeats-featured-categories]]
and [[30-imageless-featured-projects-dropped]] are exactly the branch-matrix bugs a small table
test catches. Meanwhile `docs/specs/per-category-featured-projects.md` "Verification" step 3 says
"npm test — existing tests pass", but `package.json` has no `test` script — the spec was written
before Jest/RTL were retired (README "Retired 2026-10") and nobody updated it.

## Fix

Two honest options, pick one:

- **Stay test-free (smaller):** delete the stale `npm test` line from the spec's Verification
  section and replace it with the manual filter matrix ("click each category, count featured
  cards"). AGENTS.md already codifies lint/type-check/build/browser as verification.
- **One test only:** `node --test` needs no new dependency (Node 24 per `.nvmrc`); add
  `src/components/ProjectsContent/__tests__/filter.test.mjs` covering `buildEdges` path
  normalization + the featured predicate for ~8 data shapes, plus a `"test": "node --test src"`
  script. Do not re-introduce Jest.

## Found by

2026-12 senior-dev audit
