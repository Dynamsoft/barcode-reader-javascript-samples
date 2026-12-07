# Camera barcode scanning with RequireJS

This sample uses RequireJS (AMD) to load the SDK in a browser. There is no npm install or build step.

## Run the sample

Serve this directory on `localhost` or over HTTPS, then open [requirejs.html](./requirejs.html) through that server and allow camera access.

## Integration highlights

- The page passes the CDN URL for `dbr.bundle.js` to `require()` and gets the SDK namespaces from the callback argument, rather than relying on a global variable or loading the `.mjs` build.
- The callback sets the CDN root for engine resources and initializes the license before setting up continuous scanning with the SDK's default camera UI.

See the [shared camera and license notes](../README.md).
