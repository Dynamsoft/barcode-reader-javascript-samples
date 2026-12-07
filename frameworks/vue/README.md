# Barcode reading in Vue 3

This Vue 3 sample uses Vite and the Composition API to scan from a camera or decode selected image files.

## Run the sample

Use Node.js 24 LTS. From this directory:

```sh
npm install
npm run dev
```

Open the URL Vite prints. Run `npm run build` to type-check and build for production.

## Integration highlights

- [App.vue](./src/App.vue) uses `v-if` / `v-else`, so switching to image mode unmounts the camera component. Using `v-show` instead would leave it mounted and would not trigger cleanup.
- [VideoCapture.vue](./src/components/VideoCapture.vue) uses `useTemplateRef()` to access the preview container after `onMounted` and `onBeforeUnmount` to remove the SDK UI and dispose the camera and router after initialization settles.
- [ImageCapture.vue](./src/components/ImageCapture.vue) owns the file-decoding router. Both components import [dynamsoft.config.ts](./src/dynamsoft.config.ts) for the license, CDN resource path, and WebAssembly preload.

See the [shared camera and license notes](../README.md).
