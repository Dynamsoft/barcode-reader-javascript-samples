# Camera barcode scanning in Electron

This sample runs the Dynamsoft Barcode Reader JavaScript SDK in an Electron window, without a web server or front-end bundler.

## Run the sample

Use Node.js 24 LTS. From this directory:

```sh
npm install
npm start
```

Allow camera access if prompted. If the preview cannot start, check the desktop OS camera privacy settings.

## Integration highlights

- [main.js](./main.js) creates the `BrowserWindow` and loads the local [index.html](./index.html). The camera and decoding logic run in the renderer, not in Electron's main process.
- The HTML loads `dbr.bundle.js` from the installed npm package. [action.js](./action.js) sets `engineResourcePaths.dbrBundle` to the same local `dist/` directory, so the renderer can also find the workers and WebAssembly there. This does not make license validation offline.
- [action.js](./action.js) initializes the license, attaches the SDK's default camera UI, and displays results from continuous scanning.

See the [shared license notes](../README.md).
