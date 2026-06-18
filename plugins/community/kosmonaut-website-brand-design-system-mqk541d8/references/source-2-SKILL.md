---
name: kosmonaut-website-brand-design-system
description: Use this skill to generate KOSMONAUT-branded web pages, CMS content sections, marketing prototypes, design-system previews, and applied interface examples from the KOSMONAUT website source evidence.
user-invocable: true
---

# KOSMONAUT Website Brand Design System

## What's inside

- `README.md` - package guide, product overview, source references, preview manifest, and reuse workflow.
- `DESIGN.md` - canonical design-system rules for visual theme, color, typography, spacing, layout, components, motion, voice, and anti-patterns.
- `colors_and_type.css` - reusable source-backed CSS tokens and component classes.
- `preview/` - focused cards for colors, typography, spacing, component states, content patterns, and preserved assets.
- `assets/` - preserved/source-backed visual assets such as `assets/background-blob.jpg`, live wordmark SVGs, and representative live Strapi media under `assets/live-site/`.
- `build/` - copied runtime icon source files from the captured Next.js icon routes plus the current production `build/icon.png`.
- `fonts/` - active Gotham Rounded OTF cuts (brand override) plus preserved Europa WOFF2 source binaries and font provenance notes.
- `source_examples/` - selected original source files for app shell, buttons, badges, menu button, newsletter form, accordion, text/sidebar, and teaser documentation.
- `ui_kits/app/` - runnable applied React interface kit with modular components and a reusable README.

## Source context

Source repository: `https://github.com/kosmonaut-ecommerce/kosmonaut-website`

Primary evidence:

- `context/source-context.md`
- `context/github/kosmonaut-ecommerce-kosmonaut-website.md`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/app/theme.css`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/app/layout.tsx`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/app/styles/utilities.css`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/components/`

The intake recorded `Read method: git-clone`, so use the local snapshots as primary evidence.

Live-site verification:

- `context/live-site/pages/home.html` from `https://kosmonaut.io/`
- `context/live-site/pages/projekte.html` from `https://kosmonaut.io/projekte/`
- `context/live-site/pages/projekte-swmotech.html` from `https://kosmonaut.io/projekte/swmotech/`
- `context/live-site/pages/services.html` from `https://kosmonaut.io/services/`
- `context/live-site/css/099d7cf6812a0fe4.css`

Use the live-site evidence to confirm current production copy, wordmark treatment, announcement bar, project-grid rhythm, services taxonomy, partner/client logo strips, and CTA imagery. Do not let live URL evidence override source tokens unless production CSS shows a concrete token change.

## When to use this skill

Use this skill when the user asks for:

- KOSMONAUT-branded website pages or sections.
- Open Design prototypes that should match the KOSMONAUT website brand.
- CMS-style marketing pages with stage/hero, teaser grids, text blocks, accordions, newsletter forms, and footer/header patterns.
- Design-system review cards, token previews, or reusable interface kits based on this source package.
- Deck visuals that should borrow KOSMONAUT colors, typography, and layout posture.

Do not use this skill as a generic SaaS dashboard system. This is a website and CMS marketing design system, not a product-app shell unless the brief asks for an applied web interface example.

## How to use

1. Read `README.md` to understand the package structure, source basis, and preview manifest.
2. Read `DESIGN.md` for canonical rules and anti-patterns.
3. Link `colors_and_type.css` into any generated HTML before adding local styles.
4. Inspect relevant cards in `preview/`:
   - Colors: `preview/colors-primary.html`, `preview/colors-theme-light.html`, `preview/colors-theme-dark.html`.
   - Type: `preview/typography-specimens.html`.
   - Spacing and structure: `preview/spacing-tokens.html`, `preview/spacing-radius.html`, `preview/spacing-shadows.html`.
   - Components: `preview/components-buttons.html`, `preview/components-inputs.html`, `preview/components-content-patterns.html`.
   - Assets: `preview/brand-assets.html`.
   - Live comparison: `preview/live-site-comparison.html`.
5. Inspect `source_examples/` when you need original source-backed behavior or class patterns.
6. Use `ui_kits/app/` as the starting point for an applied web interface kit. Its `index.html` loads `../../colors_and_type.css`, modular JSX components, and renders the composed interface.
7. Check `assets/`, `build/`, and `fonts/` before generating brand marks or typography. Use the bound Gotham Rounded cuts through `colors_and_type.css` (Europa WOFF2 remain as preserved fallback), use the live wordmark SVGs for logo needs, and do not invent missing marks.

## Design system highlights

- Palette: midnight `#10131a`, copper `#b08770`, copper hover `#9e7057`, copper active `#8b634d`, neutral grays, and yellow `#ffff43`.
- Typography: Gotham Rounded is the active brand typeface (Book 400 / Medium 500 / Bold 700), bound from `fonts/` by `colors_and_type.css`, with Avenir Next and system sans as fallback. Europa (the upstream repo typeface) is preserved in `fonts/` as a fallback/source reference.
- Layout: 1440px max page width, responsive page paddings from 36px to 120px, 12-column desktop grid, `width-full`, `width-narrow`, and `width-sidebar` utilities.
- Current live shell: copper award announcement bar, 190 x 31 header wordmark, 40px hamburger hit target, midnight footer with white wordmark and `#caringforward`.
- Buttons: square copper or gray blocks, white text, no default shadow, 200ms color transition.
- Badges: square yellow or gray chips with black text.
- Newsletter form: labelled input, privacy checkbox, copper focus ring, quiet success/error feedback.
- Accordions: full-row trigger, 48px copper plus-circle, height transition.
- Content patterns: CMS sections, image-led teaser grids, magazine splits, minimal lists, sidebar text, and carousels with restrained pagination.
- Production page rhythm: project indexes use staggered two-column image cards; service pages preserve `Engagement`, `Experience`, `Engineering`, and `Enablement` rows with yellow labels.
- Motion: 200ms/300ms source timings, shimmer, marquee, fade-in-up, and reduced-motion-aware scroll behavior.

## Anti-pattern reminders

- Do not replace the palette with purple, beige, or generic gradients.
- Do not invent logos, fonts, metrics, or client names.
- Do not turn every section into rounded cards.
- Do not use yellow as a broad background wash.
- Do not hide source-backed CMS/webpage patterns behind unrelated app chrome.
