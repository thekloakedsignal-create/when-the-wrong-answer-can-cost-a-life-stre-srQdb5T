# When the Wrong Answer Can Cost a Life

A static, single-page publication of the plain-language report *"Why Homeless Women and Youth Need a Different Kind of AI"* — covering the StreetChat behavioural specialisation, the three-model comparison benchmark, and live street-level conversation logs.

## Stack

Plain HTML, CSS, and vanilla JavaScript. No build step, no dependencies.

- `index.html` — report content, published verbatim, with full SEO/social meta in the `<head>`
- `styles.css` — Playfair Display typography, cream/black/purple theme
- `script.js` — reading progress bar, scroll-spy navigation, mobile menu, back-to-top
- `og-image.svg` — design source for the 1200×630 link-preview card
- `og-card.html` — one-click generator that renders the card and downloads `og-image.png` (not linked from the report; marked `noindex`)

## SEO and link previews

`index.html` ships with Open Graph tags, an X/Twitter `summary_large_image` card, a canonical URL, robots directives, and JSON-LD `Article` structured data. Image URLs point at the GitHub Pages deployment, so previews resolve no matter which public link is shared.

**One manual step for the preview image** (crawlers require PNG/JPG, not SVG):

1. Open `og-card.html` in a browser and click **Download og-image.png**.
2. In the GitHub repository, choose **Add file → Upload files** and upload `og-image.png` to the root.
3. Wait ~1 minute for Pages to redeploy.

Notes:

- Social platforms **cache** previews aggressively. After uploading the image, re-scrape with the [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) or [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) — or test any link at [opengraph.xyz](https://www.opengraph.xyz/).
- If the site ever moves to a custom domain, update `canonical`, `og:url`, the `og:image`/`twitter:image` URLs, and the JSON-LD `image`/`@id` in `index.html`.

## Run locally

Open `index.html` in a browser. An internet connection is needed once to load the Playfair Display webfont; everything else is local.

## Deploy

Serve the repository root with any static host (GitHub Pages, Netlify, Cloudflare Pages). No server code or environment variables required.