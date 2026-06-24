# Pathline — Landing Page

A beginner-friendly landing page built with plain HTML and CSS — no frameworks, no build tools. The project doubles as a working example for anyone learning core web layout concepts: sectioning a page, dividing content into columns, spacing things consistently, and choosing a deliberate color palette.

**Live demo:** _add your GitHub Pages link here once deployed_

## What's inside

- `index.html` — page structure and content
- `styles.css` — all styling, including a small design-token system (CSS variables) and responsive breakpoints

## Concepts demonstrated

- **Header & footer** — a sticky nav header and a multi-column footer with link groups
- **Sectioning** — hero, stats strip, feature grid, a numbered "path" section, a CTA band, and a footer, each with consistent vertical rhythm
- **Columns** — built with CSS Grid and Flexbox (no floats), so content never overlaps as the viewport changes
- **Spacing system** — a single spacing scale (`--sp-1` through `--sp-7`) reused throughout, instead of one-off pixel values
- **Color palette** — a warm paper background with pine-green and terracotta accents, defined once as CSS custom properties in `:root`
- **Responsive design** — breakpoints at 900px, 720px, and 480px that re-stack every grid to a single column on smaller screens
- **Accessibility basics** — visible focus states and `prefers-reduced-motion` support

## Running it locally

No build step required. Either:

1. Open `index.html` directly in a browser, or
2. Serve it locally for a cleaner experience:
   ```bash
   python3 -m http.server 8000
   ```
   then visit `http://localhost:8000`

## Customizing

Most visual changes can be made by editing the CSS variables at the top of `styles.css` (`:root` block) — colors, fonts, spacing scale, and border radii are all defined there once and reused throughout the file.

## License

Free to use and adapt for learning purposes.
