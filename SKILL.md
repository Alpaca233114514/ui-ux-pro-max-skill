---
name: ui-ux-pro-max
purpose: AI-powered design intelligence with 67 UI styles, 161 color palettes, 57 font pairings, 99 UX guidelines, and 25 chart types across 15+ tech stacks.
tags:
  - ui
  - ux
  - design
  - design-system
  - color-palette
  - typography
  - accessibility
  - ai-skill
model: claude-sonnet-4-6
rootUrl: https://raw.githubusercontent.com/Alpaca233114514/ui-ux-pro-max-skill/main/SKILL.md
---

# UI/UX Pro Max

AI-powered design intelligence toolkit providing searchable databases of UI styles, color palettes, font pairings, chart types, and UX guidelines across 15+ tech stacks.

## Features

- **67 UI Styles**: glassmorphism, claymorphism, minimalism, brutalism, neumorphism, bento grid, dark mode, responsive, skeuomorphism, flat design, and more
- **161 Color Palettes**: organized by product type (SaaS, e-commerce, portfolio, dashboard, etc.)
- **57 Font Pairings**: with Google Fonts import snippets
- **99 UX Guidelines**: best practices and anti-patterns
- **25 Chart Types**: with library recommendations
- **15+ Tech Stacks**: React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, Tailwind, shadcn/ui, HTML/CSS, Astro, Nuxt.js, Nuxt UI, Jetpack Compose

## Search Commands

```bash
python3 src/ui-ux-pro-max/scripts/search.py "<query>" --domain <domain> [-n <max_results>]
```

**Domains:**
- `product` - Product type recommendations
- `style` - UI styles with AI prompts and CSS keywords
- `typography` - Font pairings with Google Fonts imports
- `color` - Color palettes by product type
- `landing` - Page structure and CTA strategies
- `chart` - Chart types and library recommendations
- `ux` - Best practices and anti-patterns

**Stacks:** `html-tailwind` (default), `react`, `nextjs`, `astro`, `vue`, `nuxtjs`, `nuxt-ui`, `svelte`, `swiftui`, `react-native`, `flutter`, `shadcn`, `jetpack-compose`
