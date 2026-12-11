# RR Wardrobe

An iPad dress-up game for two sisters who love dress up in real life— mix and match clothes on their own little figures.

Built for my kids — optimized for their iPad screen size (landscape).

**Play it:** https://jessiex95.github.io/rr-wardrobe/

## What you can do

- Two sister figures stand on a quiet, paper-toned backdrop. Tap one to zoom in.
- Drag to turn her through front, side and back views.
- Open the frosted-glass wardrobe panel and dress her up: tops, dresses (princess ball gowns, a rainbow dress, sundresses and more) and bottoms in different materials (knit, denim, corduroy, velvet, puffer, raincoat), shoes and boots, hair clips, hats and scarves — across all four seasons.
- It's icon-only on purpose, so no reading is needed. Her outfit and the backdrop are saved on the iPad.

## Where it comes from

The figures and clothes are AI-illustrated, but the ideas are ours: the kids and I decide what's in the closet, starting from what they actually like to wear. It's a sibling to [RR Story](https://github.com/jessiex95/rr-read), our read-aloud picture-book app.

## How it works

- A single `index.html` plus the images in `img/` — no build step, no dependencies. Open `index.html` in a browser to play.
- Outfits are drawn on a canvas and fitted to each figure using the per-pose measurements in `img/meta.json`.
- Progress is stored in the browser's `localStorage`.

## Put it on an iPad

Open the site in Safari → Share → **Add to Home Screen**. It opens full screen with the RR Wardrobe icon (a little dress on a hanger).

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game |
| `img/` | Figure poses, backdrops and per-pose fit data |
| `logo.svg` | Source of the app icon |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Web, bookmark and Home Screen icons |
| `manifest.json` | Home Screen / standalone-app settings |

## Publishing

Hosted with GitHub Pages from the `main` branch root (Settings → Pages).
