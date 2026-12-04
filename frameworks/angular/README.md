# Barcode reading in Angular

This Angular 20 sample uses standalone components to scan from a camera or decode selected image files.

## Run the sample

Use Node.js 24 LTS. From this directory:

```sh
npm install
npm start
```

Open the URL printed by Angular CLI (normally `http://localhost:4200`). Run `npm run build` for a production build.

## Integration highlights

- The [root template](./src/app/app.component.html) uses `@if` to mount only the active capture component. [VideoCapture](./src/app/video-capture/video-capture.component.ts) accesses the preview container via `@ViewChild`, attaches the SDK UI in `ngAfterViewInit`, and disposes SDK instances in `ngOnDestroy`.
- The video result callback uses `NgZone.run()` when updating `resultText`, so Angular updates the template for results emitted by the SDK.
- [ImageCapture](./src/app/image-capture/image-capture.component.ts) handles file decoding separately. Both components import [dynamsoft.config.ts](./src/app/dynamsoft.config.ts) for the license, CDN resource path, and WebAssembly preload.

See the [shared camera and license notes](../README.md).
