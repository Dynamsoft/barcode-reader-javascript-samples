# Camera barcode scanning with plain TypeScript

This sample uses TypeScript and Rollup without a UI framework. It scans continuously from the camera and displays the decoded results on the page.

## Run the sample

Use Node.js 24 LTS. From this directory:

```sh
npm install
npm run build
```

Serve the generated `dist/` directory on `localhost` or over HTTPS, and open it in a browser with camera access.

## Integration highlights

- [index.ts](./index.ts) imports the SDK from npm, attaches the default camera view to the DOM, and updates the results directly without framework bindings.
- [rollup.config.mjs](./rollup.config.mjs) resolves the browser entry, builds `dist/index.js` as UMD, and copies [public/index.html](./public/index.html) into `dist/`. The SDK JavaScript is bundled; the engine resources still load from jsDelivr as configured in [index.ts](./index.ts).

See the [shared camera and license notes](../README.md).
