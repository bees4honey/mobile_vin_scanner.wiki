#Introduction

This article describes Phonegap plugin for both iOS and Android platforms.

### Supported devices

**Android:**

The native library requires the devices with the following capabilities:

1. Device camera supports autofocus.
2. Device can capture video with at least 320x480 resolution.

**iOS:**

iOS version of Scanner library supports the following devices:

* iPhone 3GS+;
* iPad 3+ (iPad 2 is supported, but scanning quality is very low due to bad hardware camera);
* iPad Mini;
* iPod Touch 3rd+ generation.


### Supported OS versions

Our Phonegap plugin supports the following platform versions:
* **Android:** 2.2+
* **iOS:** 5.0+

### Trial mode

Trial (demo) mode is supported by SDK. When there is no license key added to project, SDK will function in trial mode. Trial mode is fully-functional and works the same as is production mode. Demo version is intended for developers to verify that VIN Scanner SDK works well in theirs apps. The VIN Scanner library is functional in the trial mode but amount of scans is limited. 

# SDK Usage

## Adding SDK to project

Installation instructions:

1. Generate your project using "phonegap create" command
2. Add a plugin to your project using the following command:
`phonegap plugin add https://github.com/bees4honey/mobile_vin_scanner#:/phonegap_vin_scanner_plugin`

## Scanning VIN barcodes

You can find usage example in phonegap_vin_scanner_plugin/index.html file in our [VIN Scanner library repository](https://github.com/bees4honey/mobile_vin_scanner).