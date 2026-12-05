# Asset workflow

## Content layout

- Keep the live static site at the repository root.
- Put approved, page-referenced raster art in `assets/published/`.
- Keep source art, prompt experiments, and unapproved studies in `assets/workbench/`.
- Put expanded narrative or technical source notes in `stories/`.

## Publishing assets

1. Preserve original artwork in `assets/workbench/`.
2. Export approved raster artwork as an appropriately sized WebP into `assets/published/`.
3. Add accurate `alt` text and reference only approved files from `index.html`.
4. Check image dimensions, visual quality, file size, and live references before publishing.

## Before handoff

- Keep the site buildless and self-contained: no required external fonts, build service, or runtime.
- Run `git diff --check` and verify that `index.html`, `robots.txt`, `llms.txt`, and `favicon.svg` are served from the site root.
- Keep native deployment files in `deploy/`; the static site listens locally on port `8085` and is exposed through Tailscale Serve.
