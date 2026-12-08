<div align="center">
  <img src="store/play_icon_512.png" width="150" alt="StealthText PRO icon">

  # StealthText PRO

  ### Hide secrets inside ordinary photos.

  *Offline-first steganography and encrypted secret sharing for Android*

  [![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
  [![Kotlin](https://img.shields.io/badge/Kotlin-1.9.24-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
  [![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/compose)
  [![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)](#license)

  [Download APK](https://github.com/CartonIQ/StealthText-PRO/releases/latest) · [Report a Bug](https://github.com/CartonIQ/StealthText-PRO/issues) · [Website](https://cartoniq.runs-at.dev)
</div>

---

## About

**StealthText PRO** is an Android privacy and steganography application created by **CartoniQ**. It can hide encrypted text, PDF or text files, and voice notes inside PNG photos while keeping the core workflow on your device.

The app combines **LSB pixel encoding**, **AES-256-GCM**, password-based key derivation, and several additional privacy tools in a polished Samurai Glass interface.

> [!IMPORTANT]
> StealthText is a privacy tool, not a guarantee of anonymity or forensic invisibility. Do not use it as the only protection for life-critical secrets. Always preserve an unmodified copy of the original image.

---

## Why StealthText

- **Hide data naturally** — embed secrets inside ordinary-looking photos
- **Keep control local** — hiding, revealing, vault, and audio tools work offline
- **Protect access** — PIN, biometric vault, decoy password, and duress PIN
- **Share safely** — send PNG files without automatic image recompression
- **Use flexibly** — hide text, documents, voice notes, or split secrets
- **Stay accessible** — 15-language interface with RTL support

---

## Features

### Hiding and revealing

| Feature | Description |
|---|---|
| **Text hiding** | Encrypt and embed text inside lossless PNG images |
| **File hiding** | Hide supported PDF and TXT files |
| **Voice notes** | Record a voice note and embed it directly in a cover image |
| **Invisible text** | Hide a short message inside visible text using invisible Unicode characters |
| **Smart hiding** | Select textured image regions for data placement |
| **Cover Scout** | Rank cover photos based on texture and estimated capacity |
| **Cover generator** | Create a film-grain PNG sized for the selected payload |
| **Storm Mode** | Experimental brightness-based hiding intended to survive JPEG compression |

### Security and privacy

| Feature | Description |
|---|---|
| **AES-256-GCM** | Payload encryption with authenticated encryption |
| **PBKDF2-HMAC-SHA256** | 256-bit key derivation with 200,000 rounds |
| **Randomized encoding** | Payload bytes are scattered using password-derived placement |
| **Four Gates** | Store up to four separate secrets behind four passwords |
| **Decoy password** | Display a harmless payload under a secondary password |
| **Private vault** | PIN or biometric access for local stored secrets |
| **Hanko signatures** | P-256 Android Keystore signatures for supported payloads |
| **Key files** | Optionally require an exact key file in addition to a password |
| **Burn after reading** | Remove the vault copy after an in-app reveal |
| **Duress PIN** | Wipes configured vault and temporary app data |
| **Dead-man switch** | Optional inactivity timer for clearing configured app data |
| **Screenshot protection** | Optional `FLAG_SECURE` protection |

### Secret sharing and tools

- **XOR split** — rebuild a secret using two matching image shares
- **Shamir Secret Sharing** — configure the share count and threshold
- **Clean Photo** — strip common metadata and create a cleaner JPEG or PNG copy
- **Quick Capture** — use the camera app to capture a cover photo
- **Password Forge** — generate pronounceable passwords with a rough strength estimate
- **Detectability estimate** — low, medium, or high visual-risk guidance after hiding
- **Direct sharing** — share files unchanged, share PNG images, or save to Downloads
- **Clipboard protection** — automatically clear copied secret text after the configured interval

---

## How It Works

1. **Prepare a payload** — StealthText packs the text or file and applies compression.
2. **Encrypt** — A random salt and nonce are used with PBKDF2-derived AES-256-GCM.
3. **Select a cover** — The app chooses or accepts a lossless PNG photo.
4. **Scatter and encode** — Password-derived placement is used across selected pixel bits.
5. **Reveal** — The password unlocks and authenticates the payload.

> JPEG compression, image editing, screenshots, resizing, and some social apps can damage hidden pixels. Send the resulting PNG as an unmodified file or document whenever it is important to preserve the payload.

---

## Languages

English · हिन्दी · اردو · العربية · বাংলা · Español · Français · Bahasa Indonesia · Türkçe · Português · Русский · فارسی · தமிழ் · తెలుగు · मराठी

---

## Screenshots

> Screenshot images can be added here once you capture a set from the app.

<div align="center">

| Home | Hide | Reveal | Vault |
|:---:|:---:|:---:|:---:|
| *Coming soon* | *Coming soon* | *Coming soon* | *Coming soon* |

</div>

---

## Requirements

- Android 10 or newer
- Minimum SDK: API 29
- Target SDK: API 35
- Current app version: **2.2.0**
- Voice notes require microphone access
- Biometric features require an enrolled and supported biometric method
- Internet access is used for advertising and consent services

The core hide/reveal workflow does not require an account or app server.

---

## Download

The newest signed APK is available on the [Releases page](https://github.com/CartonIQ/StealthText-PRO/releases/latest).

Android may show a **Play Protect / unknown app** warning for APKs installed outside Google Play. Verify the downloaded release and install only from a trusted source.

---

## Build From Source

### Prerequisites

- Android Studio or a compatible JDK 17 setup
- Android SDK 35
- Gradle 8.9
- An Android device or emulator running API 29+

### Debug build

```bash
git clone https://github.com/CartonIQ/StealthText-PRO.git
cd StealthText-PRO
./gradlew assembleDebug
```

The resulting APK is located at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

On a phone with Termux:

```bash
~/gradle-8.9/bin/gradle assembleDebug
```

### Signed release APK

```bash
keytool -genkeypair \
  -v \
  -keystore stealthtext.jks \
  -alias stealth \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000

export KS_FILE=$HOME/stealthtext.jks
export KS_PASS='your-keystore-password'
export KS_ALIAS=stealth

./gradlew assembleRelease
```

### Play Store bundle

```bash
./gradlew bundleRelease
```

The AAB is written beneath `app/build/outputs/bundle/release/`.

> [!CAUTION]
> Never commit your keystore or passwords to GitHub or include them in source code. Back up your signing key securely. Losing it may prevent future Play Store updates.

---

## Advertising and Privacy

StealthText contains Google AdMob and Google User Messaging Platform components. The core hiding and revealing features continue to work when ads or internet access are unavailable, but the app declares network permissions for consent and advertising services.

Before publishing or distributing the app, configure:

- Your real AdMob App ID
- Real banner and interstitial unit IDs
- Google Play Data Safety declarations
- Consent and regional privacy behavior
- Your published privacy policy
- Applicable app-store disclosures

Secret content created inside the app is not sent to an app server.

---

## Project Structure

```text
app/
  build.gradle.kts          Android app and dependencies
  src/main/
    AndroidManifest.xml     Permissions and app components
    java/com/cartoniq/
      stealthtext/
        MainActivity.kt     App entry point and navigation
        HideScreens.kt      Hide workflows
        RevealScreens.kt    Reveal workflows
        Stego.kt            Pixel and payload steganography
        Security.kt         Encryption helpers
        Storm.kt            JPEG-resistant experiment
        Hanko.kt            Keystore signatures
        Lang.kt / Lang2.kt  Translations
        Prefs.kt            Local preferences
        Share.kt            File sharing and downloads
        Ads.kt              Advertising and consent
    res/                    Icons and Android resources
store/
  play_icon_512.png         Play Store icon
```

---

## Known Limitations

- PNG is recommended for LSB payload preservation
- WhatsApp, Messenger, and similar services may recompress images
- Enlarging, cropping, filtering, or editing an encoded image may destroy hidden data
- Payload capacity depends on image dimensions and selected bit depth
- Photos above the app's memory safety threshold are rejected
- Smart hiding estimates and detectability scores are not forensic guarantees
- Invisible Unicode text can be altered or removed by some apps
- Storm Mode is an experimental format and should be tested on the target sharing workflow
- Lost key files cannot be replaced with a new copy
- Clock changes can affect inactivity-based protections
- The app is intended for lawful privacy use

---

## Technology

- **Kotlin** 1.9.24
- **Jetpack Compose** with Material 3
- **Android Gradle Plugin** 8.5.2
- **Gradle** 8.9
- **Coroutines** 1.8.1
- **Google AdMob** 23.6.0
- **Google UMP** 2.2.0
- **Android Keystore** and `BiometricPrompt`
- **Java 17** source compatibility

---

## Contributing

Bug reports, testing feedback, and feature suggestions are welcome.

Before opening an issue, include:

- App version
- Android version
- Device model
- Steps to reproduce
- Screenshots or logs where safe to share
- Whether the cover PNG was edited or recompressed

Please do not upload real secrets or private files while reporting bugs.

[Open an issue](https://github.com/CartonIQ/StealthText-PRO/issues)

---

## Security Disclosure

If you discover a security issue, please report it privately by email instead of publishing an exploit or secret payload.

**Email:** [cartoniq.business@gmail.com](mailto:cartoniq.business@gmail.com)

Please allow reasonable time for investigation and a fix before public disclosure.

---

## Developer

Built by **Mohd Arsh**, founder of **CartoniQ**.

StealthText was designed, developed, compiled, and signed from an Android phone using Termux, Kotlin, Jetpack Compose, and Gradle.

- Website: [cartoniq.runs-at.dev](https://cartoniq.runs-at.dev)
- Email: [cartoniq.business@gmail.com](mailto:cartoniq.business@gmail.com)
- GitHub: [@CartonIQ](https://github.com/CartonIQ)

---

## License

StealthText PRO is proprietary software. Copyright © 2026 CartoniQ. All rights reserved.

Third-party libraries and Android components remain subject to their respective licenses.

---

<div align="center">

**Your secrets stay yours.**

Built with Kotlin and a stubborn belief that useful software can come from anywhere.

</div>
