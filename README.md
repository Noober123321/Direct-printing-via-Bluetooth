<div align="center">
  <img src="assets/banner.svg" width="100%" alt="Direct Printing via Bluetooth — Android, Kotlin and ESC/POS" />
  <br />
  <a href="https://kotlinlang.org/"><img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" /></a>
  <a href="https://developer.android.com/"><img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" /></a>
  <img src="https://img.shields.io/badge/Bluetooth-RFCOMM-3278C8?style=flat-square&logo=bluetooth&logoColor=white" alt="Bluetooth RFCOMM" />
  <img src="https://img.shields.io/badge/Protocol-ESC%2FPOS-0F9D89?style=flat-square" alt="ESC/POS" />
  <img src="https://img.shields.io/badge/Android-9%2B-566478?style=flat-square" alt="Android 9 or newer" />
  <p><b>A lightweight Android test application for direct thermal printing without the system print dialog.</b></p>
  <p><a href="#overview">Overview</a> · <a href="#features">Features</a> · <a href="#architecture">Architecture</a> · <a href="#getting-started">Getting Started</a> · <a href="#acknowledgements">Credits</a></p>
</div>

---

## Overview

**Direct Printing via Bluetooth (PrintTest)** is a standalone Kotlin application that demonstrates direct communication between an Android device and an ESC/POS-compatible thermal printer.

The project was developed during an international software development internship as a small proof of concept for device integration. It prepares printable data inside the application and transmits the resulting byte stream directly to a paired Bluetooth device, bypassing Android's system print dialog.

The included example uses an HTML receipt. A separate plain-text receipt routine is also available in the source code.

## Features

| Feature | Description |
| --- | --- |
| Direct Bluetooth communication | Sends raw printer commands over a Bluetooth Classic RFCOMM socket. |
| HTML printing | Renders HTML using an Android WebView and captures it as a bitmap with a fixed width of 384 px. |
| Plain-text receipts | Builds ASCII receipts with ESC/POS formatting, including alignment, bold text and line feeds. |
| Raster graphics | Converts bitmap pixels into packed monochrome bytes using the ESC/POS `GS v 0` command. |
| Paired-device selection | Prefers a bonded device classified as imaging; otherwise uses the first bonded device. |
| UUID selection | Prefers the Serial Port Profile (SPP) UUID, with a fallback based on the device's available UUIDs. |
| Background transmission | Sends data in 1,024-byte chunks with a 50 ms pause between chunks on a worker thread. |

## Architecture

<p align="center">
  <img src="assets/printing-workflow.svg" width="100%" alt="Printing workflow: MainActivity, PrintController, plain text or HTML bitmap, EscPosConverter, BluetoothController and thermal printer" />
  <br /><sub>Technical diagram based on the published Kotlin source code.</sub>
</p>

| Component | Responsibility |
| --- | --- |
| `MainActivity` | Loads the XML layout, provides the sample HTML and connects the print button to the controller. |
| `PrintController` | Builds text receipts, renders HTML and assembles printer-ready byte arrays. |
| `EscPosConverter` | Converts bitmap rows into the ESC/POS raster representation. |
| `BluetoothController` | Checks connection permissions, selects a bonded device, resolves its UUID and manages socket transmission. |
| `Receipt` / `ReceiptItem` | Data models for the text-based receipt example. |

### Printing modes

**HTML / raster printing** — `printHtmlContent()` is called by the existing **Print HTML** button. It loads HTML into a temporary WebView, waits for the page to finish loading, then captures the reported content height into a bitmap. The bitmap is encoded and sent to the printer.

**Plain-text printing** — `printSampleReceipt()` builds a sample receipt from structured item data and adds ESC/POS formatting commands. This method exists in `PrintController`, but is not connected to a separate button in the current interface. To try it, replace the button's HTML print call with `controller.printSampleReceipt()`.

## Raster encoding

<p align="center">
  <img src="assets/raster-encoding.svg" width="100%" alt="Illustrative conversion of eight bitmap pixels into one byte, followed by an ESC/POS raster header" />
  <br /><sub>Illustrative encoding example, not a photograph of printed output.</sub>
</p>

`EscPosConverter` evaluates each pixel's RGB channels against a threshold of 160. It packs eight pixels into one byte, most significant bit first, and prefixes the packed data with an eight-byte raster header containing the image dimensions (width in bytes, height in dots).

For the 384-pixel rendering width, each monochrome raster row contains 48 bytes. `PrintController` adds printer initialization, paper-feed and cut commands to the raster payload before transmission. Cutting depends on the connected printer's hardware and command support.

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Kotlin 2.0.21 |
| Platform | Android · minimum API 28 (Android 9), compile/target API 36 |
| Interface | Android Views · XML layout |
| Rendering | WebView · Bitmap · Canvas |
| Connectivity | Android Bluetooth API · RFCOMM · SPP |
| Printing | ESC/POS commands · monochrome raster graphics |
| Build | Gradle 8.13 · Android Gradle Plugin 8.11.1 |

The Gradle configuration enables Jetpack Compose, but the current print screen uses a traditional XML layout.

## Project structure

Key files in the repository (not an exhaustive listing):

```text
Direct-printing-via-Bluetooth/
├── PrintTest/
│   ├── app/
│   │   ├── build.gradle.kts
│   │   └── src/main/
│   │       ├── AndroidManifest.xml
│   │       ├── java/com/example/printtest/
│   │       │   ├── MainActivity.kt
│   │       │   ├── PrintController.kt
│   │       │   ├── BluetoothController.kt
│   │       │   └── EscPosConverter.kt
│   │       └── res/layout/activity_main.xml
│   ├── gradle/
│   └── settings.gradle.kts
├── PrintTest Project Documentation.pdf
└── README.md
```

[Original project documentation (PDF)](PrintTest%20Project%20Documentation.pdf)

## Getting started

### Requirements

- Android Studio with support for Android Gradle Plugin 8.11 and SDK 36.
- JDK 17 for Gradle (the Android Studio Gradle JDK can be used if compatible).
- A physical Android device running Android 9 or later.
- A Bluetooth Classic printer that accepts ESC/POS commands and supports the configured 384-dot raster width for HTML printing.

### Installation and printing

```bash
git clone https://github.com/Noober123321/Direct-printing-via-Bluetooth.git
cd Direct-printing-via-Bluetooth/PrintTest
```

1. Open the **PrintTest** directory in Android Studio and sync Gradle.
2. Install Android SDK Platform 36 if prompted and select a compatible Gradle JDK.
3. Switch on Bluetooth and pair the thermal printer in Android system settings.
4. Connect your Android device, enable USB debugging and run the `app` configuration from Android Studio.
5. On Android 12 and newer, ensure the app has the Nearby devices / Bluetooth connection permission before printing. The current source provides a permission-request helper, but the main activity does not invoke it. For local testing, grant the permission through the app settings if available, or through ADB after installing the app:

   ```bash
   adb shell pm grant com.example.printtest android.permission.BLUETOOTH_CONNECT
   ```

6. Open the app and tap **Print HTML** to send the built-in HTML receipt to the selected paired device.

> [!IMPORTANT]
> The printer selection is automatic, not a user-facing device picker. During testing, keep only the intended printer paired where practical; a device classified as imaging is preferred, but the fallback can select another bonded device.

### Troubleshooting

| Symptom | What to check |
| --- | --- |
| Printer not found | Bluetooth is enabled, the printer is paired and the connection permission is granted. |
| No connection / transfer fails | Check printer support for Bluetooth Classic RFCOMM and inspect Android Studio Logcat. |
| Blank or missing HTML output | Inspect WebView rendering and the reported `contentHeight`; the prototype uses a fixed layout and a timed capture after page load. |
| Cropped or distorted receipt | Check the printer's printable dot width and support for `GS v 0` raster graphics. |

The source uses the Android log tags `PrintController`, `BluetoothController` and `PRINT` to report rendering or communication issues.

## Project scope

This is an internship test application, rather than a production-ready printing library or a complete point-of-sale system. It demonstrates direct printing and a reusable separation between rendering, command encoding and transport. The HTML path uses a fixed-width WebView and a timed capture; arbitrary page layouts and printer models are not guaranteed to work. A physical printer and compatible Android device are required to validate the complete workflow.

## Acknowledgements

The bitmap-to-ESC/POS conversion and UUID-selection logic incorporate adaptations of the Java implementation from [DantSu/ESCPOS-ThermalPrinter-Android](https://github.com/DantSu/ESCPOS-ThermalPrinter-Android). The relevant code was translated to Kotlin and integrated into PrintTest.

The upstream library is distributed under the MIT license. Its copyright and license notice are preserved in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). This notice applies to the upstream material; it does not assign a license to the whole PrintTest project.

---

<p align="center"><sub>Direct Printing via Bluetooth · Android application · Device integration</sub></p>
