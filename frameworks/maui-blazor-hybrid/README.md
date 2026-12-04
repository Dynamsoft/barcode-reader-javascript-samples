# Barcode reading in .NET MAUI Blazor Hybrid

Unlike the [browser-hosted Blazor sample](../blazor/README.md), this .NET 10 MAUI app runs Razor components natively and executes the JavaScript SDK inside a `BlazorWebView`. It supports camera scanning and image file decoding.

## Run the sample

Install the .NET 10 SDK, the .NET MAUI workload, and the platform tools for your target device. Open [dnet_maui_blazor_hybrid.csproj](./dnet_maui_blazor_hybrid.csproj) in a MAUI-capable IDE and Run/Debug on your chosen target. Use a device with a camera to test video decoding.

## Integration highlights

- [wwwroot/index.html](./wwwroot/index.html) loads the SDK from jsDelivr and initializes the license. The Razor [video](./Components/Pages/DecodeVideo.razor) and [image](./Components/Pages/DecodeImage.razor) pages call [decodeVideo.js](./wwwroot/decodeVideo.js) and [decodeImage.js](./wwwroot/decodeImage.js) through `IJSRuntime`.
- The video page checks native camera permission before calling JavaScript. On Android, the [manifest](./Platforms/Android/AndroidManifest.xml) declares `CAMERA`, and [MainPage.xaml.cs](./MainPage.xaml.cs) wires up a [WebChromeClient](./Platforms/Android/PermissionManagingBlazorWebChromeClient.cs) to handle WebView permission requests separately.
- The [iOS](./Platforms/iOS/Info.plist) and [Mac Catalyst](./Platforms/MacCatalyst/Info.plist) property lists provide `NSCameraUsageDescription`. [MauiProgram.cs](./MauiProgram.cs) adds the WebView camera permission delegate on both platforms. Keep automatic WebView grants scoped to trusted content in your own app.

See the [shared license notes](../README.md).
