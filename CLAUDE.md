# CLAUDE.md

## Project Overview

Static landing/redirect page for **maoyeedy.github.io**, hosted on GitHub Pages. The site serves as a gateway linking to the author's portfolio and project pages. There are no frameworks, build tools, or dependencies — just plain HTML with inline CSS.

## Repository Structure

```
.github/workflows/static.yml   # GitHub Pages deployment workflow
index.html                      # Main landing page
404.html                        # Custom 404 page (same layout as index)
```

## Tech Stack

- **HTML5** with inline CSS (no separate stylesheets or JavaScript)
- **Google Fonts**: Plus Jakarta Sans (loaded via CDN with preconnect/preload)
- **GitHub Actions**: Deploys static files to GitHub Pages on push to `master`

## Deployment

Automatic via `.github/workflows/static.yml`:
- Triggers on push to `master` branch (also supports manual dispatch)
- No build step — uploads raw files as GitHub Pages artifact
- Uses `actions/deploy-pages@v2`

## Code Conventions

- **Font loading**: Uses `preconnect`, `preload`, and `onload="this.media='all'"` pattern for performance
- **Layout**: Flexbox-centered card design, mobile-responsive via viewport meta
- **Styling**: Inline `<style>` blocks, cornflowerblue links, drop-shadow on cards, 20px border-radius
- **Legacy links**: Commented out in HTML rather than deleted, preserved for reference
- **Both pages share identical structure** — `index.html` and `404.html` use the same card layout

## Development

No build or install steps. Edit HTML files directly and push to `master` to deploy.
