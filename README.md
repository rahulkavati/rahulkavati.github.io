# rahulkavati.com

Personal site. Built with [Astro](https://astro.build): static HTML and CSS, one tiny inline script.

The page follows the visitor's clock: morning, day, evening and night each get their own light, ink colour and drawn sky. Add `?time=night` (or `morning`, `day`, `evening`) to the URL to preview a look.

No analytics, no cookies, no trackers. Fonts are self-hosted.

## Run it

```sh
npm install
npm run dev      # local preview at http://localhost:4321
npm run build    # static site in dist/
```

## Where things live

- `src/pages/index.astro`: the page and all its copy
- `src/components/Sketch.astro`: the pen sketches (swap in hand-drawn ones here)
- `src/styles/global.css`: the four time-of-day themes and layout
- `src/layouts/Base.astro`: head, fonts, link preview and the clock script

## Deploy

Cloudflare Pages, connected to this repo. Build command `npm run build`, output folder `dist`.
