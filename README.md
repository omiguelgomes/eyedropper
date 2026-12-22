# Eyedropper

[![CI](https://github.com/omiguelgomes/eyedropper/actions/workflows/ci.yml/badge.svg)](https://github.com/omiguelgomes/eyedropper/actions/workflows/ci.yml)

Turn a drawing or photo into a shareable colour-palette breakdown. Upload an image, get sample points suggested for you, drag and restyle them, then export an image cropped to 9:16 (or another ratio), ready for Instagram or TikTok.

Live: https://eyedropper-palette.vercel.app

<p align="center">
  <img src="docs/demo.webp" alt="Uploading a drawing, adjusting the suggested colour points, and exporting the palette" width="720">
</p>

## How it works

You upload an image and the app suggests around a dozen sample points spread across the colours that matter. Each point reads the pixel underneath it, so the swatch and its label always match the artwork. From there you drag points around, add or remove them, and restyle the labels until the breakdown looks the way you want. The image is cropped to fill a 9:16 frame by default, so it drops straight into a story or a reel. You can pan and zoom the crop, or switch to 4:5, 1:1, 4:3, 16:9 or a custom ratio. The final JPEG is encoded in the browser.

## Suggested points

There are two ways to get points:

- SLIC superpixels run on the server as soon as you open an image, and are always available. The image is downscaled, segmented into colour-coherent regions, and the region centres become sample points. No API key, no external call.
- Claude is a second option in the editor when an `ANTHROPIC_API_KEY` is set. It looks at the image and picks colour-diverse regions on the subject rather than the background, with a short description for each.

The SLIC pass started life as a Python script and was ported to TypeScript so it runs on Vercel's Node runtime, where there is no `python3` to shell out to.

## Editing

The editor is a Konva canvas. The pieces that took the most care:

- Points, swatches, and labels stay anchored to the image as you pan and zoom, rather than floating in screen space.
- Labels snap to edges, centres, and other markers as you drag them, with alignment guides that appear only while they are useful. Hold Alt while dragging to switch snapping off.
- Swatches along each edge are ordered to keep connector lines from crossing, and always draw above the lines when they overlap.

## Stack

- Next.js (App Router) with React and TypeScript
- Konva and react-konva for the canvas editing
- sharp for server-side image work, Vercel Blob for uploads
- Tailwind CSS v4
- Vitest for the unit tests (the layout, snapping, and colour-sampling logic are all covered)

## Running locally

You need Node 22 and a [Vercel Blob](https://vercel.com/docs/vercel-blob) store, because uploads go straight from the browser to Blob.

```bash
npm install
cp .env.example .env.local   # then fill in BLOB_READ_WRITE_TOKEN
npm run dev
```

Then open http://localhost:3000 on a desktop-sized window (1024px or wider).

`ANTHROPIC_API_KEY` is optional. Without it the app uses SLIC only.

## Checks

```bash
npm run typecheck
npm test -- --run
npm run build
```

GitHub Actions runs the same three on every pull request and on every push to `main`.
