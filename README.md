# Netflix-Style Landing Page — Capstone

This is a mobile-first, responsive Netflix-style landing page built with **HTML and CSS only**.

## Project structure

```
netflix-landing-project/
├─ README.md
├─ index.html
├─ assets/
│  ├─ images/
│  │  ├─ hero.jpg  (referenced in css via /mnt/data/htm.PNG)
│  │  ├─ card-1.jpg
│  │  └─ ...
│  └─ icons/
│     └─ profile.svg
├─ css/
│  ├─ styles.css
│  └─ utilities.css
└─ docs/
   └─ design-breakdown.md
```

> Note: For the demo hero image I referenced the uploaded file available at `/mnt/data/htm.PNG`. Replace images in `assets/images/` with your own optimized images.

## How to run

1. Open `index.html` in your browser.  
2. Resize the window to test responsiveness.  
3. Replace image placeholders in `assets/images/` with real posters.

## What I learned

- Mobile-first responsive layout techniques  
- Horizontal scroll carousels with `scroll-snap`  
- Hover states and card transforms  
- Use of CSS variables for consistent theming

## Challenges faced

- Sourcing good free poster images for cards  
- Ensuring good contrast on hero text

## Next steps / improvements

- Add keyboard accessibility for carousel controls  
- Lazy-load images using `loading="lazy"`  
- Add small JavaScript for hamburger toggle and accessible controls
