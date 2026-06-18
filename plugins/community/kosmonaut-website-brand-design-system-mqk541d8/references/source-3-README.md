# KOSMONAUT Applied App UI Kit

This kit is a runnable browser entry that composes KOSMONAUT website patterns into one product-like CMS marketing surface. It is meant as a starting point for future Open Design web artifacts, not as a replacement for the upstream Next.js implementation.

## Structure

- `index.html` - browser entry. Loads React, ReactDOM, Babel, `../../colors_and_type.css`, every component file, and renders `window.App`.
- `components/App.jsx` - app shell that composes the full interface.
- `components/SiteHeader.jsx` - source-backed live header/menu pattern with the copper award bar, preserved wordmark SVG, and compact hamburger state.
- `components/StageSection.jsx` - live-verified light stage/hero pattern using the background blob, copper arrow, yellow badge, and current homepage headline rhythm.
- `components/ContentTeaserGrid.jsx` - applied teaser module based on the captured `ContentTeaserGrid` and `TextTeaserList` documentation.
- `components/NewsletterPanel.jsx` - interactive newsletter module based on `NewsletterForm.tsx`.
- `components/AccordionPanel.jsx` - interactive accordion module based on `Accordion.tsx` and `AccordionList.tsx`.
- `components/Sidebar.jsx` - navigation/sidebar role component modeled from source shell and sidebar evidence.
- `components/AssistantsList.jsx` - list/rail role component repurposed as a CMS component rail.
- `components/ChatArea.jsx` - main workspace role component for source-backed review notes.
- `components/MessageBubble.jsx` - message/comment role component for review annotations.
- `components/InputBar.jsx` - composer role component with editable input and submit behavior.

## Usage Workflow

1. Open `ui_kits/app/index.html` in the Open Design preview or browser.
2. Inspect the composed page before copying components.
3. Reuse components by keeping `../../colors_and_type.css` linked and preserving the source-backed class posture.
4. For new project pages, replace copy and CMS entries while keeping the layout rhythm, colors, and interaction patterns.

## Design Notes

- The kit uses the source palette from `app/theme.css`.
- The typography stack uses the active Gotham Rounded brand face (via `colors_and_type.css`) with system fallbacks.
- The layout uses the same wide, CMS-section rhythm as the source app.
- The header now uses `assets/kosmonaut-wordmark.svg`, `assets/live-site/sua-logo.png`, and the live announcement treatment captured from current production pages.
- The footer uses `assets/kosmonaut-wordmark-white.svg` and the current `#caringforward` posture.
- The newsletter panel includes real client-side validation for the email and privacy checkbox.
- The accordion panel uses a 48px copper plus-circle and animated open state.
- The content teaser grid demonstrates cards, magazine split, and minimal list behavior without inventing client logos or fake metrics.
- The workspace role components are included for Claude Design compatibility while staying source-aware: they model CMS section review, not an unrelated chat product.

## Source Basis

- `source_examples/app/layout.tsx`
- `source_examples/components/Button/Button.tsx`
- `source_examples/components/Badge/Badge.tsx`
- `source_examples/components/Header/HeaderMenuButton.tsx`
- `source_examples/components/NewsletterForm/NewsletterForm.tsx`
- `source_examples/components/Accordion/Accordion.tsx`
- `source_examples/components/ContentTeaserGrid/README.md`
- `source_examples/components/TextTeaserList/README.md`
- `colors_and_type.css`
