# Barcode reading in Svelte

This Svelte sample uses Vite and TypeScript to scan from a camera or decode selected image files.

## Run the sample

Use Node.js 24 LTS. From this directory:

```sh
npm install
npm run dev
```

Open the URL Vite prints. Run `npm run build` for a production build.

## Integration highlights

- [App.svelte](./src/App.svelte) switches capture modes with an `{#if}` block, so the inactive component is destroyed.
- [VideoCapture.svelte](./src/components/VideoCapture.svelte) uses `bind:this` for the preview container. Its `onMount` callback starts async SDK initialization but stays synchronous itself so it can return a cleanup function to Svelte.
- [ImageCapture.svelte](./src/components/ImageCapture.svelte) manages its router with `onMount` and `onDestroy`. Both components import [dynamsoft.config.ts](./src/dynamsoft.config.ts) for the license, CDN resource path, and WebAssembly preload.

See the [shared camera and license notes](../README.md).
