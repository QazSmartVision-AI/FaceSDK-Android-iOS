<div align="center">

<img src="https://github.com/user-attachments/assets/68c41b0f-2298-420b-b847-31165faaa502" alt="QazSmartVision.AI" width="480">

# Face SDK — Android & iOS

**Face detection, passive liveness and face recognition for Android and iOS.**<br>
**Face SDK Pro** adds face attribute analysis. Everything runs on the device, with no network connection.

![Android 6.0+](https://img.shields.io/badge/Android-6.0%2B%20(API%2023)-3DDC84?logo=android&logoColor=white)
![iOS 16+](https://img.shields.io/badge/iOS-16%2B-000000?logo=apple&logoColor=white)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a%20%7C%20x86%20%7C%20x86__64-blue)
![On-device](https://img.shields.io/badge/runs-100%25%20on--device-success)

[What's here](#whats-here) · [SDK editions](#sdk-editions) · [Requirements](#requirements) · [Android](#get-started-on-android) · [iOS](#get-started-on-ios) · [Sample apps](#sample-apps) · [Licenses](#licenses)

</div>

## Sample app screenshots

<p align="center">
  <a href="https://github.com/user-attachments/assets/b6e38496-fb37-43be-a431-814100a86ef7"><img src="https://github.com/user-attachments/assets/b6e38496-fb37-43be-a431-814100a86ef7" width="24%" 
  alt="Home"></a>
  <a href="https://github.com/user-attachments/assets/445e9266-2214-499d-ac1a-68bed3b86bbb"><img src="https://github.com/user-attachments/assets/445e9266-2214-499d-ac1a-68bed3b86bbb" width="24%" 
  alt="Enroll"></a>
  <a href="https://github.com/user-attachments/assets/7ea9efa7-92b3-4957-9e48-7dbd846261a6"><img src="https://github.com/user-attachments/assets/7ea9efa7-92b3-4957-9e48-7dbd846261a6" width="24%" alt="Identify"></a>
  <a href="https://github.com/user-attachments/assets/f9ca379a-3b99-404b-b3fc-d52dd58477cd"><img src="https://github.com/user-attachments/assets/f9ca379a-3b99-404b-b3fc-d52dd58477cd" width="24%" 
  alt="Quickstart"></a><br>
  <em>The sample app’s Home, Enroll, Identify, and Quickstart screens.</em>
</p>

## What's here

| Path | Contents |
| --- | --- |
| `qsvface-basic-release.aar` | Face SDK for Android |
| `qsvface-pro-release.aar` | Face SDK Pro for Android |
| `QSVFace.xcframework` | Face SDK for iOS |
| `QSVFacePro.xcframework` | Face SDK Pro for iOS |

## Related repositories

- [ALPR SDK for Android and iOS](https://github.com/QazSmartVision-AI/ALPR-SDK-Android-iOS): detects vehicles and plates, reads the plate text, and can add vehicle colour, make and model, body style and plate country. Everything runs on the device.
- [Face SDK for Windows and Linux](https://github.com/QazSmartVision-AI/FaceSDK-Windows-Linux): on-device face recognition, liveness detection, deepfake detection and face analysis for desktop.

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
- An Android 6.0 (API 23) or later device or emulator image. The AARs include `arm64-v8a`,
  `armeabi-v7a`, `x86` and `x86_64` libraries, so they run on ARM devices and on x86 or x86_64
  emulator images.

**iOS**

- Xcode 15 or later
- An iPhone or iPad with iOS 16 or later, or the iOS Simulator on an Apple silicon Mac. The
  frameworks include a device slice (arm64) and an arm64 simulator slice.

## Get started on Android

1. Copy the AAR for your edition into your app, for example into `libs/`, and add it as a
   dependency. The AAR needs no other libraries, and you can call it from Kotlin or Java. The
   SDK runs on ARM devices only, so limit your app to the ARM ABIs:

   ```groovy
   android {
       defaultConfig {
           minSdk 23
           ndk { abiFilters 'arm64-v8a', 'armeabi-v7a', 'x86_64', 'x86' }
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

   For camera frames, wrap the `YUV_420_888` planes from CameraX in a `YuvFrame` and call
   `analyzeYuv420`. It detects each face, checks liveness and extracts a template, with no bitmap
   conversion in your code:

   ```kotlin
   val frame = YuvFrame(width, height, y, yRowStride, u, uRowStride, uPixelStride, v, vRowStride, vPixelStride)
   val results = qsv.analyzeYuv420(frame, rotation, mirror)   // rotation in degrees, mirror for the front camera
   results.firstOrNull()?.let { r -> r.face; r.liveness.score; r.template }
   ```

   The SDK returns scores, and your app chooses the thresholds. The values above are the ones
   the sample apps use.

The [FaceDemo-Android README](https://github.com/QazSmartVision-AI/FaceDemo-Android#readme)
covers the rest of the API, including face attributes, storing templates and the license errors.

## Get started on iOS

1. Drag `QSVFace.xcframework` (or `QSVFacePro.xcframework`) from this folder into your app
   target, and choose **Embed & Sign**. It needs no other libraries.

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

The Flutter, React Native, Ionic-Cordova and .NET MAUI samples each wrap the same native SDK in
their own plugin or binding. Each sample's README has its install or build steps.

| Sample repo | Platform |
| --- | --- |
| [FaceDemo-Android](https://github.com/QazSmartVision-AI/FaceDemo-Android) | Android (Kotlin) |
| [FaceDemo-React-Native](https://github.com/QazSmartVision-AI/FaceDemo-React-Native) | React Native (TypeScript) |
| [FaceDemo-iOS](https://github.com/QazSmartVision-AI/FaceDemo-iOS) | iOS (SwiftUI) |
| [FaceDemo-Flutter](https://github.com/QazSmartVision-AI/FaceDemo-Flutter) | Flutter (Dart) |
| [FaceDemo-Ionic-Cordova](https://github.com/QazSmartVision-AI/FaceDemo-Ionic-Cordova) | Ionic and Cordova (Angular and TypeScript) |
| [FaceDemo-MAUI](https://github.com/QazSmartVision-AI/FaceDemo-MAUI) | .NET MAUI (C#) |

All six sample repositories are submodules of this repo. Clone with submodules to get all of them:

```sh
git clone --recurse-submodules https://github.com/QazSmartVision-AI/FaceSDK-Android-iOS.git
```

If you already cloned without them, run `git submodule update --init`.

Each sample has a Basic and a Pro version of its app:

- **Face Demo:** a product-style app for enrolling faces and identifying people from photos or the live camera.
- **Quickstart:** a guide to the SDK calls for 1:1 verification and 1:N identification. In the Android and iOS samples it is included in the Face Demo app. The Flutter, React Native, Ionic-Cordova and .NET MAUI samples provide it as a separate app.

## Licenses

The SDK needs a license to run. Pass it to `QsvFace.create(context, license)` on Android or
`QsvFace(license:)` on iOS, as a string that starts with `QSVL1.`. Each license covers one SDK
edition (Face SDK or Face SDK Pro), one platform, and one or more application IDs (Android) or
bundle identifiers (iOS). The sample apps include development licenses so they run as soon as you
build them, but those licenses don't unlock your own app.

### Get a license

Licenses are per platform. If you ship on both Android and iOS, get one license for each.

**Free 30-day trial (self-service).** Sign up at [lic.qazsmartvision.com](https://lic.qazsmartvision.com/)
with your company name and work email. The sign-in code arrives by email. Then:

1. Choose **Face SDK** or **Face SDK Pro**, and **Android** or **iOS**.
2. Enter your application ID or bundle identifier, for example `com.yourcompany.yourapp`. You can
   enter several, one per line or separated by commas, or a prefix ending in `.*` to cover every
   ID under it.
3. Click **Generate trial license**. The key appears in a dialog. Copy it, and it stays under
   **License history**. Download the `.txt` file if you prefer.

Android application IDs use only letters, digits and underscores, and each part starts with a
letter, so a hyphen is rejected. iOS bundle identifiers use letters, digits, hyphens and dots, and
must not contain underscores. Use the IDs from your project's Android application ID and iOS
bundle identifier.

**Perpetual license (paid).** For a license with no expiry date, or for longer terms, email
[info@qazsmartvision.com](mailto:info@qazsmartvision.com) with your company, the platforms you need,
and your application IDs. Our team issues the license after payment.

### Licenses in the samples

Each sample app ships a development license for its own identifier, valid through December 31,
2027. Each sample's README explains where its license lives. To use your own license, replace the
entry for your app in that file, then rebuild.

## Support

Questions about the SDK, licenses or the samples: [info@qazsmartvision.com](mailto:info@qazsmartvision.com).
