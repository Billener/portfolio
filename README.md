# Portfolio

My personal portfolio site. Plain HTML and CSS, no build step.

- `index.html`: the page content (about, projects, contact)
- `styles.css`: the look, with automatic light and dark mode

## Publishing

Hosted on Cloudflare Workers (static assets), connected to this GitHub repo. Every push to `main` redeploys the site automatically with `npx wrangler deploy`.

- Live site: https://portfolio.billener-yirgaw10.workers.dev
- `wrangler.jsonc`: Cloudflare settings (serves the files in this folder)
- `.assetsignore`: repo files that should not be served publicly
