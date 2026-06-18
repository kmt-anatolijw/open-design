# KOSMONAUT Website Brand Design System

Reusable Open Design package for creating KOSMONAUT-branded web artifacts from source-backed evidence.

## Product Overview

### What the product is

KOSMONAUT Website is a modern headless frontend for the KOSMONAUT e-commerce agency website. The captured upstream repository describes a Next.js frontend powered by Strapi CMS, with Tailwind CSS, React, TanStack Query, Vercel analytics, Cloudflare media, and Docker/Vercel deployment workflows.

The package was additionally checked against the current production pages on 2026-06-02: `https://kosmonaut.io/`, `https://kosmonaut.io/projekte/`, `https://kosmonaut.io/projekte/swmotech/`, and `https://kosmonaut.io/services/`. The live pages confirmed the repository tokens and added current production evidence for the announcement bar, wordmark SVG, project grid rhythm, services taxonomy, footer CTA, and Strapi media assets.

### Primary UI surfaces

Primary UI surfaces evidenced in the source:

- A global site shell with announcement, header/navigation, CMS body, and footer.
- CMS-driven marketing pages composed from dynamic components such as `Stage`, `Hero`, `Quote`, `ContentSlider`, `ContentTeaserGrid`, `TextTeaserList`, `ImageBanner`, `ImageGallery`, `TextBlock`, `TextBlockSidebar`, `AccordionList`, and `NextLink`.
- Conversion and feedback modules including `Button`, `Badge`, `NewsletterForm`, pagination dots/arrows, carousel utilities, loading skeletons, and generated app icons.
- Design foundations centered on midnight, copper, neutral grays, a high-contrast yellow signal color, Gotham Rounded typography, wide 12-column content grids, and restrained motion.

### Core capabilities evidenced by source

- Render structured Strapi CMS pages through a dynamic-zone component router.
- Serve high-performance marketing pages with Next.js App Router, metadata generation, structured data, and cache revalidation.
- Support image-led commerce storytelling through stage, hero, gallery, banner, slider, and teaser components.
- Capture conversion intent through source-backed buttons, badges, newsletter forms, and navigation patterns.
- Maintain brand consistency through local Gotham Rounded fonts (with preserved Europa as fallback), source theme tokens, and shared width utilities.

## Product Context

This package is for the public KOSMONAUT website brand, not an unrelated admin dashboard. Future artifacts should model the live product as a responsive CMS marketing site with strong stage/hero sections, Strapi-driven content modules, editorial teaser layouts, conversion forms, and dark footer/header moments. The core capability evidenced by the source is turning structured CMS content into high-performance, SEO-aware e-commerce agency pages.

## Source Context

- GitHub repository: `https://github.com/kosmonaut-ecommerce/kosmonaut-website`
- Intake evidence note: `context/github/kosmonaut-ecommerce-kosmonaut-website.md`
- Snapshot directory: `context/github/kosmonaut-ecommerce-kosmonaut-website/files/`
- Read method recorded by intake: `git-clone`
- Live-site evidence: `context/live-site/pages/*.html` and `context/live-site/css/099d7cf6812a0fe4.css`
- Live URLs checked: `https://kosmonaut.io/`, `/projekte/`, `/projekte/swmotech/`, `/services/`
- Local source examples preserved for reuse: `source_examples/`

Key evidence files:

- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/package.json`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/app/layout.tsx`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/app/theme.css`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/app/styles/utilities.css`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/app/styles/pagination.css`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/components/Button/Button.tsx`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/components/Badge/Badge.tsx`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/components/NewsletterForm/NewsletterForm.tsx`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/components/Accordion/Accordion.tsx`
- `context/github/kosmonaut-ecommerce-kosmonaut-website/files/components/ContentTeaserGrid/README.md`

## Package Contents

- `DESIGN.md` - canonical design rules and source evidence map.
- `colors_and_type.css` - reusable color, typography, spacing, layout, component, and motion tokens.
- `SKILL.md` - agent-usable skill entry for future Open Design work.
- `provenance.md` - intake and preservation notes.
- `assets/` - preserved or source-backed visual assets, including `assets/background-blob.jpg`, live wordmark SVGs, and representative live Strapi media under `assets/live-site/`.
- `build/` - runtime icon source files copied from the captured app icon routes plus the current production `build/icon.png`.
- `fonts/` - active Gotham Rounded OTF cuts (brand override) plus preserved Europa WOFF2 source binaries and font notes.
- `source_examples/` - selected original component/source files copied outside `context/` for quick inspection.
- `preview/` - focused review cards for colors, type, spacing, components, and assets.
- `ui_kits/app/` - runnable applied React interface kit using the design-system tokens and modular components.

## Preview Manifest

Review these focused cards in the Design System tab:

- `preview/colors-primary.html` - Inspect the extracted midnight, copper, gray, and yellow source palette with hex and OKLCH mappings from `app/theme.css`.
- `preview/colors-theme-light.html` - Inspect light-theme page semantics: white canvas, soft gray section, copper CTA, badge, and newsletter feedback state.
- `preview/colors-theme-dark.html` - Inspect dark-theme usage: midnight hero/footer canvas, white foreground, copper CTA, and yellow signal accent.
- `preview/typography-specimens.html` - Inspect Gotham Rounded heading/body/caption/mono specimens using the bound OTF cuts and fallback stack.
- `preview/spacing-tokens.html` - Inspect source spacing, page padding, width utilities, and 12-column grid rhythm from `app/styles/utilities.css`.
- `preview/spacing-radius.html` - Inspect source-backed radius rules: square buttons/badges, small form radius, round menu/pagination controls.
- `preview/spacing-shadows.html` - Inspect restrained elevation: no default button shadow, card hover elevation, and carousel arrow shadow.
- `preview/components-buttons.html` - Inspect source-backed `Button`, `Badge`, menu button, pagination dots, and carousel arrow states.
- `preview/components-inputs.html` - Inspect source-backed newsletter form states: labelled email input, privacy checkbox, copper focus, success and error states.
- `preview/components-content-patterns.html` - Inspect source-backed CMS content modules: stage, content teaser cards, magazine split, minimal list, sidebar text, and accordion.
- `preview/brand-assets.html` - Inspect preserved/source-backed assets: live wordmark SVGs, `build/icon.png`, `assets/background-blob.jpg`, `assets/kosmonaut-generated-icon.svg`, live Strapi media, partner/client marks, and copied icon route sources in `build/`.
- `preview/live-site-comparison.html` - Inspect the 2026-06-02 live-site comparison against the homepage, projects overview, SW-Motech case study, and services page; demonstrates confirmed announcement, stage, project grid, services row, CTA, and footer patterns.

Keep this manifest synchronized whenever preview files are added, removed, or renamed.

## Reuse Workflow

1. Read `DESIGN.md` for product context, visual rules, and anti-patterns.
2. Link or import `colors_and_type.css` into new HTML artifacts before writing custom CSS.
3. Inspect relevant `preview/*.html` cards for the surface being generated.
4. Inspect `source_examples/` for source-backed implementation patterns before inventing new components.
5. For applied page prototypes, start from `ui_kits/app/` and adapt its React components or DOM structure.
6. Preserve the brand stance: midnight canvas, copper action, yellow signal, Gotham Rounded sans typography, live wordmark assets, wide CMS grids, staggered project rhythm, and restrained motion.

## Asset Notes

The initial repository intake did not capture binary logo, wordmark, build icon, or tray icon files. A follow-up live-site check preserved the production wordmark SVG and current icon route output. The package now preserves the Europa font binaries referenced by `app/layout.tsx` plus source-backed and live-site visual assets:

- The inline JPEG background from `app/styles/backgrounds.css` as `assets/background-blob.jpg`.
- A source-backed SVG rendering of the generated app icon as `assets/kosmonaut-generated-icon.svg`.
- The original generated icon route source files as `build/icon.tsx` and `build/apple-icon.tsx`.
- The current production icon route output as `build/icon.png`.
- The current production header/footer wordmark SVGs as `assets/kosmonaut-wordmark.svg` and `assets/kosmonaut-wordmark-white.svg`.
- Representative live Strapi media under `assets/live-site/`, including award logo, SW-Motech project imagery, services imagery, contact CTA imagery, and partner/client marks.
- The Europa font binaries as `fonts/Europa-Regular.woff2` and `fonts/Europa-Bold.woff2`.

If future evidence provides real logo, wordmark, or icon binaries, copy them into `assets/` or `build/` byte-for-byte.

## Source Examples

High-signal source examples copied outside `context/`:

- `source_examples/app/layout.tsx`
- `source_examples/components/Button/Button.tsx`
- `source_examples/components/Badge/Badge.tsx`
- `source_examples/components/Header/HeaderMenuButton.tsx`
- `source_examples/components/NewsletterForm/NewsletterForm.tsx`
- `source_examples/components/Accordion/Accordion.tsx`
- `source_examples/components/Accordion/AccordionList.tsx`
- `source_examples/components/TextBlock/TextBlockSidebar.tsx`
- `source_examples/components/ContentTeaserGrid/README.md`
- `source_examples/components/TextTeaserList/README.md`
- `source_examples/utils/constants.ts`

## Review Checklist

- Token values in `colors_and_type.css` match source color names and source hex values.
- `preview/brand-assets.html` loads preserved files via real `img`, CSS `url(...)`, or text/object references.
- UI-kit entry loads `../../colors_and_type.css`, component files under `ui_kits/app/components/`, and renders a composed product-like interface.
- README, SKILL, DESIGN, preview manifest, and UI-kit README point to the same final file structure.

## Provenance

Formalized by Open Design from candidate a6374420-b033-43a6-9d9a-9bf4af55bb47.
