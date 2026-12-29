# Kea Keys (alternative brand, working title)

IP-insurance alternative centred on Kia and Kaha Kea, the twin kea of Toi Toi Valley, with Penny Pukeko, No Worries Weka, Maria Moa and Piha Penguin as supporting cast. Same product: shoebox-first spoon-key hunt, four-stage story build, flat-pack cardboard body, tangible moving keys arriving in the later stage, concert finish. Designed to be scalable and drop-shippable.

Static site in `public/` (index.html, app.js, styles.css, images.js). Playable keyboard, drums, native bird voices and dawn chorus, echo, loop and interactive Build Book 1 all run client-side, with accessibility features (skip link, keyboard operation, aria labels, reduced motion, forced colours).

Artwork is placeholder SVG in images.js and needs redoing for Kia and Kaha Kea before any public use. Alt text and captions already name the twins.

## Host on GitHub Pages

Live repo: wcdmanz-netizen/kea-keys, site https://wcdmanz-netizen.github.io/kea-keys/ (copy contents of `public/` to repo root, push to `main`, Pages from branch root).

## Caveats

- Waitlist and feedback forms POST to `/api/waitlist` and `/api/feedback`. GitHub Pages is static only, so forms will show an error until pointed at a backend.
- Footer domain is placeholder `kea-keys.example`. Domain decision is parked until David has talked to Ian Kearney and Will Keys. Nothing bought.
- No references to the other brand or its characters remain in public files or this README (verified by grep, 30 Dec 2026).
