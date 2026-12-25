# Dynamsoft Barcode Reader Samples for the Web

This repository contains multiple samples that demonstrate how to use the [Dynamsoft Barcode Reader JavaScript Edition](https://www.dynamsoft.com/barcode-reader/sdk-javascript/?utm_source=sampleReadme) for creating web-based barcode scanning applications.

---

## System Requirements

### Secure Context (HTTPS Deployment)

When deploying your application/website for production, make sure to serve it via a secure HTTPS connection. This is required for two reasons:

- Access to the camera video stream is only granted in a security context. Most browsers impose this restriction.
- Dynamsoft License requires a secure context to work.

> Some browsers like Chrome may grant access for `http://127.0.0.1` and `http://localhost` or even for pages opened directly from the local disk (`file:///...`). This can be helpful for temporary development and testing.

### Browser Compatibility

The following table is a list of supported browsers based on the above requirements:

| Browser Name |     Version      |
| :----------: | :--------------: |
|    Chrome    | v78+             |
|   Firefox    | v68+             |
|     Edge     | v79+             |
|    Safari    | v14.5+           |

Apart from the browsers, the operating systems may impose some limitations of their own that could restrict the use of the SDK.

---

## License

A default trial license is included which allows you to test the sample apps for up to 24 hours. You can [request a 30-day trial license](https://www.dynamsoft.com/customer/license/trialLicense?product=dbr&package=js&utm_source=sampleReadme) via the Dynamsoft website to evaluate further.

>[!IMPORTANT]
> Once your trial license expires, the SDK will throw an error and cease to function. You can visit the [Dynamsoft Customer Portal](https://www.dynamsoft.com/customer/license/trialLicense?product=dbr&utm_source=sampleReadme&package=js) to view your trial license details. Additionally, it's possible to extend the trial period via the customer portal, allowing for a total trial duration of 60 days.

---

## Get the Code

Cloning the full repository may be slow due to its extensive history. To get started quickly, you have a few options:

- Download as [zip](https://github.com/Dynamsoft/barcode-reader-javascript-samples/archive/refs/heads/main.zip)
- Download as [tar.gz](https://github.com/Dynamsoft/barcode-reader-javascript-samples/archive/refs/heads/main.tar.gz)
- Shallow clone with Git:

```git
git clone https://github.com/Dynamsoft/barcode-reader-javascript-samples.git --depth 1
```

> [!NOTE]
> If you expect unstable network conditions or prefer to work entirely offline, you can download the [offline package from Dynamsoft website](https://www.dynamsoft.com/barcode-reader/downloads/1000003-confirmation/). This includes the full repository and all required dependencies for offline use.

---

## Running the Samples Locally

The standalone samples in the `basics/` folder (`hello-world.html`, `scan-a-single-barcode.html`, `read-an-image.html`) load the SDK from a CDN, so you can open them directly by double-clicking — no web server required (an internet connection is needed). The "Try a sample image" button in `read-an-image.html` requires a web server.

The scenario samples also load the SDK from a CDN. Most of them load a JSON template or another local file, which browsers block for pages opened from the local disk. Open the scenario samples through a web server.

To browse the samples, open `index.html` in your browser. It links to every sample in the repository except `scenarios/debug/` and `scenarios/use-typescript-in-ui-definition/`, which have their own README files.

For framework samples, follow the instructions in each subfolder's README (typically `npm install` then `npm run dev`).

If you need a web server for standalone or scenario samples, open the root folder of the repository in the server, because some samples load files from the `assets/` folder. Here's a quick method using [Visual Studio Code](https://code.visualstudio.com/):

1. Install the [Five Server extension](https://marketplace.visualstudio.com/items?itemName=yandeu.five-server) from the VS Code Marketplace.

2. Right-click on an HTML file and select "Open with Five Server". This will serve the application at `http://127.0.0.1:5500/`.

---

## Sample Folders

- **`basics/`** - Three foundational samples: hello-world, scan-a-single-barcode, and read-an-image.

- **`scenarios/`** - Focused scenario samples that show common real-world uses of Dynamsoft Barcode Reader.

- **`frameworks/`** - Framework-specific examples demonstrating how to integrate Dynamsoft Barcode Reader into common web and hybrid frameworks.

---

## Vibe Coding with AI Agents

This repository ships an **AI coding skill** that gives GitHub Copilot, Claude, and Codex deep knowledge of the Dynamsoft Barcode Reader JavaScript SDK — so you can describe what you want and get working code instantly.

### How It Works

The skill lives in:

```
.github/skills/dbr-js-sample-creator/   ← GitHub Copilot (auto-discovered)
.claude/skills/dbr-js-sample-creator/   ← Claude Code (auto-discovered)
.codex/skills/dbr-js-sample-creator/    ← OpenAI Codex (auto-discovered)
```

No installation or configuration needed — just clone the repo and open it in your AI-enabled editor.

### Example Prompts

Open your AI agent (e.g. GitHub Copilot Chat in agent mode) and try:

- *"Create a plain HTML barcode scanner that reads from camera and shows results"*
- *"Build a React component that scans barcodes with proper cleanup"*
- *"Make a Vue 3 page that decodes barcodes from an uploaded image"*
- *"Write an ES6 module barcode scanner using the CDN .mjs bundle"*
- *"Scan QR codes only using a custom JSON template"*

The agent will automatically load the skill and generate correct, production-ready code using the right SDK version, license key, API patterns, and framework conventions — without you needing to read any documentation.

---

## Documentation

For the developer guide and full API reference of Dynamsoft Barcode Reader JavaScript library, please check out the [documentation](https://www.dynamsoft.com/barcode-reader/docs/web/programming/javascript/user-guide/index.html?utm_source=sampleReadme).

- [API Docs](https://www.dynamsoft.com/barcode-reader/docs/web/programming/javascript/api-reference/index.html?utm_source=sampleReadme)

---

## Support

If you have any questions, feel free to [contact Dynamsoft support](https://www.dynamsoft.com/company/contact?utm_source=sampleReadme).

---

## Sample List

### Hello World

- [hello-world.html](./basics/hello-world.html) — Demonstrates continuously scanning and collecting multiple unique barcodes via camera.
- [scan-a-single-barcode.html](./basics/scan-a-single-barcode.html) — Demonstrates single-barcode scanning: stops and returns as soon as the first barcode is detected.
- [read-an-image.html](./basics/read-an-image.html) — Demonstrates how to decode and read barcodes from uploaded image files.

### Frameworks

- [angular/](./frameworks/angular/) — Angular examples.
- [blazor/](./frameworks/blazor/) — Blazor (.NET) examples.
- [capacitor/](./frameworks/capacitor/) — Capacitor mobile hybrid examples.
- [electron/](./frameworks/electron/) — Electron desktop examples.
- [es6/](./frameworks/es6/) — Plain ES6 module examples.
- [maui-blazor-hybrid/](./frameworks/maui-blazor-hybrid/) — MAUI Blazor Hybrid (.NET) examples.
- [native-ts/](./frameworks/native-ts/) — Native TypeScript examples.
- [next/](./frameworks/next/) — Next.js examples.
- [nuxt/](./frameworks/nuxt/) — Nuxt examples.
- [pwa/](./frameworks/pwa/) — Progressive Web App examples.
- [react/](./frameworks/react/) — React examples.
- [requirejs/](./frameworks/requirejs/) — RequireJS (AMD) examples.
- [svelte/](./frameworks/svelte/) — Svelte examples.
- [vue/](./frameworks/vue/) — Vue examples.
- [webview/](./frameworks/webview/) — Native WebView examples for Android/iOS.

### Scenarios

- [pick-one-to-fill/](./scenarios/pick-one-to-fill/) — Fills a selected form field by scanning the matching barcode on a label.
- [cart-builder/](./scenarios/cart-builder/) — Single-page demo illustrating adding scanned items into a shopping cart.
- [scan-and-search/](./scenarios/scan-and-search/) — Example that scans a barcode and performs a lookup/search operation.
- [tip-and-beep/](./scenarios/tip-and-beep/) — Camera scanning with rotating tip messages and beep feedback on successful detection.
- [show-result-texts-on-the-video/](./scenarios/show-result-texts-on-the-video/) — Overlay decoded text on live video while scanning.
- [batch-inventory/](./scenarios/batch-inventory/) — Batch scanning workflow for inventory collection with a session summary.
- [read-a-drivers-license/](./scenarios/read-a-drivers-license/) — Demo for reading and parsing a driver's license image/data.
- [read-vin/](./scenarios/read-vin/) — Demo for reading and parsing a VIN (vehicle identification number) code.
- [read-and-parse-GS1-AI/](./scenarios/read-and-parse-GS1-AI/) — Example showing GS1 AI parsing and data extraction.
- [scan-qr-code/](./scenarios/scan-qr-code/) — QR code targeted demo and settings.
- [scan-common-1D-and-2D/](./scenarios/scan-common-1D-and-2D/) — Demo configured to detect a wide range of barcode formats.
- [scan-common-2D-codes/](./scenarios/scan-common-2D-codes/) — Focused on common 2D barcode formats decoding.
- [scan-datamatrix-code/](./scenarios/scan-datamatrix-code/) — DataMatrix code targeted demo with optimized settings.
- [scan-dpm-codes/](./scenarios/scan-dpm-codes/) — Demo for reading Direct Part Mark (DPM) codes etched or marked on surfaces.
- [scan-1D-Retail/](./scenarios/scan-1D-Retail/) — 1D retail barcode tuning example.
- [scan-1D-Industrial/](./scenarios/scan-1D-Industrial/) — 1D industrial barcode tuning example.
- [scan-from-distance/](./scenarios/scan-from-distance/) — Demo for scanning barcodes from a distance (auto zoom and decoder tuning).
- [locate-an-item-with-barcode/](./scenarios/locate-an-item-with-barcode/) — UI to help locate items with barcodes in a list or layout.
- [grid-barcode-reading/](./scenarios/grid-barcode-reading/) — Scan a grid of DataMatrix / QR codes from an uploaded image with fast scan, layout analysis, and deep decode.
- [use-typescript-in-ui-definition/](./scenarios/use-typescript-in-ui-definition/) — Uses React as the framework for business logic, TypeScript for the UI definition script portion, and imports the UI definition JS in UMD format.
- [debug/](./scenarios/debug/) — Debug utilities and a small server (frame collector) used for testing and troubleshooting.

### Official Online Demo

- [**Official Online Demo**](https://demo.dynamsoft.com/barcode-reader-js): Try the Dynamsoft Barcode Reader JavaScript Edition demo (written in Vue) and see how it works in different modes!