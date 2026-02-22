# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static website for **1ping0nly.com**, a solo-developer company. Plain HTML/CSS with no build step, no JavaScript, and no dependencies. Deployed to GitHub Pages.

## Architecture

```
index.html          # Homepage (hero + intro)
about.html          # About page
contact.html        # Contact page (email + social links)
css/styles.css      # Single shared stylesheet ("Terminal Noir" theme)
images/             # Static assets (currently empty)
CNAME               # GitHub Pages custom domain
docs/plans/         # Design and implementation documents
```

Multi-page site with duplicated `<nav>` and `<footer>` markup across all HTML files. Changes to navigation or footer must be applied to **all three pages**.

## Development

Preview locally by opening any HTML file in a browser:
```bash
open index.html
```

No build step. No `npm install`. No dev server needed.

## Deployment

Push to `main` branch. GitHub Pages serves from repo root. Custom domain `1ping0nly.com` configured via `CNAME` file.

## Hard Constraints

These are non-negotiable design decisions:

- **No JavaScript.** The mobile nav uses a CSS checkbox hack. Do not add `<script>` tags or inline event handlers.
- **No external resources.** No CDN-loaded fonts, no analytics scripts, no third-party CSS. Everything is self-contained.
- **Content Security Policy.** Every HTML page has a `<meta>` CSP tag: `default-src 'none'; style-src 'self'; img-src 'self'; font-src 'self'`. New pages must include this exact tag. If you add new resource types (e.g., media), update the CSP on **all pages**.
- **System font stack only.** Body uses `-apple-system, BlinkMacSystemFont, ...` and headings use `SF Mono, Fira Code, ...`. No `@import` or external font loading.

## CSS Conventions

- All theming via CSS custom properties in `:root` (colors, fonts, spacing, motion)
- Mobile-first: base styles are mobile, breakpoints at `40rem` (tablet) and `64rem` (desktop)
- Shared classes: `.container`, `.section`, `.section--bordered`, `.section-label`, `.accent-block`, `.page-header`
- The `.nav-toggle` checkbox must use `.visually-hidden`, never `display: none` (breaks `:checked` in some browsers)
- Active nav link: both `class="active"` and `aria-current="page"`

## Adding a New Page

1. Copy the full HTML structure from an existing page (head, nav, footer)
2. Update `<title>` and `<meta name="description">`
3. Set `class="active" aria-current="page"` on the correct nav link
4. Add the page link to the `<nav>` and `<footer>` in **all existing pages**
5. Ensure the CSP `<meta>` tag is identical
