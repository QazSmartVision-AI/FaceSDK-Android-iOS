<div align="center">

<img src="https://raw.githubusercontent.com/QazSmartVision-AI/FaceDemo-Android/3873f947be69381008c5ede9001c272928a2fc51/docs/qazsmartvision-logo.png" alt="QazSmartVision.ai" width="360">

# Face SDK — Mobile

**Face detection, passive liveness and face recognition for Android and iOS.**<br>
**Face SDK Pro** adds face attribute analysis. Everything runs on the device, with no network connection.

![Android 6.0+](https://img.shields.io/badge/Android-6.0%2B%20(API%2023)-3DDC84?logo=android&logoColor=white)
![iOS 16+](https://img.shields.io/badge/iOS-16%2B-000000?logo=apple&logoColor=white)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a-blue)
![On-device](https://img.shields.io/badge/runs-100%25%20on--device-success)

[SDK highlights](#sdk-highlights) · [What's here](#whats-here) · [SDK editions](#sdk-editions) · [Requirements](#requirements) · [Android](#get-started-on-android) · [iOS](#get-started-on-ios) · [Sample apps](#sample-apps) · [Licenses](#licenses)

</div>

## SDK highlights

- 🎯 **High accuracy.** Dedicated models for detection, landmarks, liveness and recognition.
  Passive liveness works from a single image, so users don't have to blink or turn their head,
  and it catches screen attacks, such as a face shown on an **iPhone screen**.
- ⚡ **Fast.** Models load once, in a few hundred milliseconds. After that, each call runs in
  real time on the phone, fast enough for the live camera.
- 📦 **Small footprint.** All of Face SDK's models together are less than **30 MB**. Face SDK Pro
  adds the face attribute models.
- 🔒 **Private and offline.** Images and face templates never leave the device. There's no
  server to run and no network connection to depend on.
- 🧩 **Easy to integrate.** One AAR on Android or one XCFramework on iOS, with no other
  dependencies. A small, thread-safe API that you call from Kotlin, Java or Swift.
- 📱 **Wide device support.** Android 6.0 (API 23) or later, on 64-bit and 32-bit ARM devices,
  and iOS 16 or later on iPhone and iPad.

## What's here

| Path | Contents |
| --- | --- |
| `qsvface-basic-release.aar` | Face SDK for Android |
| `qsvface-pro-release.aar` | Face SDK Pro for Android |
| `QSVFace.xcframework.zip` | Face SDK for iOS |
| `QSVFacePro.xcframework.zip` | Face SDK Pro for iOS |
| `FaceDemo-Android/` | Android sample apps, as a Git submodule of [FaceDemo-Android](https://github.com/QazSmartVision-AI/FaceDemo-Android) |
| `FaceDemo-iOS/` | [iOS (SwiftUI) sample apps](https://github.com/QazSmartVision-AI/FaceDemo-iOS#readme) |
| `FaceDemo-Flutter/` | [Flutter (Dart) sample apps](https://github.com/QazSmartVision-AI/FaceDemo-Flutter#readme) |
| `FaceDemo-Ionic-Cordova/` | [Ionic and Cordova (Angular and TypeScript) sample apps](https://github.com/QazSmartVision-AI/FaceDemo-Ionic-Cordova#readme) |
| `FaceDemo-MAUI/` | [.NET MAUI (C#) sample apps](https://github.com/QazSmartVision-AI/FaceDemo-MAUI#readme) |
| `FaceDemo-React-Native/` | [React Native (TypeScript) sample apps](https://github.com/QazSmartVision-AI/FaceDemo-React-Native#readme) |

## SDK editions

| | Face SDK | Face SDK Pro |
| --- | :---: | :---: |
| Face detection with bounding boxes | ✓ | ✓ |
| Face sharpness score (OFIQ, 0–100) | ✓ | ✓ |
| Passive liveness (anti-spoofing) score | ✓ | ✓ |
| Face templates, 1:1 verification and 1:N identification | ✓ | ✓ |
| Face attributes: head pose (yaw, pitch, roll), estimated age, gender, mask, glasses, eye state, facial expression | — | ✓ |
| Android library | `qsvface-basic-release.aar` | `qsvface-pro-release.aar` |
| iOS framework | `QSVFace.xcframework` | `QSVFacePro.xcframework` |

## Requirements

**Android**

- Android Studio with JDK 17 and Android SDK 34
- An Android 6.0 (API 23) or later device or emulator image with an **ARM** CPU
  (`arm64-v8a` or `armeabi-v7a`)

> [!NOTE]
> The SDK has no x86 libraries, so it can't run on standard x86_64 emulator images. Use a
> real device or an ARM emulator image. If you need x86 or x86_64 libraries,
> [contact us](#licenses) and we can provide them.

**iOS**

- Xcode 15 or later
- An iPhone or iPad with iOS 16 or later. The frameworks are built for devices (arm64) only,
  so they don't run in the iOS Simulator.

## Get started on Android

1. Copy the AAR for your edition into your app, for example into `libs/`, and add it as a
   dependency. The AAR needs no other libraries, and you can call it from Kotlin or Java. The
   SDK runs on ARM devices only, so limit your app to the ARM ABIs:

   ```groovy
   android {
       defaultConfig {
           minSdk 23
           ndk { abiFilters 'arm64-v8a', 'armeabi-v7a' }
       }
   }
   dependencies {
       implementation files('libs/qsvface-pro-release.aar')
   }
   ```

2. Create one `QsvFace`, reuse it, and call it off the main thread:

   ```kotlin
   val qsv = QsvFace.create(context, license)            // throws FaceException

   val face = qsv.detect(bitmap)[0]                      // largest face first
   val sharpness = face.sharpness                        // 0..100, higher is sharper
   val live = qsv.checkLiveness(bitmap, face).score >= 0.5f

   val template = qsv.extractTemplate(bitmap, face)
   val samePerson = FaceTemplate.verify(template, enrolledTemplate) >= 0.80f
   ```

   The SDK returns scores, and your app chooses the thresholds. The values above are the ones
   the sample apps use.

The [FaceDemo-Android README](https://github.com/QazSmartVision-AI/FaceDemo-Android#readme)
covers the rest of the API, including face attributes, storing templates and the license errors.

## Get started on iOS

1. Unzip `QSVFace.xcframework.zip` (or `QSVFacePro.xcframework.zip`), drag the
   `.xcframework` into your app target, and choose **Embed & Sign**. It needs no other
   libraries.

2. Create one `QsvFace`, reuse it, and call it off the main thread:

   ```swift
   import QSVFace                                        // or QSVFacePro

   let qsv = try QsvFace(license: license)               // throws FaceError

   let image = try FaceImage(uiImage)
   let face = try qsv.detect(image)[0]                   // largest face first
   let sharpness = face.sharpness                        // 0..100, higher is sharper
   let live = try qsv.checkLiveness(image, face: face).score >= 0.5

   let template = try qsv.extractTemplate(image, face: face)
   let samePerson = FaceTemplate.verify(template, enrolledTemplate) >= 0.80
   ```

The [FaceDemo-iOS README](https://github.com/QazSmartVision-AI/FaceDemo-iOS#readme) covers
building the samples and their licenses.

## Sample apps

Clone with submodules to download all six demo repositories.

```sh
git clone --recurse-submodules https://github.com/QazSmartVision-AI/FaceSDK-Mobile.git
```

If you already cloned without them, run `git submodule update --init`.

`FaceDemo-Android/` (Kotlin) and `FaceDemo-iOS/` (SwiftUI) each contain the same two sample
apps, in a Basic and a Pro version:

- **Quickstart:** walks through the SDK calls for 1:1 verification and 1:N identification.
  Start here to learn the API.
- **Face Demo:** a product-style app for enrolling faces and identifying people from photos or
  the live camera. The live camera can stop as soon as an enrolled person is recognized and
  show the camera face next to the enrolled photo.

For build instructions, follow the links in the [repository contents table](#whats-here).

## Licenses

The SDK needs a license to run. Pass it to `QsvFace.create(context, license)` on Android or
`QsvFace(license:)` on iOS, as a string that starts with `QSVL1.`. Each license covers one SDK
edition (Face SDK or Face SDK Pro), one platform, and your app's application ID (Android) or
bundle identifier (iOS). The sample apps include development licenses, so they run as soon as you
build them.

> [!IMPORTANT]
> **To get a license for your app, contact us.** Include your app's application ID or bundle
> identifier, the platform, and the edition you need (Face SDK or Face SDK Pro).
>
> - Email: [info@qazsmartvision.com](mailto:info@qazsmartvision.com)
> - WhatsApp: [+1 (840) 213-0884](https://wa.me/18402130884)
