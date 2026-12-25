# 🗂 Scan Common 2D Codes

A demo focused on decoding common 2D barcode formats (QR, DataMatrix, and PDF417) using the Dynamsoft Barcode Reader (JavaScript edition).

## Included files

- `index.html` — demo page (camera view).  
- `ReadCommon2D.json` — example decoder configuration for common 2D formats.  
- `index.css` — styles for the demo.  

## ✨ Features

- Prioritized decoding for frequent 2D symbologies  
- Demo configuration for 2D-specific tuning  
- Example JSON to tweak decoder behavior

## 🔧 How it works

- The scanner loads a 2D-focused configuration and decodes frames accordingly.  
- The demo displays the format and the text of each decoded result. You can adjust the decoder options in `ReadCommon2D.json`.

## Quick start

Opening HTML files directly may not work as expected. Instead, run a local development server. Here's a quick method using [Visual Studio Code](https://code.visualstudio.com/):

1. Install the [Five Server extension](https://marketplace.visualstudio.com/items?itemName=yandeu.five-server) from the VS Code Marketplace.

2. Right-click on `index.html` and select "Open with Five Server".

## 💡 Tips

- Increase camera resolution for dense 2D codes.  
- Limit enabled formats if you only need a subset to improve throughput.

## 📌 Notes

- Serve on localhost/HTTPS for camera access.  
- Replace the trial/demo license with a valid license for extended testing.