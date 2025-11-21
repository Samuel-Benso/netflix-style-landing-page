# Netflix-Style Landing Page — Capstone

A clean, media-rich, mobile-first Netflix-inspired landing page built with semantic HTML and responsive CSS only. A responsive static landing page that demonstrates layout, hero treatment, horizontally scrollable media rows, and mobile-first CSS patterns.

**Table of contents**

- Overview
- Project structure
- Features
- Getting started

# Netflix-Style Landing Page — Capstone

I built a clean, media-rich, mobile-first Netflix-inspired landing page using semantic HTML and responsive CSS only. This project demonstrates layout techniques, hero treatment, horizontally scrollable media rows, and mobile-first CSS patterns.

**Table of contents**

- Overview
- Project structure
- Features
- Getting started
- My approach (step-by-step)
- What I learned
- Challenges I faced
- Documentation
- Notes / Submission

**Overview**

I built this capstone project as a Netflix-style landing page using only HTML and CSS. My goal was to break a real-world design into manageable components, implement a clean, responsive UI, and document the process. The page focuses on a strong hero section, multiple content rows with media cards, and a simple footer — all styled with mobile-first responsive CSS.

**Project structure**

```
netflix-landing-project/
├─ README.md
├─ index.html
├─ assets/
│  ├─ images/
│  │  ├─ hero.jpg
│  │  ├─ card-1.jpg
│  │  └─ ...
│  └─ icons/
│     └─ profile.svg
├─ css/
│  ├─ styles.css
│  └─ utilities.css (optional)
└─ docs/
	└─ design-breakdown.md
```

**Features**

- Header / Navigation with a Netflix-style logo, navigation links, and a profile icon placeholder.
- Hero section with a large background image, overlay text, and call-to-action buttons.
- Minimum 3 content rows (e.g., Trending, New Releases, Continue Watching) with horizontally scrollable media cards or responsive grids.
- Media cards with poster image, hover effect, and subtle title overlay.
- Footer with columns/links and copyright.
- Mobile-first responsive CSS with breakpoints for tablet and desktop.

**Getting started**

1. Open `index.html` in a browser (no build step required).
2. Replace placeholder images in `assets/images/` with my optimized assets.
3. Test responsiveness by resizing the browser or using device emulation.

Tip: Use `loading="lazy"` on `<img>` elements and optimize images for web to improve performance.

**My approach (step-by-step)**

1. Research: I inspected Netflix’s real landing page to understand layout, spacing, and visual hierarchy.
2. Break the design into components: Header, Hero, Content Rows, Media Card, Footer.
3. Ask AI (optional) to suggest HTML block structure and CSS strategies, but I only used code I fully understood.
4. Build mobile-first: I wrote semantic HTML and base CSS for small screens, then added breakpoints for larger viewports.
5. Test: I resized the viewport, checked spacing, contrast, and accessibility considerations.
6. Optimize: I compressed images, added `alt` text, and removed unused CSS.
7. Document: I filled out `docs/design-breakdown.md` with research notes, AI prompts used, and final component snippets.

**What I learned**

- Translating a real-world UI into semantic, component-based HTML.
- Mobile-first responsive patterns and breakpoints.
- Implementing horizontally scrollable rows (with good UX) and hover effects using CSS only.
- Organizing assets and keeping a clean project structure.

**Challenges I faced**

- Choosing images that read well at small sizes and maintain legibility on top of hero overlays.
- Achieving accessible contrast while keeping a cinematic style.

**Documentation**

- `README.md` — Summary and how-to.
- `docs/design-breakdown.md` — My breakdown of the Netflix design, research notes, AI prompts I used, final snippet choices, and a short explanation of each component.

**Assets guidance**

- Put all pictures in `assets/images/` (hero.jpg, card-1.jpg, card-2.jpg, ...).
- Put UI icons (SVGs) in `assets/icons/` (profile.svg, arrow.svg, logo.svg).
- Keep images optimized and include descriptive `alt` attributes.

**Submission notes & mentoring guidance**

This project trained me to solve problems independently: research, break tasks into parts, use AI as a helper, and produce code I can explain. I recommend attempting the build yourself first. If your submission needs improvements, your mentor will review and guide you.

- Try first: build the page without external JavaScript (except for progressive enhancement if you add it later).
- Use AI to speed up tasks, but only include code you fully understand and can explain.

If you want, I can also:

- Review your `docs/design-breakdown.md` and suggest clearer explanations.
- Create a short checklist for accessibility and performance tests.
