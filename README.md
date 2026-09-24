# Eyedropper

Turn a drawing or photo into a shareable colour-palette breakdown. Upload an image, get sample points suggested for you, drag and restyle them, then export a 9:16 image ready for Instagram or TikTok.

Live: https://eyedropper-palette.vercel.app

<p align="center">
  <img src="docs/demo.webp" alt="Uploading a drawing, adjusting the suggested colour points, and exporting the palette" width="720">
</p>

## How it works

You upload an image and the app suggests around a dozen sample points spread across the colours that matter. Each point reads the pixel underneath it, so the swatch and its label always match the artwork. From there you drag points around, add or remove them, and restyle the labels until the breakdown looks the way you want. The export pads the result to a 9:16 frame with a background colour picked from the image borders, so it drops straight into a story or a reel.

## Suggested points

There are two ways to get the initial points, and the app falls back gracefully:

- SLIC superpixels run in-process and are always available. The image is downscaled, segmented into colour-coherent regions, and the region centres become sample points. No API key, no external call.
- Claude can suggest points instead when an `ANTHROPIC_API_KEY` is set. It looks at the image and picks colour-diverse regions on the subject rather than the background, with a short description for each.

The SLIC pass started life as a Python script and was ported to TypeScript so it runs on Vercel's Node runtime, where there is no `python3` to shell out to.

## Editing

The editor is a Konva canvas. The pieces that took the most care:

- Points, swatches, and labels stay anchored to the image as you pan and zoom, rather than floating in screen space.
- Labels snap to edges, centres, and other markers as you drag them, with alignment guides that appear only while they are useful. Hold Alt while dragging to switch snapping off.
- Connector lines are routed so they do not cross each other, and swatches always draw above the lines when they overlap.

## Stack

- Next.js (App Router) with React and TypeScript
- Konva and react-konva for the canvas editing
- sharp for server-side image work, Vercel Blob for uploads
- Tailwind CSS v4
- Vitest for the unit tests (the layout, snapping, and colour-sampling logic are all covered)

## Running locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

Claude suggestions are optional. Without a key the app still works and uses SLIC. To enable them, add to `.env.local`:

```
ANTHROPIC_API_KEY=...
```

Uploads use Vercel Blob in production. Locally they fall back so you can develop without a Blob store.
