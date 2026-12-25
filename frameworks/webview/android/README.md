# Camera barcode scanning in Android WebView

This Android sample runs the JavaScript SDK in a WebView hosted by a Kotlin activity. The packaged page starts camera decoding with the `ReadSingleBarcode` template.

## Run the sample

Open this directory in Android Studio and sync the Gradle project. The project uses the Gradle 7.5 wrapper and Android SDK Platform 33. Gradle 7.5 runs on Java 18 or earlier, and the Android Gradle plugin 7.4 needs Java 11 or later. If your Android Studio uses a newer JDK, select JDK 17 as the Gradle JDK in the Gradle settings. Run the `app` configuration on a camera-equipped Android device and allow camera access when prompted.

## Integration highlights

- [MainActivity.kt](./app/src/main/java/com/dynamsoft/dbrjswebview/MainActivity.kt) uses `WebViewAssetLoader` to serve the bundled [decodeBarcodeInVideo.html](./app/src/main/assets/decodeBarcodeInVideo.html) from `https://appassets.androidplatform.net` rather than `file://`. The page loads the SDK from jsDelivr and initializes the license.
- The [manifest](./app/src/main/AndroidManifest.xml) declares `CAMERA`. The activity handles the WebView's `RESOURCE_VIDEO_CAPTURE` request and grants that resource only after Android camera permission is granted; the manifest declaration alone is not enough. The handler does not check the origin of the request. In an app that can navigate elsewhere, limit such grants to trusted content.

See the [shared license notes](../../README.md) and the [iOS WebView sample](../ios/README.md).
