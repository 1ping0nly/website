# 1ping0nly.com Website Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a placeholder website for 1ping0nly.com with homepage, about, and contact pages using plain HTML/CSS.

**Architecture:** Multi-page static site with shared CSS. No build step, no dependencies. Each page is a standalone HTML file with duplicated nav/footer. Deployed to GitHub Pages from repo root.

**Tech Stack:** HTML5, CSS3 (custom properties, flexbox/grid), GitHub Pages

---

### Task 1: Project scaffolding and shared CSS foundation

**Files:**
- Create: `css/styles.css`
- Create: `images/` (empty directory placeholder via `.gitkeep`)
- Create: `CNAME`

**Step 1: Create the CSS file with reset, custom properties, and base layout**

Use the `@superpowers:frontend-design` skill to generate the stylesheet. The CSS should include:
- Minimal reset (box-sizing, margin/padding)
- CSS custom properties for colors, fonts, spacing (theming)
- Base typography using system font stack (no external fonts)
- Layout classes: container, nav, footer, hero, section
- Mobile-responsive via media queries (mobile-first)
- No third-party imports

Content Security Policy will be added as a `<meta>` tag in each HTML file (Task 2-4).

**Step 2: Create the images directory**

```bash
mkdir -p images && touch images/.gitkeep
```

**Step 3: Create the CNAME file**

File contents: `1ping0nly.com` (single line, no trailing newline)

**Step 4: Commit**

```bash
git add css/styles.css images/.gitkeep CNAME
git commit -m "feat: add CSS foundation, images dir, and CNAME"
```

---

### Task 2: Homepage (index.html)

**Files:**
- Create: `index.html`

**Step 1: Create the homepage**

Use `@superpowers:frontend-design` skill to create `index.html`. Requirements:
- Valid HTML5 document with `<meta charset>`, `<meta viewport>`, CSP `<meta>` tag
- Links to `css/styles.css`
- `<nav>` with links to: Home (index.html), About (about.html), Contact (contact.html)
- Hero section: company name "1ping0nly", tagline placeholder
- Brief intro section: 1-2 paragraphs of placeholder text about the company
- `<footer>` with copyright and company name
- No JavaScript
- CSP meta tag: `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'self'; img-src 'self'; font-src 'self'">`

**Step 2: Verify by opening in browser**

```bash
open index.html
```

Visual check: page loads, nav links visible, hero displays, footer at bottom, responsive on resize.

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add homepage"
```

---

### Task 3: About page (about.html)

**Files:**
- Create: `about.html`

**Step 1: Create the about page**

Copy the HTML structure from `index.html` (same `<head>`, `<nav>`, `<footer>`). Replace the body content with:
- Page heading: "About"
- Placeholder content about the company (2-3 short paragraphs)
- Keep it honest — the company is a solo developer shop still defining its direction
- Active nav state on "About" link

**Step 2: Verify by opening in browser**

```bash
open about.html
```

Visual check: nav works, content displays, links between pages work.

**Step 3: Commit**

```bash
git add about.html
git commit -m "feat: add about page"
```

---

### Task 4: Contact page (contact.html)

**Files:**
- Create: `contact.html`

**Step 1: Create the contact page**

Copy the HTML structure from `index.html` (same `<head>`, `<nav>`, `<footer>`). Replace the body content with:
- Page heading: "Contact"
- Email address displayed as a `mailto:` link (use placeholder like `hello@1ping0nly.com`)
- Social links section (GitHub, LinkedIn — use `#` placeholder hrefs for now)
- Active nav state on "Contact" link

**Step 2: Verify by opening in browser**

```bash
open contact.html
```

Visual check: email link clickable, social links display, nav works.

**Step 3: Commit**

```bash
git add contact.html
git commit -m "feat: add contact page"
```

---

### Task 5: Final polish and cross-page verification

**Step 1: Navigate all pages and verify**

```bash
open index.html
```

Check:
- All nav links work between all 3 pages
- Consistent look and feel across pages
- Footer appears at bottom of every page (even with little content)
- Responsive: resize browser to mobile width, check layout doesn't break
- No broken images or links in browser console

**Step 2: Validate HTML**

Paste each file into https://validator.w3.org/#validate_by_input or use:
```bash
# If html-validate is available:
npx html-validate index.html about.html contact.html
```

Fix any validation errors.

**Step 3: Create CLAUDE.md**

Create a `CLAUDE.md` at the repo root documenting:
- Project overview (plain HTML/CSS, no build step)
- File structure
- How to preview locally (`open index.html`)
- Deployment (push to main → GitHub Pages)
- Security constraints (no JS, no third-party resources, CSP policy)

**Step 4: Final commit**

```bash
git add -A
git commit -m "chore: add CLAUDE.md, final polish"
```

---

## Notes for the implementing agent

- **Visual style is TBD.** Use the `frontend-design` skill for Tasks 1-2 to establish the look. The user said they're not sure yet, so propose something distinctive and let them react.
- **Placeholder content is fine.** The company is still figuring out what it does. Keep copy honest and brief rather than making up elaborate marketing language.
- **No JavaScript.** The design explicitly calls for no JS. A CSS-only mobile nav (checkbox hack or `:target`) is acceptable if needed.
- **No external resources.** No Google Fonts, no CDN links, no analytics scripts. Everything self-contained.
- **System font stack.** Use `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif` or similar.
