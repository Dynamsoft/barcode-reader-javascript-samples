# Using TypeScript in UI Definition

This sample is an implementation of the guide [Customize the UI in New UI Definition Format](https://www.dynamsoft.com/barcode-reader/docs/core/programming/features/ui-customization-js.html?lang=js).

It uses React as the framework for business logic, TypeScript for the UI definition script portion, and imports the UI definition JS in UMD format.

## Quick Start

Install the dependencies, compile `dce.ui.ts`, and start the development server:

```bash
npm install
node compileDceUi.js
npm run dev
```

`npm run dev` does not compile `dce.ui.ts`. Run `node compileDceUi.js` again after each change to that file.

To build the sample for production, run `npm run build`.

## Changes from the Hello World Sample

Compared to [Hello World Sample for React](https://github.com/Dynamsoft/barcode-reader-javascript-samples/tree/main/frameworks/react), the core changes in this sample are:

1. Added `public/dce.ui.v5.xml`, the main UI definition file.
2. Added `dce.ui.ts`, the TypeScript source code for the UI definition file.
3. Added `compileDceUi.js`, used to compile `dce.ui.ts` to generate `public/dce.ui.js`.
4. Updated the `build` script to run `node compileDceUi.js` before building the application.
5. Removed content related to the `ImageCapture` component to focus on the main theme.
6. Modified `VideoCapture` to use a custom UI, and disabled `startCapturing` to demonstrate how to take a photo.
