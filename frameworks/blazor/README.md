# Barcode reading in Blazor

This .NET 10 Blazor Web App uses Interactive WebAssembly pages for camera scanning and image decoding. The barcode reader itself is the JavaScript SDK, called from Razor via JS interop.

## Run the sample

With the .NET 10 SDK installed, run the web host from this directory:

```sh
dotnet run --project blazor/blazor.csproj
```

Open `http://localhost:5141` and choose **Decode Video** or **Decode Image**. Allow camera access when using video.

## Integration highlights

- The host's [App.razor](./blazor/Components/App.razor) loads the SDK from jsDelivr and initializes the license. The separate `blazor.Client` project contains the [video](./blazor.Client/Pages/DecodeVideo.razor) and [image](./blazor.Client/Pages/DecodeImage.razor) pages, both using `@rendermode InteractiveWebAssembly`.
- The Razor pages use `IJSRuntime` to call [decodeVideo.js](./blazor/wwwroot/decodeVideo.js) and [decodeImage.js](./blazor/wwwroot/decodeImage.js). The JavaScript handles camera and file input; frame and image data do not have to cross the interop boundary.
- The pages implement `IAsyncDisposable` to clean up on navigation and check `RendererInfo.IsInteractive` before invoking JavaScript from disposal, since prerendered components cannot use JS interop.

See the [shared camera and license notes](../README.md).
