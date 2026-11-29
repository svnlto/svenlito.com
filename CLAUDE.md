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
- `data/tokens.json` — design tokens, copied verbatim from the "Sven Lito" Claude Design System artifact; `_partials/tokens.html` turns them into CSS custom properties (day, night, print)
- `layouts/index.html` — page shell, `<head>`, inline component CSS (mirrors the artifact's `bundle.css`), theme toggle, email-reveal and print scripts
- `layouts/_partials/` — section-head, work-row, list-row, capability-row, oss-entry, tag-group (one per design-system component), plus schema/schema-date for JSON-LD
- `content/_index.md` — front matter only (title)
- `hugo.toml` — site config; Cloudflare Web Analytics token
- `static/fonts/` — self-hosted IBM Plex Sans/Mono woff2 (no CDN)

Themes: day by default, night from `prefers-color-scheme`, overridden by the toggle (`data-theme` on `<html>`, stored in `localStorage`). Print and `?pdf` are always day with every work row open.

## Deploy

Push to `main` → `.github/workflows/deploy.yml` builds with Hugo, then generates
`public/sven-lito-cv.pdf` from the rendered site (headless Chrome prints
`/?pdf`), and publishes to GitHub Pages.
