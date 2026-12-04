# Camera barcode scanning in Capacitor

This sample runs a TypeScript barcode scanner inside the Android and iOS Capacitor WebViews. It starts continuous scanning and displays the first barcode from each result callback in an alert; it does not stop after the first detection.

## Run the sample

Use Node.js 24 LTS and the native tools for your target platform: Android Studio for Android, or Xcode and CocoaPods on macOS for iOS. From this directory:

```sh
npm install
npm run build
npx cap sync
```

Open the target project with `npx cap open android` or `npx cap open ios` and run on a camera-equipped device. Rebuild and sync after changing the web code.

## Integration highlights

- [rollup.config.mjs](./rollup.config.mjs) builds the web app into `dist/`, which [capacitor.config.json](./capacitor.config.json) uses as `webDir`. [index.ts](./index.ts) runs the JavaScript SDK inside the WebView and loads engine resources from jsDelivr, not through a native barcode plugin.
- Android declares `CAMERA` in [AndroidManifest.xml](./android/app/src/main/AndroidManifest.xml). iOS supplies `NSCameraUsageDescription` in [Info.plist](./ios/App/App/Info.plist). Allow camera access on the device when prompted.

See the [shared license notes](../README.md).
