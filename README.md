<div align="center">

<img src="https://github.com/user-attachments/assets/68c41b0f-2298-420b-b847-31165faaa502" alt="QazSmartVision.ai" width="480">

# Face SDK — Android & iOS

**Face detection, passive liveness and face recognition for Android and iOS.**<br>
**Face SDK Pro** adds face attribute analysis. Everything runs on the device, with no network connection.

![Android 6.0+](https://img.shields.io/badge/Android-6.0%2B%20(API%2023)-3DDC84?logo=android&logoColor=white)
![iOS 16+](https://img.shields.io/badge/iOS-16%2B-000000?logo=apple&logoColor=white)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a-blue)
![On-device](https://img.shields.io/badge/runs-100%25%20on--device-success)

[SDK highlights](#sdk-highlights) · [What's here](#whats-here) · [SDK editions](#sdk-editions) · [Requirements](#requirements) · [Android](#get-started-on-android) · [iOS](#get-started-on-ios) · [Other platforms](#get-started-on-other-platforms) · [Sample apps](#sample-apps) · [Licenses](#licenses)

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

## Get started on other platforms

The Flutter, React Native, Ionic-Cordova and .NET MAUI samples each wrap the same native SDK in
their own plugin or binding. Each one has its own install steps, in its repository's README:

- [Flutter](https://github.com/QazSmartVision-AI/FaceDemo-Flutter#readme)
- [React Native](https://github.com/QazSmartVision-AI/FaceDemo-React-Native#readme)
- [Ionic and Cordova](https://github.com/QazSmartVision-AI/FaceDemo-Ionic-Cordova#readme)
- [.NET MAUI](https://github.com/QazSmartVision-AI/FaceDemo-MAUI#readme)

## Sample apps

| Sample repo | Platform | Where it lives |
| --- | --- | --- |
| [FaceDemo-Android](https://github.com/QazSmartVision-AI/FaceDemo-Android) | Android (Kotlin) | Submodule in this repo |
| [FaceDemo-React-Native](https://github.com/QazSmartVision-AI/FaceDemo-React-Native) | React Native (TypeScript) | Submodule in this repo |
| [FaceDemo-iOS](https://github.com/QazSmartVision-AI/FaceDemo-iOS) | iOS (SwiftUI) | Separate repository |
| [FaceDemo-Flutter](https://github.com/QazSmartVision-AI/FaceDemo-Flutter) | Flutter (Dart) | Separate repository |
| [FaceDemo-Ionic-Cordova](https://github.com/QazSmartVision-AI/FaceDemo-Ionic-Cordova) | Ionic and Cordova (Angular and TypeScript) | Separate repository |
| [FaceDemo-MAUI](https://github.com/QazSmartVision-AI/FaceDemo-MAUI) | .NET MAUI (C#) | Separate repository |

Clone with submodules to get the Android and React Native samples:

```sh
git clone --recurse-submodules https://github.com/QazSmartVision-AI/FaceSDK-Mobile.git
```

If you already cloned without them, run `git submodule update --init`. The iOS, Flutter,
Ionic-Cordova and .NET MAUI samples are in their own repositories, linked in [What's here](#whats-here).

The Android (Kotlin) and iOS (SwiftUI) samples each contain the same two sample apps, in a
Basic and a Pro version:

- **Quickstart:** walks through the SDK calls for 1:1 verification and 1:N identification.
  Start here to learn the API.
- **Face Demo:** a product-style app for enrolling faces and identifying people from photos or
  the live camera. The live camera can stop as soon as an enrolled person is recognized and
  show the camera face next to the enrolled photo.

Build steps are in each sample repository's README.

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
[info@qazsmartvision.com](mailto:info@qazsmartvision.com) with your company, the platforms and
edition you need, and your application IDs or bundle identifiers. Our team issues the license after
payment, and it appears in your License history.

### Licenses in the samples

Each sample app ships a development license for its own identifier, valid through December 31,
2027. Each sample's README explains where its license lives. To use your own license, replace the
entry for your app in that file, then rebuild. Your license keys are private to your company, so
keep your copy out of public source control.
