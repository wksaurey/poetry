# poem-site

Static single-page site for the poem **Dandelion Boy** (Kolter Saurey, 2026).

Plain HTML + CSS. No JS, no build step, no external requests — open
`index.html` in a browser and that's the site.

## Deploy

**GitHub Pages**: push this repo (public) → Settings → Pages → deploy from
branch `main`, root. Live at `https://<user>.github.io/<repo>/`.

**Codeberg Pages**: push to a repo named `pages` (or a `pages` branch).
Live at `https://<user>.codeberg.page/`. For a custom domain, add a
`.domains` file containing the domain (e.g. `poem.huntbrothers.com`) and
point a CNAME at `pages.codeberg.page`.

**Anywhere else**: it's two files; any static host or web root works.
