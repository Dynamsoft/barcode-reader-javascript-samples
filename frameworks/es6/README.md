# Camera barcode scanning with ES modules

This browser-only sample uses native ES module imports from a CDN. There is no npm install or build step.

## Run the sample

Serve this directory on `localhost` or over HTTPS, then open [es6.html](./es6.html) through that server and allow camera access.

## Integration highlights

- The page uses `<script type="module">` and imports named SDK exports from `dbr.bundle.mjs` instead of using the `Dynamsoft` global from the classic script bundle.
- `CoreModule.engineResourcePaths.rootDirectory` points to jsDelivr so the SDK can fetch its engine resources at runtime. The page initializes the license and uses `CaptureVisionRouter` for continuous camera scanning.

See the [shared camera and license notes](../README.md).
