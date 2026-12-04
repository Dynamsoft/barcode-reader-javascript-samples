# Barcode reading in React

This React 19 sample uses Vite and TypeScript to scan from a camera or decode selected image files. It does not use Create React App.

## Run the sample

Use Node.js 24 LTS. From this directory:

```sh
npm install
npm run dev
```

Open the URL Vite prints. For a production build, run `npm run build` (TypeScript build followed by Vite).

## Integration highlights

- [App.tsx](./src/App.tsx) renders either capture component. Switching to image mode unmounts the camera component rather than just hiding its preview.
- [VideoCapture.tsx](./src/components/VideoCapture/VideoCapture.tsx) uses a `useRef` DOM container and initializes the camera in `useEffect`. Cleanup marks that effect run as disposed and releases the SDK instances once initialization settles. This matters when tabs switch during initialization and when [`StrictMode`](./src/main.tsx) runs an extra setup/cleanup cycle in development.
- [ImageCapture.tsx](./src/components/ImageCapture/ImageCapture.tsx) keeps the router promise in a ref, reuses it across selected files, and disposes the router on unmount.
- Both components import [dynamsoft.config.ts](./src/dynamsoft.config.ts) to initialize the license, point engine resources at jsDelivr, and preload WebAssembly.

See the [shared camera and license notes](../README.md).
