# ✅ Pick One to Fill

A compact demo that helps pick the correct item from several candidates by scanning barcodes. The sample uses the Dynamsoft Barcode Reader bundle to decode barcodes from the camera and fills the value into the form field that you selected.

## Included files

- `index.html` — main demo page.  
- `index.css` — styles for the demo.  
- [`form-codes.png`](../../assets/materials/form-codes.png) — sample product label for the demo, in the `assets/materials/` folder of the repository.

## ✨ Features

- Field-specific camera activation: Open the camera individually for different fields.
- Manual control of when to start decoding: Start decoding manually after aiming at the target to reduce the risk of misreads and missed barcodes.
- Auto-fill with the scan result: Automatically populates input fields with scanned barcode values.

## 🔄 Sample Usage Flow

1. Click the "Open Camera" button to activate the camera.
2. Aim at the target barcode on the [sample label](../../assets/materials/form-codes.png).
3. Click the "Decode to Auto-Fill" button to start barcode recognition.
4. The value of the first detected barcode is automatically filled into the corresponding field, and the camera closes. If several barcodes are in view, move closer so that only the target barcode is visible.

## Quick start

Opening HTML files directly may not work as expected. Instead, run a local development server. Here's a quick method using [Visual Studio Code](https://code.visualstudio.com/):

1. Install the [Five Server extension](https://marketplace.visualstudio.com/items?itemName=yandeu.five-server) from the VS Code Marketplace.

2. Right-click on `index.html` and select "Open with Five Server".

## 📌 Notes

- This usage is especially suitable for scenarios with densely packed barcodes, where secondary confirmation or manual selection is highly needed.
- You can find the sample reference image at [`assets/materials/form-codes.png`](../../assets/materials/form-codes.png).