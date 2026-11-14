# PaperNym website

A static landing page: `index.html` (with inline CSS and JavaScript) and the images in
`assets/`. No build step and no dependencies.

## Deploy to Vercel

1. In Vercel, choose **Add New → Project** and import the `Xatta-Trone/PaperNym` repository.
2. Set **Root Directory** to `website`. Leave **Framework Preset** as *Other*, and leave the
   build command and output directory empty.
3. Click **Deploy**.

Or from this folder with the Vercel CLI: `npx vercel` (and `npx vercel --prod` to publish).

`vercel.json` turns on clean URLs, caches `assets/` for a week, adds basic security headers,
and adds two short links: `/download` (latest GitHub release) and `/github`.

## What updates by itself

The page asks the GitHub API for the latest release when it loads, then shows that version
and links the download buttons straight to the `.exe` and `.deb` files. If the request
fails, the buttons fall back to the latest-release page.

## Preview locally

Open `index.html` in a browser, or run `python -m http.server -d website 8000` from the
repository root and visit http://localhost:8000.

## SEO and link previews

`index.html` has a title and description, a canonical URL, Open Graph and X/Twitter tags
with a 1200x630 preview image (`assets/og.png`, made from `marketing/papernym-og.html`),
and JSON-LD structured data for the app (`SoftwareApplication`) and the FAQ (`FAQPage`).
`sitemap.xml`, `robots.txt` and `site.webmanifest` sit next to it.

These need the site's full address, which is set to `https://papernym.vercel.app`. If
Vercel gives you a different address, or you add your own domain, replace it everywhere
(run from the repository root, with your address in place of the example):

```bash
grep -rl "https://papernym.vercel.app" website | xargs sed -i "s#https://papernym.vercel.app#https://papernym.example.org#g"
```

After deploying, check the previews with https://www.opengraph.xyz and the structured data
with https://search.google.com/test/rich-results, then submit `sitemap.xml` in Google
Search Console.
