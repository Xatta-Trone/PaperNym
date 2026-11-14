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

After the site has a domain, change the `og:image` link in `index.html` to the full URL
(for example `https://papernym.vercel.app/assets/og.png`); some sites that show link
previews need an absolute address.
