# 🚗 Read a Vehicle Identification Number (VIN)

This focused demo decodes and parses VIN barcodes from live camera input. It shows how to extract structured VIN data and display results in a simple UI.

## Included files

- `index.html` — main demo page (camera + UI)
- [`vin-code.png`](../../assets/materials/vin-code.png) — example image with a VIN barcode, in the `assets/materials/` folder of the repository (or you can use your own test image)
- `read_vin.json` — JSON template used by the sample.
- `index.css` — styles for the demo.

## Features

- Decode VIN barcodes from the camera (common 1D/2D formats used for VIN encoding)
- Parse the VIN and show the fields, or the error if the parsing fails
- Simple UI for testing camera input and parsing rules

## How it works

- The demo initializes the barcode reader and captures live video frames from the camera.
- When a barcode is detected, the raw text is displayed and passed to the Code Parser with the `VIN` specification. The parsed fields are shown alongside the raw VIN.

## Quick start

Opening HTML files directly may not work as expected. Instead, run a local development server. Here's a quick method using [Visual Studio Code](https://code.visualstudio.com/):

1. Install the [Five Server extension](https://marketplace.visualstudio.com/items?itemName=yandeu.five-server) from the VS Code Marketplace.

2. Right-click on `index.html` and select "Open with Five Server".

## 💡 Tips

- Use a higher camera resolution for reliable decoding and parsing.
- If a barcode isn't found, move closer to the VIN region or increase the camera resolution.
- VIN validation: a VIN has 17 characters and does not contain I, O, or Q. The page does not check this itself. Add the check if your app needs it.

## Notes

- Serve via localhost or HTTPS to enable camera access.  
- Replace the included trial/demo license with a valid Dynamsoft license for extended evaluation.  
- See the repository root `README.md` for running instructions and API documentation.