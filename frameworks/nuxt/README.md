# Barcode reading in Nuxt

This Nuxt 4 sample scans from a camera or decodes selected image files without disabling server rendering for the whole app.

## Run the sample

Use Node.js 24 LTS. From this directory:

```sh
npm install
npm run dev
```

Open the URL printed by Nuxt (normally `http://localhost:3000`). Run `npm run build` for a production build.

## Integration highlights

- [app.vue](./app.vue) wraps both capture modes in `<ClientOnly>` so the scanner UI renders only in the browser. The sample explicitly imports its [VideoCapture.client.vue](./components/VideoCapture.client.vue) and [ImageCapture.client.vue](./components/ImageCapture.client.vue) components; preserve the `<ClientOnly>` wrapper rather than relying on Nuxt's `.client.vue` auto-import behavior for these explicit imports.
- Both capture components import [dynamsoft.config.ts](./dynamsoft.config.ts) for the license, CDN resource path, and WebAssembly preload. Keep that setup in the capture components, not at the top level of the universal app shell.

See the [shared camera and license notes](../README.md).
