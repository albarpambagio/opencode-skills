---
name: cloudflare-pages-deploy
description: Deploy Next.js static sites to Cloudflare Pages using wrangler CLI and GitHub Actions. Covers project creation, wrangler.toml config, production/preview deploys, CI/CD with GitHub Actions, and common pitfalls (branch alignment, secret scope, accountId requirement). Use when the user wants to deploy a static site to Cloudflare Pages, set up a Pages deployment pipeline, fix a failing CI/CD Pages deploy, or configure wrangler for Pages. Do NOT use for Workers deployment (different subcommands).
---

# Cloudflare Pages Deployment

Deploy static sites to Cloudflare Pages via wrangler CLI + GitHub Actions.

## Quick Reference

| Task | Command |
|------|---------|
| Auth (browser) | `npx wrangler login` |
| Create Pages project | `npx wrangler pages project create <name> --production-branch <branch>` |
| Deploy directory | `npx wrangler pages deploy <dir> --branch <branch>` |
| List deployments | `npx wrangler pages deployment list --project-name <name>` |
| Auth check | `npx wrangler whoami` |

## One-Time Setup

### 1. Authenticate wrangler

`npx wrangler login` opens a browser for OAuth. Run with sufficient timeout — the terminal waits for the browser redirect callback to return. If running in a restricted environment (no browser), use Cloudflare API tokens instead via `CLOUDFLARE_API_TOKEN` env var.

### 2. Create Pages project

```bash
npx wrangler pages project create my-site --production-branch master
```

The `--production-branch` flag is **required**. This sets which branch maps to `project.pages.dev` (the canonical URL). Deployments to other branches get `{branch}.project.pages.dev` alias URLs.

### 3. Configure wrangler.toml

Minimal config for a Next.js static export:

```toml
name = "my-site"
compatibility_date = "2026-05-26"
compatibility_flags = ["nodejs_compat"]

pages_build_output_dir = "out"
```

`wrangler.toml` (TOML) is sufficient for static Pages. `wrangler.jsonc` (JSON) supports newer features but isn't needed unless using Workers bindings, D1, KV, etc.

## Deploy Workflow

### Local Development

```bash
npm run build                        # Generate static files to pages_build_output_dir
npx wrangler pages deploy out --branch master   # Deploy to production branch
npx wrangler pages deploy out --branch preview  # Deploy to preview branch
```

The deploy branch **must match** the project's production branch setting for the canonical URL to resolve. Deploying to a non-production branch creates an alias URL but the root `project.pages.dev` returns 404 until a production branch deployment exists.

### Common Pitfalls

**1. Production branch mismatch**
- Symptom: `project.pages.dev` returns 404, but `branch.project.pages.dev` returns 200.
- Cause: The `--branch` flag in `wrangler pages deploy` doesn't match the Pages project's production branch setting.
- Fix: Align both — `wrangler pages project create --production-branch <name>` and `wrangler pages deploy --branch <name>`.

**2. Account ID required in CI**
- Symptom: CI runner logs "Not logged in" even though `CLOUDFLARE_API_TOKEN` is set.
- Cause: `wrangler pages deploy` needs the account ID to locate the project. Interactive CLI prompts for it, but CI has no terminal.
- Fix: Pass `accountId` explicitly to the action, or set it in `wrangler.toml`:
  ```yaml
  - uses: cloudflare/wrangler-action@v3
    with:
      apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      accountId: 5efdc2e85ba37ce38b948335387786bb
      command: pages deploy out --project-name=my-site --branch master
  ```

**3. Secret scope in GitHub Actions**
- Symptom: Workflow fails with "Not logged in" despite correct token.
- Cause: The `CLOUDFLARE_API_TOKEN` is stored as a **GitHub Environment secret** (scoped to a specific deploy environment), not a **Repository secret** (available to all workflows).
- Fix: Use Repository secrets (Settings → Secrets and variables → Actions → Repository secrets). Environment secrets require an explicit `environment:` field in the workflow job.

**4. No `--dry-run` for pages deploy**
- `wrangler deploy` (Workers) supports `--dry-run`. `wrangler pages deploy` does not. Validate locally by running `wrangler pages deployment list --project-name <name>`.

**5. Path filters block manual triggers**
- If the workflow has `paths:` filters and you push an empty commit or trigger via `workflow_dispatch`, the paths filter may block it.
- Prefer: `on: push: branches: [master]` without paths unless build times are prohibitive.

## CI/CD: GitHub Actions

Recommended workflow for a Next.js static export:

```yaml
name: Deploy to Cloudflare Pages

on:
  push:
    branches: [master]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      deployments: write
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version-file: dashboard/.node-version
          cache: npm
          cache-dependency-path: dashboard/package-lock.json

      - name: Install & Build
        working-directory: ./dashboard
        run: |
          npm ci
          npm run build

      - name: Deploy
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: 5efdc2e85ba37ce38b948335387786bb
          workingDirectory: ./dashboard
          command: pages deploy out --project-name=my-site --branch master
          gitHubToken: ${{ secrets.GITHUB_TOKEN }}
```

### Secrets needed

| Secret | Where to create | Permissions |
|--------|----------------|-------------|
| `CLOUDFLARE_API_TOKEN` | GitHub → Settings → Secrets and variables → Actions → Repository secrets | Pages: Read + Write |

Generate the token at [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) using the "Edit Cloudflare Workers" template, scoped to Cloudflare Pages.

## Decision Guide

| Question | Answer |
|----------|--------|
| Static site with no server runtime? | Pages static export (this skill) |
| Need Workers/edge functions? | Use `workers` skill (different subcommands) |
| Want auto-deploy on git push? | GitHub Actions + wrangler-action |
| Need preview deployments for PRs? | Pages branch deployments (automatic with `--branch` flag) |
| CI failing to find project? | Add `accountId` to action inputs |
| `project.pages.dev` returning 404? | Check production branch setting vs deploy `--branch` flag |

## Retrieval Sources

When in doubt, fetch latest from Cloudflare docs:

- https://developers.cloudflare.com/pages/get-started/
- https://developers.cloudflare.com/workers/wrangler/commands/#pages
