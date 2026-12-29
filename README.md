# Kea Keys (alternative brand, working title)

Insurance alternative to Kapai Keys, rebranded around a curious kea in the spirit of Toi Toi Valley. Same product: shoebox-first spoon-key hunt, four-stage story build, flat-pack cardboard body, tangible moving keys arriving in the later stage, concert finish. Designed to be scalable and drop-shippable.

Static site in `public/` (index.html, app.js, styles.css, images.js). Playable keyboard, drums, voices, echo, loop and interactive Build Book 1 all run client-side. Artwork is placeholder SVG kea illustrations in images.js, ready to swap for final art.

## Host on GitHub Pages

Option A, simplest: copy the contents of `public/` to the root of a new GitHub repo (e.g. `kea-keys`), push, then in the repo go to Settings > Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`, save. Site appears at https://<username>.github.io/kea-keys/

Option B: keep this folder structure, push the whole repo, and use a GitHub Actions Pages workflow that uploads `public/` as the artifact. Or move `public/*` to `docs/` and set Pages folder to `/docs`.

## Caveats

- Waitlist and feedback forms POST to `/api/waitlist` and `/api/feedback`. GitHub Pages is static only, so forms will show an error until pointed at a backend (Cloudflare Pages Functions + D1, as on the Kapai Keys site, or a form service).
- Domain in footer is placeholder `kea-keys.example`. Replace once a domain is chosen. Name ideas not yet checked for trademark/domain: Kea Keys, Tui's Tunes, Moa's Music, Weka's Waiata.
- No Kapai/Tamatea/Pipi/Uncle Slim/Uncle Anzac references remain (verified by grep, 29 Dec 2026).
