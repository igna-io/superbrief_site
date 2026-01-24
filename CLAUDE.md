# CLAUDE.md

## Project Overview

SuperBrief is a static landing page for an AI-powered newsletter intelligence service. The product helps users filter newsletters and feeds, delivering actionable insights instead of summaries.

## Tech Stack

- **HTML5** - Single page (`index.html`)
- **CSS3** - Custom styles (`styles.css`) with CSS custom properties
- **Google Fonts** - DM Sans
- **No build tools** - Pure static site, no bundler or preprocessor

## Project Structure

```
superbrief_site/
├── index.html      # Landing page markup
├── styles.css      # All styles with CSS variables
└── assets/         # SVG placeholder images
```

## Code Conventions

### CSS
- Use CSS custom properties defined in `:root` for colors, spacing, and typography
- Color palette: Purple accent (`--accent: #4F46E5`) with gray scale
- Spacing scale: `--space-xs` through `--space-5xl`
- Mobile-first responsive breakpoints: 480px, 768px, 1024px
- BEM-lite naming: `.block`, `.block-element` pattern

### HTML
- Semantic sections with descriptive class names
- External links point to Typeform for signups
- SVG icons inline in HTML for UI elements
- Placeholder images in `assets/` for logos

## Common Tasks

### Local Development
Open `index.html` directly in a browser or use any static file server:
```bash
python -m http.server 8000
# or
npx serve
```

### Modifying Colors
Update CSS custom properties in `:root` section of `styles.css:13-60`

### Adding Sections
Follow existing section patterns with `.container` wrapper and semantic class names

## Important Notes

- Hero section uses animated gradient orbs with CSS keyframes
- Accessibility: Includes `prefers-reduced-motion` support and focus styles
- All CTA buttons link to external Typeform: `https://2zys90qb2xz.typeform.com/to/kMU2O2Hi`
