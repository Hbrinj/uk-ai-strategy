# Research: GitHub Pages Deployment via GitHub Actions

This document covers everything needed to deploy the `Hbrinj/uk-ai-strategy` repository as a static site via GitHub Pages using GitHub Actions. The repo currently contains a single standalone HTML file (`buildingAiIntoTheWorkplaceStandalone.html`) at the root, along with two markdown files. The recommended approach is to use **GitHub Actions as the Pages source** (not branch-based deployment), paired with a redirect `index.html` so visitors landing on the root URL are sent to the correct page.

---

## 1. GitHub Pages Configuration Options

There are two ways to publish a GitHub Pages site:

### Option A: Deploy from a branch
- Configure in Settings > Pages > Source = "Deploy from a branch."
- Pick a branch (e.g., `main`) and a folder (`/` or `/docs`).
- GitHub automatically runs Jekyll on every push to that branch.
- Simple, but offers no control over the build/deploy pipeline.

### Option B: GitHub Actions (recommended for this repo)
- Configure in Settings > Pages > Source = "GitHub Actions."
- A workflow in `.github/workflows/` handles checkout, artifact upload, and deployment.
- No Jekyll processing unless you explicitly add it.
- Full control over what gets deployed and when.
- GitHub's own starter workflows now default to this approach.

### Recommendation
**Use GitHub Actions.** The repo has no Jekyll content, just raw HTML. Actions-based deployment skips Jekyll entirely, gives explicit control over what is published, and is the approach GitHub themselves recommend for non-Jekyll static sites. It also makes it trivial to add build steps later if needed.

---

## 2. GitHub Actions Workflow

The workflow uses three official GitHub actions. Below are the current latest versions (as of April 2026):

| Action | Latest Version | Purpose |
|--------|---------------|---------|
| `actions/configure-pages` | v6 | Enables Pages and extracts site metadata |
| `actions/upload-pages-artifact` | v5 | Packages a directory into a Pages-compatible artifact |
| `actions/deploy-pages` | v5 | Deploys the artifact to GitHub Pages |

### Required permissions (at the workflow level)

```yaml
permissions:
  contents: read    # To checkout the repo
  pages: write      # To deploy to Pages
  id-token: write   # OIDC verification of deployment source
```

### Reference workflow (based on GitHub's official static site starter)

```yaml
name: Deploy static content to Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Pages
        uses: actions/configure-pages@v6

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: '.'

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

### Key details
- `upload-pages-artifact` defaults to uploading `_site/` — we override `path` to `'.'` to upload the entire repo root.
- `deploy-pages` uses `${{ github.token }}` by default for authentication; no additional token configuration is needed.
- The `concurrency` block prevents overlapping deployments. `cancel-in-progress: false` ensures a running deployment finishes before the next one starts.
- `workflow_dispatch` allows manual triggering from the Actions tab.

---

## 3. Repo Settings Needed

The following must be configured in the GitHub repository settings (requires admin access):

1. **Navigate to** Settings > Pages (under "Code and automation" in the sidebar).
2. **Set Source** to "GitHub Actions" (not "Deploy from a branch").
3. **No branch or folder selection** is needed when using Actions — the workflow handles everything.
4. **Custom domain** — leave blank unless a custom domain is desired. If one is added later, it is configured in this same settings page (not via a CNAME file in the repo).
5. **Enforce HTTPS** — should be enabled (it is on by default for `github.io` domains).

No other repository settings changes are required. The `github-pages` environment referenced in the workflow will be created automatically on first deployment.

---

## 4. Index Page Handling

The main HTML file is named `buildingAiIntoTheWorkplaceStandalone.html`, not `index.html`. GitHub Pages serves `index.html` by default when a visitor hits the root URL (`/`). Without an `index.html`, visitors would see a 404.

### Options

| Option | Pros | Cons |
|--------|------|------|
| **Rename the file to `index.html`** | Simplest solution; no redirect needed | Loses the descriptive filename; may break existing links |
| **Create a redirect `index.html`** | Keeps the original filename; visitors are redirected transparently | Two files to maintain; tiny redirect delay |
| **Do both** | N/A — contradicts keeping the original name | N/A |

### Recommended approach: Create a small redirect `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="refresh" content="0; url=buildingAiIntoTheWorkplaceStandalone.html">
  <title>Redirecting...</title>
</head>
<body>
  <p>Redirecting to <a href="buildingAiIntoTheWorkplaceStandalone.html">Building AI Into the Workplace</a>...</p>
</body>
</html>
```

This keeps the original descriptive filename intact, allows future HTML files to coexist at the root, and ensures the root URL works immediately. The `<meta http-equiv="refresh">` redirect is instant (0-second delay) and works without JavaScript.

---

## 5. Edge Cases and Gotchas

### Jekyll processing
- When using Actions-based deployment, Jekyll does **not** run automatically. The `upload-pages-artifact` action packages files as-is.
- However, adding a `.nojekyll` file at the repo root is still a good defensive practice. It explicitly signals to GitHub Pages to skip Jekyll processing, which prevents issues with files or directories that start with underscores (e.g., `_site`, `_includes`). This repo currently has no such files, but it's cheap insurance.

### Permissions and OIDC
- The `id-token: write` permission is **mandatory**. GitHub Pages verifies deployment authenticity via OIDC. Without it, the deploy step will fail with a permissions error.
- The `pages: write` permission is also mandatory for the deployment to succeed.

### CNAME file
- Do **not** add a `CNAME` file to the repo unless a custom domain is being configured. A CNAME file alone does not configure custom domains — it must also be set in repo Settings > Pages.
- If a custom domain is added later, GitHub will automatically create a CNAME file via a commit, or it can be added manually.

### Public visibility
- GitHub Pages sites are **publicly accessible** even if the repository is private (on paid plans that support Pages for private repos). Be aware that all deployed content is public.

### Usage limits (GitHub Pages general)
- Published site size limit: 1 GB.
- Soft bandwidth limit: 100 GB per month.
- Soft build limit: 10 builds per hour (for branch-based deployment; Actions-based deployment is limited by Actions minutes instead).
- These are more than sufficient for this repo.

### Artifact behavior
- `upload-pages-artifact` creates an artifact named `github-pages` by default. The `deploy-pages` action looks for this exact name. Do not change one without changing the other.
- Default artifact retention is 1 day, which is fine since it is only needed during the deployment workflow.

### Concurrency
- The `concurrency` group setting in the workflow prevents race conditions when multiple pushes happen in quick succession. The `cancel-in-progress: false` setting is important for production deployments — it ensures a running deploy completes rather than being killed.

### Files deployed
- With `path: '.'`, everything in the repo root is deployed, including `content.md`, `slide-deck.md`, and the `.github/` directory. This is harmless but worth noting. If cleanliness is desired, a build step could copy only `*.html` files to a staging directory, but this adds complexity with no practical benefit for this repo.

---

## Summary of Findings

| Area | Decision / Finding |
|------|--------------------|
| Deployment method | GitHub Actions (not branch-based) |
| Workflow actions | `configure-pages@v6`, `upload-pages-artifact@v5`, `deploy-pages@v5` |
| Required permissions | `contents: read`, `pages: write`, `id-token: write` |
| Repo settings | Source = "GitHub Actions" in Settings > Pages |
| Index page | Create a redirect `index.html` pointing to `buildingAiIntoTheWorkplaceStandalone.html` |
| Jekyll | Add `.nojekyll` as defensive measure |
| Custom domain | Not needed now; configure in Settings > Pages if needed later |

---

## Plan

This plan is purely additive infrastructure. No existing files are modified. Three new files and one manual settings change are all that is needed.

**Architectural impact: None.** All changes are additive and fully reversible.

### Prerequisites

- Admin access to the `Hbrinj/uk-ai-strategy` GitHub repository (needed for Pages settings).
- Git CLI authenticated with push access to `origin`.

### Implementation Steps

#### 1. Create a feature branch

```bash
git checkout -b feat/github-pages-deploy
```

#### 2. Create `.nojekyll`

Empty file at repo root — tells GitHub Pages to skip Jekyll processing.

#### 3. Create `index.html`

Redirect page so `https://hbrinj.github.io/uk-ai-strategy/` sends visitors to the presentation.

```html
<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="refresh" content="0; url=buildingAiIntoTheWorkplaceStandalone.html">
  <title>Redirecting...</title>
</head>
<body>
  <p>Redirecting to <a href="buildingAiIntoTheWorkplaceStandalone.html">Building AI Into the Workplace</a>...</p>
</body>
</html>
```

#### 4. Create `.github/workflows/deploy-pages.yml`

```yaml
name: Deploy static content to Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Pages
        uses: actions/configure-pages@v6

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: '.'

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

#### 5. Commit and push the feature branch

#### 6. Configure repo settings (manual, requires admin)

1. Go to https://github.com/Hbrinj/uk-ai-strategy/settings/pages
2. Under **Build and deployment > Source**, select **GitHub Actions**
3. Confirm **Enforce HTTPS** is checked

This must be done before the workflow runs on `main`.

#### 7. Open a pull request

#### 8. Merge and verify deployment

### Verification Checklist

- [ ] Workflow runs successfully in the Actions tab
- [ ] `github-pages` environment is created under Settings > Environments
- [ ] Root URL (`https://hbrinj.github.io/uk-ai-strategy/`) redirects to the presentation
- [ ] Direct URL (`https://hbrinj.github.io/uk-ai-strategy/buildingAiIntoTheWorkplaceStandalone.html`) works
- [ ] HTTPS is enforced
- [ ] Manual dispatch works from the Actions tab
