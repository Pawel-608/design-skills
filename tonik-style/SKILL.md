---
name: tonik-style
description: Use when building frontend UIs, dashboards, or web pages that should follow the Tonik.com design aesthetic - sophisticated minimalism with dark/light contrast, monospace data typography, and motion-driven interactions.
---

# Tonik Design Style

Design system reference based on [tonik.com](https://tonik.com) — a design studio aesthetic emphasizing sophisticated minimalism, high contrast, generous whitespace, and typography-driven hierarchy.

## When to Use

- Building dashboards, admin panels, internal tools
- Creating landing pages, portfolio sites, case study pages
- Any UI where the user requests "Tonik style" or similar aesthetic
- Projects needing a polished, modern, dev-tool-adjacent feel

## Color Palette

### Dark Theme (Primary)

| Token | Hex | Usage |
|-------|-----|-------|
| `--bg-primary` | `#0a0a0a` | Page background |
| `--bg-surface` | `#141414` | Cards, panels |
| `--bg-surface-hover` | `#1a1a1a` | Hover states on cards |
| `--bg-elevated` | `#202020` | Elevated panels, modals |
| `--border-subtle` | `#1e1e1e` | Card borders, dividers |
| `--border-default` | `#2a2a2a` | Input borders, separators |
| `--text-primary` | `#e8e8e8` | Primary text |
| `--text-secondary` | `#888888` | Labels, secondary info |
| `--text-muted` | `#555555` | Disabled, placeholder |
| `--accent-blue` | `#4d65ff` | Links, focus rings, primary actions |
| `--accent-blue-hover` | `#5d75ff` | Hover state for accent |

### Light Theme (Alternate)

| Token | Hex | Usage |
|-------|-----|-------|
| `--bg-primary` | `#f5f5f5` | Page background |
| `--bg-surface` | `#ffffff` | Cards, panels |
| `--bg-elevated` | `#c9cdd1` | Elevated panels |
| `--text-primary` | `#202020` | Primary text |
| `--text-secondary` | `#666666` | Secondary text |
| `--border-subtle` | `#e0e0e0` | Borders |

### Status Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `--status-success` | `#22c55e` | Success indicators, healthy |
| `--status-success-bg` | `#22c55e1a` | Success background (10% opacity) |
| `--status-error` | `#ef4444` | Error indicators, failures |
| `--status-error-bg` | `#ef44441a` | Error background |
| `--status-warning` | `#f59e0b` | Warning, stale |
| `--status-warning-bg` | `#f59e0b1a` | Warning background |
| `--status-info` | `#4d65ff` | Info, neutral status |

## Typography

### Font Stack

```css
--font-mono: 'IBM Plex Mono', 'JetBrains Mono', 'Fira Code', monospace;
--font-sans: 'Urbanist', 'Inter', -apple-system, sans-serif;
```

- **IBM Plex Mono** — Data values, metrics, code, table cells, timestamps
- **Urbanist/Inter** — Headings, labels, navigation, body text

### Scale

| Token | Size | Weight | Usage |
|-------|------|--------|-------|
| `--text-xs` | `0.75rem` | 400 | Badges, footnotes |
| `--text-sm` | `0.875rem` | 400 | Table cells, secondary |
| `--text-base` | `1rem` | 400 | Body text |
| `--text-lg` | `1.125rem` | 500 | Section headings |
| `--text-xl` | `1.5rem` | 600 | Page headings |
| `--text-2xl` | `2rem` | 700 | Hero headings |
| `--text-mono-sm` | `0.8125rem` | 400 | Monospace data in tables |
| `--text-mono-lg` | `1.5rem` | 600 | Large metric values |

## Spacing

```css
--space-xs: 0.25rem;   /* 4px */
--space-sm: 0.5rem;    /* 8px */
--space-md: 1rem;      /* 16px */
--space-lg: 1.5rem;    /* 24px */
--space-xl: 2rem;      /* 32px */
--space-2xl: 3rem;     /* 48px */
--space-3xl: 4rem;     /* 64px */
```

Tonik uses generous whitespace. When in doubt, add more space, not less.

## Component Patterns

### Cards

```css
.card {
  background: var(--bg-surface);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  padding: var(--space-lg);
  transition: border-color 0.2s ease, background 0.2s ease;
}
.card:hover {
  border-color: var(--border-default);
  background: var(--bg-surface-hover);
}
```

### Stat/Metric Cards

```html
<div class="stat-card">
  <span class="stat-label">Sync Duration</span>
  <span class="stat-value">142ms</span>
  <span class="stat-change positive">-12%</span>
</div>
```

```css
.stat-label {
  font-family: var(--font-sans);
  font-size: var(--text-sm);
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
.stat-value {
  font-family: var(--font-mono);
  font-size: var(--text-mono-lg);
  font-weight: 600;
  color: var(--text-primary);
}
```

### Tables

```css
.table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  font-family: var(--font-mono);
  font-size: var(--text-mono-sm);
}
.table th {
  font-family: var(--font-sans);
  font-size: var(--text-xs);
  font-weight: 500;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  text-align: left;
  padding: var(--space-sm) var(--space-md);
  border-bottom: 1px solid var(--border-default);
}
.table td {
  padding: var(--space-sm) var(--space-md);
  border-bottom: 1px solid var(--border-subtle);
  color: var(--text-primary);
}
.table tr:hover td {
  background: var(--bg-surface-hover);
}
```

### Status Badges

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: var(--space-xs);
  padding: 2px 8px;
  border-radius: 9999px;
  font-family: var(--font-mono);
  font-size: var(--text-xs);
  font-weight: 500;
}
.badge--success {
  color: var(--status-success);
  background: var(--status-success-bg);
}
.badge--error {
  color: var(--status-error);
  background: var(--status-error-bg);
}
.badge--warning {
  color: var(--status-warning);
  background: var(--status-warning-bg);
}
```

Use a small dot (4px circle) before the label text for status badges.

### Buttons

```css
.btn {
  font-family: var(--font-sans);
  font-size: var(--text-sm);
  font-weight: 500;
  padding: var(--space-sm) var(--space-md);
  border-radius: 8px;
  border: 1px solid var(--border-default);
  background: transparent;
  color: var(--text-primary);
  cursor: pointer;
  transition: all 0.2s ease;
}
.btn:hover {
  background: var(--bg-elevated);
  border-color: var(--text-secondary);
}
.btn--primary {
  background: var(--accent-blue);
  border-color: var(--accent-blue);
  color: #ffffff;
}
.btn--primary:hover {
  background: var(--accent-blue-hover);
}
```

### Navigation / Header

```css
.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--space-md) var(--space-xl);
  border-bottom: 1px solid var(--border-subtle);
  font-family: var(--font-sans);
}
.nav-title {
  font-size: var(--text-lg);
  font-weight: 600;
  color: var(--text-primary);
}
.nav-links {
  display: flex;
  gap: var(--space-lg);
  font-size: var(--text-sm);
  color: var(--text-secondary);
}
```

## Layout Principles

1. **Max content width**: `1200px`, centered with auto margins
2. **Grid**: CSS Grid with `gap: var(--space-md)` or `var(--space-lg)`
3. **Stat grids**: `grid-template-columns: repeat(auto-fit, minmax(200px, 1fr))`
4. **Page padding**: `var(--space-xl)` horizontal, `var(--space-2xl)` vertical sections
5. **Card grids**: 12px border-radius, consistent padding `var(--space-lg)`

## Interaction Patterns

- **Transitions**: `0.2s ease` for colors, borders, backgrounds
- **Hover**: Subtle border-color or background shift, never dramatic
- **Focus rings**: `outline: 2px solid var(--accent-blue); outline-offset: 2px`
- **No shadows**: Use borders and background shifts instead of box-shadow
- **Scrolling**: Smooth scroll behavior on html element

## Anti-Patterns (What NOT to Do)

- No gradients — flat colors only
- No box shadows — use borders for elevation
- No rounded corners > 12px (except pills/badges at 9999px)
- No decorative icons or illustrations — let data and typography dominate
- No bright/saturated backgrounds — keep surfaces dark and muted
- No dense layouts — generous whitespace always
- Avoid color for decoration — use color only for status and emphasis

## Quick Reference: CSS Variables Block

```css
:root {
  /* Backgrounds */
  --bg-primary: #0a0a0a;
  --bg-surface: #141414;
  --bg-surface-hover: #1a1a1a;
  --bg-elevated: #202020;

  /* Borders */
  --border-subtle: #1e1e1e;
  --border-default: #2a2a2a;

  /* Text */
  --text-primary: #e8e8e8;
  --text-secondary: #888888;
  --text-muted: #555555;

  /* Accent */
  --accent-blue: #4d65ff;
  --accent-blue-hover: #5d75ff;

  /* Status */
  --status-success: #22c55e;
  --status-success-bg: #22c55e1a;
  --status-error: #ef4444;
  --status-error-bg: #ef44441a;
  --status-warning: #f59e0b;
  --status-warning-bg: #f59e0b1a;

  /* Typography */
  --font-mono: 'IBM Plex Mono', monospace;
  --font-sans: 'Urbanist', 'Inter', sans-serif;

  /* Spacing */
  --space-xs: 0.25rem;
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --space-xl: 2rem;
  --space-2xl: 3rem;
}
```
