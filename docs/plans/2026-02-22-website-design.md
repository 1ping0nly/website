# 1ping0nly.com Website Design

## Overview

Placeholder website for 1ping0nly.com, a solo-developer company. Minimal corporate presence with basic pages while the business direction is still being defined.

## Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Hosting | GitHub Pages | Free, static CDN, automatic HTTPS, simple deploy |
| Stack | Plain HTML/CSS | No build step, no dependencies, zero supply-chain risk |
| Pages | Multi-page (index, about, contact) | Separate HTML files with shared CSS |
| Shared components | Duplicated nav/footer markup | 3 pages — duplication is trivial, no tooling needed |
| Contact | Email + social links | No form, no server-side processing |
| Visual style | TBD during implementation | Will use frontend-design skill to explore options |

## Architecture

```
website/
├── index.html          # Homepage — hero + brief intro
├── about.html          # About the company
├── contact.html        # Email and social links
├── css/
│   └── styles.css      # Single shared stylesheet
├── images/             # Logo, graphics, favicon
└── CNAME               # GitHub Pages custom domain file
```

## Pages

- **index.html** — Hero section with company name/tagline, brief value proposition, nav links to other pages
- **about.html** — Who you are, what the company is about (placeholder text for now)
- **contact.html** — Email address, links to GitHub/LinkedIn/etc.

All pages share identical `<nav>` and `<footer>` markup, linked to the same `css/styles.css`.

## CSS Approach

- Single `styles.css` using modern CSS (custom properties, grid/flexbox)
- Mobile-responsive via media queries
- No third-party CSS frameworks

## Security Posture

- No JavaScript required for core functionality
- No third-party scripts, CDN-loaded fonts, or analytics
- No form submissions or user input processing
- Content Security Policy via `<meta>` tag to restrict resource loading
- HTTPS provided by GitHub Pages

## Deployment

- Push to `main` branch → GitHub Pages serves from repo root
- Custom domain: `CNAME` file containing `1ping0nly.com` + DNS A/CNAME records pointing to GitHub Pages
