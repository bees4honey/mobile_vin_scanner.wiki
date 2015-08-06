#Introduction

In this article the VIN Scanner library for Android platform is described.

### Supported devices

The VIN scanner library supports the devices with autofocus camera and which can capture the video with at least 320x480 resolution.

### Supported OS versions

All Android versions starting with 2.2 are supported.

### Trial mode

You may use our library without license file in trial mode. The VIN Scanner library is functional in the trial mode but amount of scans is limited. 

# SDK Structure (explaining files)

The VIN Scanner SDK for Android contains the following parts:

1. The native libraries which implement scanner detection algorithms for all supported architectures. The native libraries are located in android/libs directories.
2. The B4HScanner.java class - java interface to native libraries. The B4HScanner class is located in "android_scanner_sdk/VinScanner-Android-Demo/src/com/bees4honey/vinscanner/" directory in our repository.
3. The license file scannerlicense.jet. The scanner is still functional without license in trial mode but the amount of scans is limited.
4. The wrapper files which show how to capture the video from device camera and pass data to the scanner in a proper way. You can find wrapper files in our demo application located in "android_scanner_sdk/VinScanner-Android-Demo"

Technically everything you need to use the scanner are native libraries and B4HScanner class. The wrapper files only provide a sample to show how to capture the image from camera and pass data to the scanner. Wrapper files also provide basic UI for Android application.

You may both use our wrapper and create your own wrapper implementation for Android scanner. **Caution:** although you may create your own wrapper implementation without autofocus we strongly recommend you to enable this feature for you wrapper. Otherwise the image quality may me not good enough for fast and quality scanning.

# SDK Usage

## Adding SDK to project

1. Copy native libraries to you project's path to the libs directory.
2. Add B4HScanner.java class to your project. B4HSCanner.java class should be located in com.bees4honey.vinscanner" directory in your project. **Caution:** the package of B4HScanner.java cannot be changed. If you change B4HScanner.java package it may cause the crash of your application.
3. Add wrapper Scanner.java activity from our VinScanner-Android-Demo. You should also copy all the files located in VinScanner-Android-Demo/res directory. You may create your own wrapper implementation of the wrapper activity.
4. Add scannerlicense.jet file to your project. The license file should be located in /res/raw directory.

## Using the SDK

### Using wrapper classes

If you use the wrapper Activity provided in our demo application then you can call the scanner using the following code:

```
Intent intent = new Intent(curContext, com.bees4honey.vinscanner.Scanner.class);
intent.putExtra(com.bees4honey.vinscanner.Scanner.SINGLE_SCAN, true);
startActivityForResult(intent, SCAN_CODE);
```

The Scanner activity will return the first detected VIN code. To retrieve the detected code you may use the following code:

```
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (requestCode == SCAN_CODE && resultCode == RESULT_OK) {
        String scannedVIN = data.getStringExtra(com.bees4honey.vinscanner.Scanner.SINGLE_SCAN);
        Log.d("VinScanner", "Scanned vin: " + scannedVIN);
    }
} 
```
### Using native library

If you prefer to use your own implementation of wrapper activity then you should call the `B4HScanner.parse(byte[] data, int width, int height, android.content.Context context)` method.

## Description of classes and interfaces

The API for all the key classes is described in our [javadoc documentation](http://bees4honey.github.io/mobile_vin_scanner/documentation_android/index.html) for Android platform.

### B4HScanner

The B4HScanner is a key class to get VIN Scanner functionality under Android platform. API of B4HScanner class is described in our [javadoc documentation](http://bees4honey.github.io/mobile_vin_scanner/documentation_android/index.html). It is not necessary to us B4HScanner directly. You may communicate with our classes over the wrapper Activity from our Android demo application in our repository.

### Scanner

The Scanner class is the wrapper activity which performs the following tasks:

1. Captures the image from camera in appropriate format.
2. Controls the camera autofocus.
3. Draws custom UI over the camera output.
4. Communicates with native scanner libraries and returns the scanned VIN codes to the calling activity via intent extras.

## Scanning VIN barcodes

To scan the VIN code you should call parse(byte[] data, int width, int height, Context context) method in B4HScanner class. The data byte array is the image captured from the device camera and stored the NV21 format. The width and height store the size of the captured image in pixels.

You can call parse method every time when the device camera got focus on image (autofocus should be supported by device's camera). Our VIN scanner is fast and reliable enough to scan the image and check if it contains the correct VIN code for several times per second without significant lags.