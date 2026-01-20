 strings or use a simple i18n mapping.
- For SEO, add meta tags and structured data (JSON-LD) for organization and launches.

Accessibility and performance:# Mania Aerospace - Static Website Starter

This repository contains a static, responsive website template for "Mania Aerospace" inspired by public-space agency sites.

Files:
- `index.html` — main page
- `css/styles.css` — styling (responsive)
- `js/main.js` — client-side behavior (fetches launches)
- `data/launches.json` — sample launch data
- `assets/` — place logos, hero image, gallery photos, favicon here

How to use:
1. Replace images in `assets/` (logo.svg, hero-bg.jpg, gallery-*.jpg).
2. Edit mission, about and launches content.
3. For dynamic backend contact, wire the form to your server or use a service (Formspree, Netlify Forms).
4. Open `index.html` in a browser to preview.
5. Deploy to GitHub Pages, Netlify, Vercel, or any static hosting.

Customization tips:
- To add more launch metadata, extend `data/launches.json` and adjust `renderLaunches` in `js/main.js`.
- To support multiple languages, externalize
- Images use `loading="lazy"`.
- Skip link for keyboard users.
- ARIA attributes on navigation and toggle.
- Keep hero image optimized (WebP recommended).

If you want:
- a CMS integration (Netlify CMS / Sanity),
- React/Vue/Next.js starter,
- a deployment guide to GitHub Pages or Netlify,
tell me which and I can generate it next.
