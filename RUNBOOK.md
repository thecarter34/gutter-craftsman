---
workflow: v1
name: Gutter Craftsman
type: prospect
status: MOCKED
next: 'Mockup built in site/; no pitch drafted - decide: pitch or drop'
blocker: none
last_touched: '2026-11-10'
repo: /workspace/clients/gutter-craftsman
deploy: https://gutter-craftsman.pages.dev
slug: gutter-craftsman
---

# Gutter Craftsman — client record

## Context

Mockup site for Gutter Craftsman. Records live in this repo; the published site lives under `site/`.

## Site layout migration (2026-11-10)

Converted to the `site/` standard: site files under `site/`, records at the repo root,
and Cloudflare Pages `root_dir=site` with a **blank build command**.

- Pages project `gutter-craftsman` | production branch `main` | deploy `38db71ac`
- Homepage byte-identical before and after the move; the published tree is unchanged.
