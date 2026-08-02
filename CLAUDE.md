# CLAUDE.md

Guidance for Claude Code working in this repository.

## Project

Single-page CV site for svenlito.com, built with Hugo (no theme). One layout
(`layouts/index.html`) holds the page shell, inline CSS, and email-obfuscation
JS; sections are composed from partials in `layouts/_partials/`. All CV content
lives in `data/cv.yaml` and renders via `hugo.Data.cv` — `content/_index.md`
carries front matter only. Deployed to GitHub Pages via GitHub Actions.

## Commands

```bash
just dev     # hugo server -D (with drafts) — local dev
just build   # hugo --minify → public/
```

## Dev Environment

devbox provides hugo, node, just, and pre-commit. Auto-loads via direnv
(`.envrc`), or run `devbox shell`.

## Architecture

- `data/cv.yaml` — all CV content (single source of truth)
- `layouts/index.html` — page shell, `<head>`, inline CSS, email-reveal script
- `layouts/_partials/` — section-header, skill-row, experience-entry, earlier-role, oss-entry, tag-group, cert-group
- `content/_index.md` — front matter only (title)
- `hugo.toml` — site config; Cloudflare Web Analytics token
- `static/fonts/` — self-hosted woff2 (no CDN)

## Deploy

Push to `main` → `.github/workflows/deploy.yml` builds with Hugo, then generates
`public/sven-lito-cv.pdf` from the rendered site (headless Chrome prints
`/?pdf`), and publishes to GitHub Pages.
