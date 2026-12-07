# Camera barcode scanning in a PWA

This sample adds a web app manifest and service worker to a browser camera scanner. There is no npm install or build step.

## Run the sample

Serve this directory on `localhost` or over HTTPS, open [helloworld-pwa.html](./helloworld-pwa.html), and allow camera access. Load the sample while online first so the service worker can install and populate its cache. On a browser that supports installation, use its install or Add to Home Screen option.

## Integration highlights

- [helloworld-pwa.json](./helloworld-pwa.json) defines the launch URL and icons. [service-worker.js](./service-worker.js) precaches the app shell and selected SDK resources, then serves cached responses while refreshing them from the network. Authorization requests are excluded from runtime caching, so cached assets do not guarantee offline license validation.
- When upgrading the SDK, keep the bundle URL in [helloworld-pwa.html](./helloworld-pwa.html) and the resource URLs in [service-worker.js](./service-worker.js) in sync, and bump the cache version.
- The scanner checks `singleFrameMode` after opening the camera. When the SDK falls back to single-frame capture (for example, in an iOS PWA), the sample increases the decoding timeout to 15 seconds.

See the [shared camera and license notes](../README.md).
