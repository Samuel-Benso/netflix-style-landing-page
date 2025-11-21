# Design Breakdown

## Research notes
I studied the Netflix landing page for layout, spacing, large hero, and horizontal content rows. Key takeaways:
- Strong hero with full-bleed image and overlay
- Multiple content rows with horizontal scroll
- Clean dark theme and crisp CTAs

## Component breakdown
- Header: logo (left), nav (center), profile icon (right)
- Hero: large image background + overlay text + CTA buttons
- Cards: poster image + title, hover scale
- Footer: simple links

## AI Prompts used
1. "Create mobile-first HTML structure for a streaming landing hero section"  
2. "CSS for horizontal scroll row with card hover scale and snap"  
3. "Responsive CSS breakpoints for layout that changes grid columns"

## Final snippet choices
- Mobile-first CSS with `scroll-snap` and `overflow-x:auto` for carousels
- CSS variables for core colors
- card hover uses `transform: scale(1.05)` with shadow

## Notes
Replace placeholder images in `assets/images/` with optimized posters and include `alt` text for accessibility.
