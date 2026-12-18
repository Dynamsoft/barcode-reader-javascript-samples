# ✅ Pick One to Fill

A camera scanning demo that fills the SN, MAC, and EID fields one barcode at a time using the Dynamsoft Barcode Reader bundle. Product Name shows the placeholder **Sample Product** until entered manually.

## Included files

- `index.html` — main demo page.  
- `index.css` — styles for the demo.  

## 🔄 Sample Usage Flow

1. The highlighted outline shows the selected field. SN is selected by default; select any of the three barcode fields to scan it first.
2. Press the central Play button to start decoding with `ReadSingleBarcode`. The target field is highlighted in green while scanning. Line up the center crosshair with the intended barcode.
3. A progress ring appears when the decoded barcode covers the crosshair. Hold the same barcode there for one second to confirm it. The ring resets if the target is lost or changes.
4. The confirmed result fills the selected field and marks it **Scanned**. Decoding and preview pause, and the barcode drawing is cleared. The preview stays in place while the form scrolls as needed to show the result. The selection moves to the next unscanned field; press Play when you are ready to scan it.
5. To replace a scan, select a **Scanned** field and click **Scan again** to resume the camera and start decoding immediately. Fields without a scan have a blank status.

## Quick start

Opening HTML files directly may not work as expected. Instead, run a local development server. Here's a quick method using [Visual Studio Code](https://code.visualstudio.com/):

1. Install the [Five Server extension](https://marketplace.visualstudio.com/items?itemName=yandeu.five-server) from the VS Code Marketplace.

2. Right-click on `index.html` and select "Open with Five Server".
