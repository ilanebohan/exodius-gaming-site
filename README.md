# exodius-gaming-site

Static site served by GitHub Pages at https://exodius-gaming.com (no build step).

- `index.html`: studio landing page (BREACH showcase). Plain HTML/CSS, images in `assets/`. Facts, screenshots and trailer follow the Steam store page: change both together. Like the store page, the text never names or counts classes, maps or guns.
- `breach/privacy/index.html`: Breach privacy policy, linked from Steamworks. Update the effective date on every change.
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`: tab icons, drawn from the Breach app icon. `assets/share-dusk.jpg` is the link preview image (1200x630); give it a new name when it changes, because chat apps keep the old one in cache.
- `robots.txt`, `sitemap.xml`: for search engines. Add every new page to the sitemap.
- `CNAME`: custom domain for GitHub Pages. Do not delete it.

Kept separate from the Breach master server on purpose: this site has no backend and no access to it.
