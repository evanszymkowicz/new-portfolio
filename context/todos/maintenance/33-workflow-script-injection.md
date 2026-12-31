# PR branch name interpolated into workflow JavaScript

**Priority:** Medium (CI security)

## Issue

`.github/workflows/preview-cloudflare.yml:59,73` splices `${{ steps.deploy.outputs.preview_url }}`
and `${{ github.head_ref }}` directly into the `actions/github-script` source. A branch name may
contain `'` (git refs allow it), so a branch like

    x';github.rest.issues.createComment({issue_number:1,body:'pwned',owner:context.repo.owner,repo:context.repo.repo});//

opens a same-repo PR whose comment step executes attacker JS with the job's token
(`pull-requests: write`, `deployments: write`). Fork PRs usually die earlier (no Cloudflare
secrets), which makes this quiet rather than safe — the pattern is one secrets-scope change
away from exploitable, and the token can already spam/fake statuses on the repo.

## Fix

Pass values through `env`, never into the script body (two lines):

```yaml
        env:
          PREVIEW_URL: ${{ steps.deploy.outputs.preview_url }}
          HEAD_REF: ${{ github.head_ref }}
```

then `process.env.PREVIEW_URL` / `process.env.HEAD_REF` in the script. No behavior change.

## Found by

2026-12 senior-dev audit
