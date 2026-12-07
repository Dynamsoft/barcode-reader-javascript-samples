# Camera barcode scanning in iOS WKWebView

This Swift sample runs the JavaScript SDK inside a `WKWebView`. The packaged page starts camera decoding with the `ReadSingleBarcode` template.

## Run the sample

Open [dbrjswebview.xcodeproj](./dbrjswebview.xcodeproj/project.pbxproj) in Xcode on macOS, select a signing team if needed, and run on a physical iOS device with a camera. Allow camera access when prompted.

## Integration highlights

- [ViewController.swift](./dbrjswebview/ViewController.swift) enables inline media playback and loads [decodeBarcodeInVideo.html](./dbrjswebview/html/decodeBarcodeInVideo.html) from the app bundle with `loadFileURL`. The HTML loads the SDK from jsDelivr and initializes the license.
- [Info.plist](./dbrjswebview/Info.plist) supplies `NSCameraUsageDescription` for the system prompt. The controller also implements the `WKUIDelegate` media capture permission callback to grant the WebView request for the sample page. In an app that can navigate elsewhere, limit such grants to trusted content.

See the [shared license notes](../../README.md) and the [Android WebView sample](../android/README.md).
