# Design Breakdown

Below I document my research, decisions, AI prompts, and the final choices I made while building the Netflix-style landing page. I wrote this file so I (and any reviewer) can understand the reasoning behind each component.

## Research notes

I inspected Netflix's public landing page to learn layout, spacing, and visual hierarchy. I focused on these patterns:

- Hero: full-bleed, cinematic image with a dark overlay so text remains legible.
- Navigation: compact header with logo, a few nav links, and a profile/icon area.
- Content rows: horizontally scrollable carousels (or dense responsive grids) for media lists.
- Visual language: dark background, high-contrast CTAs, and subtle card hover transforms.

I took screenshots and noted spacing, font scale, and how CTAs are emphasized at different breakpoints.

## Component breakdown (what I implemented)

- Header

  - Logo at the left, key navigation links visible on wider screens, and a profile icon placeholder at the right.
  - Mobile: I collapse less important links (hamburger or hidden) and prioritize the logo + profile.

- Hero

  - Large background image (`assets/images/hero.jpg`) with a semi-opaque overlay for contrast.
  - Centered heading, short paragraph, and two CTAs (primary / secondary) styled for prominence.

- Content rows

  - Minimum three rows (e.g., Trending, New Releases, Continue Watching).
  - Each row uses a horizontal container with `overflow-x: auto` and optional `scroll-snap-align` to improve the UX.
  - On larger screens I increase card size and show more items per row via CSS breakpoints.

- Media cards

  - Poster image, subtle title overlay, and a hover state that scales the card (`transform: scale(1.05)`) and raises a shadow.
  - Each image includes descriptive `alt` text.

- Footer
  - Simple column layout with links and copyright.
  - Collapses into stacked columns on small screens.

## AI prompts I used (examples)

I used AI to help break the design into small blocks and to get minimal, explainable snippets. I only kept code I fully understood and adapted it to my structure.

Examples of prompts I used:

1. "Suggest a mobile-first HTML structure for a streaming landing page hero and header. Keep it semantic and minimal."
2. "Provide CSS for a horizontally scrollable media row that supports scroll snapping and graceful fallbacks for older browsers."
3. "Give responsive breakpoint suggestions for a card grid that shows 2 cards on mobile, 4 on tablet, and 6 on desktop."

For each snippet I requested, I rewrote and tested the code by hand to ensure I could explain every line.

## Final snippet / implementation choices

- Layout approach: I used mobile-first CSS with Flexbox for the header and Grid/Flexbox combinations for content rows.
- Carousels: `overflow-x: auto` with `scroll-snap-type: x mandatory` on supporting browsers. I added comfortable horizontal padding and focus-visible styles for keyboard users.
- Theming: I used CSS variables for primary colors, background, and spacing to keep styles consistent and easy to tweak.
- Images: I reference optimized images in `assets/images/` and add `loading="lazy"` to non-critical images to improve performance.
- Accessibility: I kept semantic HTML landmarks (`<header>`, `<main>`, `<nav>`, `<section>`, `<footer>`), used meaningful `alt` attributes, and ensured CTAs have clear labels.

## Short explanation of each component (why I chose it)

- Mobile-first: Designing from small → large keeps performance and readability prioritized for most users.
- Scroll carousels: They mimic streaming UI patterns and provide denser visual browsing on narrow screens.
- Dark theme + overlay: Ensures cinematic look while keeping text readable on top of images.
- CSS variables: Makes theme changes fast and reduces duplication.

## Testing & optimization notes

- I manually resized the viewport and used browser device emulation to verify breakpoints and spacing.
- I tested horizontal scroll with mouse, touch, and keyboard focus to ensure reasonable UX.
- I compressed images and added `alt` text; next steps would be to add srcset or AVIF/WebP fallbacks if needed.

## Next steps / improvements

- Add a keyboard-accessible carousel control (prev/next) and ensure focus trapping isn't needed.
- Implement lazy-loading with intersection observers for finer control.
- Add small progressive JavaScript to enhance accessibility (e.g., hamburger toggle) while keeping the site usable without JS.

---

If you'd like, I can convert any of these sections into inline comments near the relevant HTML/CSS files, or I can generate the small JS enhancements as an optional progressive enhancement.
