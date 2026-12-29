<p align="center">
  <img src="app/src/main/ic_launcher-playstore.png" width="112" alt="ShareLock app icon">
</p>

<h1 align="center">ShareLock — AnyFileShare</h1>

<p align="center">
  Local-network file sharing for Android, with browser-based transfers to other Wi-Fi-capable devices.
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-8-007396">
  <img alt="Android minimum API" src="https://img.shields.io/badge/Android-min%20API%2016-3DDC84">
  <img alt="Target SDK" src="https://img.shields.io/badge/Target%20SDK-31-3DDC84">
  <img alt="Version" src="https://img.shields.io/badge/Version-1.6-blue">
</p>

## Overview

ShareLock is a native Android file-transfer application that connects devices over an existing Wi-Fi network or a hotspot. It supports direct device-to-device sharing and includes an embedded HTTP server so that a computer, tablet or other device can exchange files with the Android host using a web browser.

The local transfer path does not require a cloud file-storage intermediary. The application combines Android's file-selection and sharing interfaces, socket-based transfer services, device discovery, local SQLite persistence and a lightweight web interface.

## Features

| Capability | Description |
| --- | --- |
| Multi-file sharing | Select documents, folders, images, music, videos and installed application APKs. |
| Android share integration | Send files or text from compatible apps using Android's share sheet. |
| Device discovery | Find devices on the local network using network scanning and Android Network Service Discovery (DNS-SD). |
| Flexible connections | Connect using an existing Wi-Fi network, hotspot, QR code or manually entered IP address. |
| Transfer management | Organize files into transfer groups, track progress and retry interrupted transfers. |
| Browser sharing | Expose selected transfer groups over a local HTTP server; download individual files or ZIP bundles and upload files from a browser. |
| Text sharing | Send text and manage shared text using the built-in text editor. |
| Device management | Manage recognized devices, connection permissions and trusted-device settings. |
| Background operations | Run communication and transfer tasks through Android services with notifications. |

## Architecture

```mermaid
flowchart TD
    A[Android UI: activities and fragments] --> B[File selection and transfer groups]
    B --> C[CommunicationService]
    A --> D[Connection manager]
    D --> E[Network discovery / QR / Wi-Fi]
    E --> C
    C --> F[CoolSocket / CoolTransfer]
    F <-->|Local network| G[Another ShareLock device]
    C --> H[Embedded NanoHTTPD server]
    H <-->|HTTP| I[Browser on another device]
    B --> J[(Local SQLite database)]
    C <--> J
    C --> K[Notifications and transfer progress]
```

Two transfer paths are implemented:

- **Native transfer:** ShareLock uses CoolSocket for communication and CoolTransfer for streaming file content. Transfer state is stored locally, and the transfer logic can skip previously received bytes when retrying interrupted files.
- **Web Share:** NanoHTTPD serves bundled HTML assets and handles HTTP uploads and downloads. Only transfer groups explicitly marked for web sharing are available through the group download flow. A receiving device does not need the Android app to use this browser interface.

### Technology stack

| Layer | Technology |
| --- | --- |
| Android application | Java 8, XML layouts, AndroidX, Material Components |
| Networking | CoolSocket / CoolTransfer, Android Wi-Fi APIs, NSD |
| Browser transfer | NanoHTTPD 2.3.1, HTML, CSS and JavaScript |
| Local persistence | SQLite, Genonbeta database library |
| QR/barcode scanning | ZXing |
| Images and previews | Glide |
| Notifications | Android notifications; OneSignal dependency configured in the project |
| Build system | Gradle, Android Gradle Plugin 4.0.0 |

## Getting started

### Prerequisites

- Android Studio with the Android SDK installed.
- Android SDK Platform 31 and the configured Build Tools 29.0.2.
- A compatible JDK and Gradle/Android Gradle Plugin combination.
- An Android device for installation and local-network testing; a second device or computer for transfer testing.

The checked-in project targets Android API 31, declares a minimum API of 16 and uses Java 8 language compatibility. These are historical build settings, not a guarantee of compatibility with every Android version.

### Build and install

1. Clone the repository:

   ```bash
   git clone https://github.com/KritarthTripathi/AnyFileShare-App.git
   cd AnyFileShare-App
   ```

2. Open the project root in Android Studio and configure the Android SDK location for your machine. Replace the machine-specific value in `local.properties` if necessary.
3. Sync the Gradle project and select the `app` module.
4. Build and run the debug variant on an Android device, or try the checked-in wrapper:

   ```bash
   bash ./gradlew :app:assembleDebug
   ```

   On Windows, use `gradlew.bat :app:assembleDebug`.

5. If the build succeeds, the debug APK is normally generated at `app/build/outputs/apk/debug/app-debug.apk`.

> **Legacy build note:** The repository uses Android Gradle Plugin 4.0.0, a Gradle 7.2 wrapper and older dependencies from repositories including JCenter. A clean build may require aligning the wrapper and plugin versions, selecting a compatible JDK, and updating dependency repositories. The existing configuration has not been modernized or verified by this documentation update. For your own distribution, review and replace project-specific notification/service configuration as appropriate.

## How to use

### Android to Android

1. Install and open ShareLock on both Android devices.
2. Connect them to the same Wi-Fi network or use a supported hotspot.
3. Select **Send** on the sending device, choose the files and select a receiving device.
4. Use the device list, QR connection or manual connection option as appropriate; accept the connection on the receiving device when prompted.
5. Monitor progress in the transfer view. For interrupted incoming files, use the available retry option.

### Android to a browser

1. Connect the Android host and the other device to the same trusted network.
2. Open **Share via browser** in ShareLock and enable Web Share.
3. Mark the desired transfer group for web sharing.
4. On the other device, open the HTTP address displayed by the app (the configured default Web Share port is **58732**).
5. Download the selected files or their ZIP bundle, or use the browser upload form to send a file to the Android host.
6. Disable Web Share when finished.

## Project structure

```text
AnyFileShare-App/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/webshare/          # Embedded browser interface
│       ├── java/com/kts/sharelock/
│       │   ├── activity/             # Screens and user workflows
│       │   ├── adapter/              # File, device and transfer lists
│       │   ├── base/                 # Application configuration
│       │   ├── db/                   # Local database access
│       │   ├── dialog/               # Connection and file dialogs
│       │   ├── fragment/             # Reusable UI and discovery screens
│       │   ├── model/                # Device and transfer entities
│       │   ├── receiver/             # Android broadcast receivers
│       │   ├── service/              # Communication, workers and HTTP server
│       │   └── util/                 # Network, file and transfer utilities
│       └── res/                     # XML layouts, strings and graphics
├── gradle/wrapper/
├── build.gradle
└── settings.gradle
```

Key implementation files: [CommunicationService](app/src/main/java/com/kts/sharelock/service/CommunicationService.java), [WebShareServer](app/src/main/java/com/kts/sharelock/service/WebShareServer.java), [AccessDatabase](app/src/main/java/com/kts/sharelock/db/AccessDatabase.java) and [NsdDiscovery](app/src/main/java/com/kts/sharelock/util/NsdDiscovery.java).

## Security and compatibility notes

- Use Web Share and native transfers only on networks and with devices you trust. The browser server uses HTTP; it should not be exposed to the public internet. No end-to-end encryption guarantee is established by this repository.
- Review Android permissions for storage, Wi-Fi, location and related device capabilities before installing. Hotspot and storage behavior varies by Android version.
- The app has trusted-device settings; enable them only for devices you recognize.
- External services such as OneSignal may require internet access even though file payload transfers can use the local network.

## Project status and contributions

This repository preserves a legacy Android implementation (version 1.6). No automated test source tree is present in the inspected branch, although JUnit is declared as a dependency. A useful next step is to modernize the build, review permissions and local HTTP security, and validate transfers on supported Android versions.

Issues and pull requests are welcome for reproducible bugs, compatibility fixes and documentation improvements. Include the Android version, device/network setup and steps to reproduce.

## Credits and licensing

The repository is maintained by [Kritarth Tripathi](https://github.com/KritarthTripathi). The implementation uses third-party components including Genonbeta's Android libraries and CoolSocket, NanoHTTPD, ZXing, AndroidX and Glide. Their respective license terms apply. No standalone repository-level license file was found in the inspected source; do not assume unrestricted redistribution rights.
