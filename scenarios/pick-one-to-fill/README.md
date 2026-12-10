# ✅ Pick One to Fill

A camera scanning demo that fills the SN, MAC, and EID fields one barcode at a time using the Dynamsoft Barcode Reader bundle. Product Name shows the placeholder **Sample Product** until entered manually.

## Included files

- `index.html` — main demo page.  
- `index.css` — styles for the demo.  

## 🔄 Sample Usage Flow

1. The highlighted outline shows the selected field. SN is selected by default; select any of the three barcode fields to scan it first.
2. Press the central Play button to start the camera and decoding, then line up the center crosshair with the intended barcode. Decoding is limited to the central 40% of the video width and 30% of its height; no scan-region mask is shown.
3. A progress ring appears when exactly one decoded barcode covers the crosshair. Hold the same barcode there for one second to confirm it. The ring resets if the target is lost, changes, or overlaps another decoded barcode at the crosshair.
4. The confirmed result fills the selected field and marks it **Scanned**. The preview and decoding pause, and the outline moves to the next unscanned field. Press Play again when you are ready to scan that field.
5. To replace a scan, select a **Scanned** field and click **Scan again** to resume the camera and start decoding immediately. Fields without a scan have a blank status.

## Quick start

Opening HTML files directly may not work as expected. Instead, run a local development server. Here's a quick method using [Visual Studio Code](https://code.visualstudio.com/):

1. Install the [Five Server extension](https://marketplace.visualstudio.com/items?itemName=yandeu.five-server) from the VS Code Marketplace.

2. Right-click on `index.html` and select "Open with Five Server".
