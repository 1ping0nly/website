# Sonar Green Shift — Theme Redesign

## Overview

Evolve the visual identity from "Terminal Noir" (generic CRT/hacker) to a subtle sonar/submarine aesthetic inspired by the "One ping only" scene from Hunt for Red October. Visual changes only — all HTML structure, content, and terminal motifs stay unchanged.

## Philosophy

"Those who get it, get it." The site should feel like a dark, precise, technical operation. Someone who's seen the movie recognizes the sonar vibe. Someone who hasn't just sees a clean dark site with a distinctive green accent.

## Changes (all in css/styles.css)

### 1. Accent Color Shift

From minty teal to classic sonar green:

| Property | Current | New |
|----------|---------|-----|
| `--color-accent` | `#00e5a0` | `#00ff66` |
| `--color-accent-dim` | `#00b87e` | `#00cc52` |
| `--color-accent-glow` | `rgba(0, 229, 160, 0.15)` | `rgba(0, 255, 102, 0.12)` |
| `--color-accent-pulse` | `rgba(0, 229, 160, 0.4)` | `rgba(0, 255, 102, 0.35)` |

### 2. Ping Animation

- Cycle: 2.8s → 4s (slower, more deliberate)
- Longer hold at start before expansion (the silence between pings)
- Single clean expansion and fade, like a sonar return echo

### 3. Hero Sonar Sweep

Add a `.hero::before` pseudo-element: a faint, slow-rotating conic gradient centered behind the ping. Evokes the sweep arm on a sonar scope. Low opacity, purely atmospheric. CSS-only via `@keyframes`.

### 4. Remove CRT Scanlines

Remove `body::after` scanline overlay. It was generic CRT; the sonar sweep replaces it as the signature visual element.

## What Does NOT Change

- All HTML files (index.html, about.html, contact.html)
- All text content
- Terminal motifs ($ prompt, # headings, monospace fonts)
- Layout, nav, footer, mobile hamburger
- CSP meta tag
- Background colors, text colors, borders
