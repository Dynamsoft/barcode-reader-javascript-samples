# Barcode reading in Next.js

This Next.js App Router sample scans from a camera or decodes selected image files in the browser.

## Run the sample

Use Node.js 24 LTS. From this directory:

```sh
npm install
npm run dev
```

Open the URL printed by Next.js (normally `http://localhost:3000`). To run the production build, use `npm run build` followed by `npm start`.

## Integration highlights

- [app/page.tsx](./app/page.tsx) is a Client Component (`"use client"`) and loads both capture components with `next/dynamic` and `{ ssr: false }`. The `ssr: false` option prevents the browser-dependent SDK modules from being evaluated during server rendering; `"use client"` alone does not disable prerendering.
- [VideoCapture](./components/VideoCapture/VideoCapture.tsx) and [ImageCapture](./components/ImageCapture/ImageCapture.tsx) import [dynamsoft.config.ts](./dynamsoft.config.ts) inside that client-only boundary. Keep the license initialization, CDN resource path, and WebAssembly preload out of the server layout.

See the [shared camera and license notes](../README.md).
