# Debug Sample

This sample is designed to:

1. Print detailed logs in the browser console to better assist in troubleshooting. On your mobile browser, you can click the tool icon to open the console (provided by eruda.js).
2. Check if your device and browser are compatible with the camera and to what extent.
3. Collect video frames for analysis. (Require to host the sample locally)

You can directly debug 1 and 2 in this link: [https://demo.dynamsoft.com/Samples/DBR/JS/scenarios/debug/public/index.html](https://demo.dynamsoft.com/Samples/DBR/JS/scenarios/debug/public/index.html)

Item 3 we will introduce in detail.

## Collect the video frames for analysis

Barcode reading is a one-time job, the application either succeeds or fails to read the barcode(s). For the failed scenario, it's possible to make them successful by adjusting the settings provided by the Dynamsoft Capture Vision Router JavaScript SDK. However, adjusting the settings could be a bit overwhelming. Therefore, Dynamsoft offers the debug sample that enables customers to capture and save runtime video frames for sending to the Dynamsoft team. With the original images, the team can test and optimize settings for customers.

The following shows how to host the sample and collect frames.

### Download the sample

The sample can be downloaded from

<a target="_blank" href="https://github.com/Dynamsoft/barcode-reader-javascript-samples/tree/main/scenarios/debug" alt="Debug Sample on GitHub">Debug Sample on GitHub</a>

Note that the entire folder is required. To download only the files in this folder, try using "https://downgit.github.io/#/home".

### Set up a local server

Since the video is usually playing on mobile devices, having these frames uploaded to a self-hosted local server is most convenient, therefore, we first need to set up a local server.

We make use of the web server that comes with [Express](https://expressjs.com/).

* Install dependencies

Run the following script to install all dependencies.

`npm install`

* Create a self-signed certificate

Recent versions of Node.js reject the 1024-bit key in the folder "pem" with the error `ERR_SSL_EE_KEY_TOO_SMALL`. That key is also public. Replace the key and the certificate with your own before you start the server:

`openssl req -x509 -newkey rsa:2048 -nodes -days 365 -subj "/CN=localhost" -keyout pem/ryans-key.pem -out pem/ryans-cert.pem`

* Start the server

We defined the web server logic in the file "app.js", to start it, run the following script:

`node app.js`

Note that the server uses the self-signed certificate in the folder "pem" to enable SSL on the port 4443.

### Use the sample page

Once the server is up and running, open the page on the device that will do the barcode reading. The URL for the sample is "https://{your-local-ip}:4443/". For example, suppose your ip is 192.168.1.1, the site can be visited at [https://192.168.1.1:4443/](https://192.168.1.1:4443/).

> Note that the device should be in the same WiFi network as the server machine. 

You will see a warning due to self-signing. Please ignore it and proceed.

Select the "send image to" checkbox. Click the button "start capturing" and try to read barcodes. The frames will then be uploaded to the folder "debug\public\collect" as images (.png) on the server. When you have collected enough frames, please click "stop capturing", otherwise, new frames will continue to flood in.

> Any device in the same network can upload to this server and view the images in "collect". Stop the server when you finish.

Check the images to make sure that they correctly represent the actual usage scenario, then zip and send them to Dynamsoft for technical assistance.
