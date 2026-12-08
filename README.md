<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:E66A4E,100:29324A&height=230&section=header&text=StealthText%20PRO&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Your%20secrets.%20Your%20control.&descSize=18&descAlignY=58" width="100%" alt="Animated StealthText PRO banner">

  <img src="store/play_icon_512.png" width="128" alt="StealthText PRO app icon">

  <p><strong>Encrypted steganography and secret-sharing tools for Android.</strong></p>
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=18&pause=1200&color=E66A4E&center=true&vCenter=true&width=520&lines=Your+secrets.+Your+control.;Encrypt.+Embed.+Reveal.;Designed+for+private%2C+offline-first+use." alt="Your secrets. Your control. Encrypt. Embed. Reveal.">
  <br><br>
  <a href="https://github.com/CartonIQ/StealthText-PRO/releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20APK-E66A4E?style=for-the-badge&logo=android&logoColor=white" alt="Download latest APK"></a>
  <a href="https://github.com/CartonIQ/StealthText-PRO/issues"><img src="https://img.shields.io/badge/Support-Report%20an%20issue-29324A?style=for-the-badge&logo=github&logoColor=white" alt="Report an issue"></a>
  <br><br>
  <img src="https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 10 or later">
  <img src="https://img.shields.io/badge/Kotlin-1.9.24-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin 1.9.24">
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=android&logoColor=white" alt="Jetpack Compose and Material 3">
  <img src="https://img.shields.io/badge/License-Proprietary-B84545?style=flat-square" alt="Proprietary license">
</div>

---

## Contents

[About](#about) · [Highlights](#at-a-glance) · [Features](#features) · [How it works](#how-it-works) · [Download](#download) · [Privacy](#privacy--advertising) · [Limitations](#important-limitations) · [Support](#support)

## About

**StealthText PRO** is a privacy-focused Android app by **CartoniQ**. It encrypts text, supported files, and voice notes, then embeds the payload into PNG photos. The app also includes a private vault, secret-sharing tools, and flexible ways to protect access to your data.

The visual style takes inspiration from a night sky, warm vermilion accents, and Samurai Glass. The core hide-and-reveal features are designed to work locally on your device, without an app account or app server.

> [!IMPORTANT]
> StealthText is a privacy tool—not a guarantee of anonymity or forensic invisibility. Do not rely on it as your only protection for life-critical secrets. Keep a safe copy of important originals.

## At a glance

<table>
  <tr>
    <td align="center" width="25%"><strong>🔐 Encrypted</strong><br>AES-256-GCM payload protection</td>
    <td align="center" width="25%"><strong>🖼️ Image-based</strong><br>Secrets embedded in PNG photos</td>
    <td align="center" width="25%"><strong>📴 Local-first</strong><br>Core workflows run on-device</td>
    <td align="center" width="25%"><strong>🌍 Multilingual</strong><br>15 interface languages</td>
  </tr>
</table>

## Features

<details open>
  <summary><strong>🖼️ Hide and reveal</strong></summary>
  <br>

  - Hide and reveal encrypted text, supported PDF/TXT files, and voice notes
  - Choose a bit depth and check estimated image capacity
  - **Smart Hiding** selects textured regions for embedding
  - **Cover Scout** compares photos by texture and estimated capacity
  - Generate a film-grain cover image when you need one
  - **Invisible Text** embeds a short message in visible text using invisible Unicode characters
  - Share the original PNG as a file or save it to Downloads
</details>

<details>
  <summary><strong>🛡️ Access protection and privacy tools</strong></summary>
  <br>

  - App PIN, biometric vault, shake-to-lock, and optional screenshot protection
  - **Decoy password** and **duress PIN** options
  - Optional inactivity-based data wipe and burn-after-reading behavior
  - Clipboard auto-clear setting
  - Optional key-file plus password workflow
  - Clean Photo tool for removing common image metadata
</details>

<details>
  <summary><strong>🧩 Secret sharing and advanced modes</strong></summary>
  <br>

  - **Four Gates**: use separate passwords for multiple payload slots in one photo
  - **XOR split**: divide a secret between two image shares
  - **Shamir Secret Sharing**: configure a threshold across multiple shares
  - **Hanko signatures**: sign supported payloads with an Android Keystore key
  - **Storm Mode**: experimental short-text mode based on image-block brightness
  - **Password Forge**, Quick Capture, and a post-encode detectability estimate
</details>

<details>
  <summary><strong>🌐 Languages</strong></summary>
  <br>

  English · Hindi · Urdu · Arabic · Bengali · Spanish · French · Indonesian · Turkish · Portuguese · Russian · Persian · Tamil · Telugu · Marathi
</details>

## How it works

<div align="center">

| ① Prepare | ② Encrypt | ③ Embed | ④ Reveal |
|:---:|:---:|:---:|:---:|
| Choose text, a file, or a voice note | Protect the payload with a password-derived key | Encode it into a PNG cover image | Open the image in StealthText and enter the password |

</div>

The app uses AES-256-GCM for payload encryption and PBKDF2-HMAC-SHA256 for password-based key derivation. The encoded data is placed across selected image pixel bits using a password-derived pattern.

> **Keep the image intact:** JPEG compression, resizing, filters, edits, or social apps that recompress photos can damage hidden data. When sharing, choose **send as file/document** and preserve the original PNG.

## Screenshots

Screenshots are not included yet. Add genuine app screenshots here when ready—for example, a Home, Hide, Reveal, and Vault screen. Avoid publishing screenshots containing real secrets or personal data.

## Download

Get the latest signed APK from the **[GitHub Releases page](https://github.com/CartonIQ/StealthText-PRO/releases/latest)**.

- **Android requirement:** Android 10 or newer (API 29+)
- **Current project version:** 2.2.0
- Install APKs only from a source you trust. Android may display an install warning for apps downloaded outside Google Play.

## Privacy & advertising

StealthText has no app account or app server for secret content. Its core hide-and-reveal workflows are intended to run locally and remain usable without internet access.

The app also includes **Google AdMob** and **Google User Messaging Platform** components. It requests network access for advertising and consent services. Google’s services may process data as described in their documentation and the app’s privacy disclosures; therefore, the app should not be described as entirely offline or as having no third-party data processing.

Microphone access is used for voice-note recording. Biometric access is used for the private vault. Review the current privacy policy and store disclosures before installing or publishing.

## Important limitations

- Use PNG to preserve the encoded pixel data; JPEG is lossy.
- Image resizing, editing, recompression, and some messaging services may destroy a payload.
- Capacity depends on the cover image and selected settings.
- Smart Hiding and detectability results are estimates, not security guarantees.
- Invisible Unicode characters may be stripped by other apps.
- Storm Mode is experimental; test it with your intended image-sharing workflow.
- A lost key file cannot be recreated from the password alone.
- Inactivity timers depend on device time and should not be treated as tamper-proof.
- Never share actual secret material when asking for support.

## Support

Found a bug or have a suggestion? [Open an issue](https://github.com/CartonIQ/StealthText-PRO/issues) with the app version, Android version, device model, and steps to reproduce. Do not attach private photos, passwords, or real secret payloads.

For a sensitive security concern, contact **[cartoniq.business@gmail.com](mailto:cartoniq.business@gmail.com)** privately.

## About the developer

Created by **Mohd Arsh**, founder of **CartoniQ**. StealthText was designed and built using an Android phone and Termux.

[CartoniQ website](https://cartoniq.runs-at.dev) · [GitHub](https://github.com/CartonIQ) · [Email](mailto:cartoniq.business@gmail.com)

## License

StealthText PRO is proprietary software. Copyright © 2026 CartoniQ. All rights reserved. Third-party components remain subject to their own licenses.

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:29324A,100:E66A4E&height=130&section=footer&animation=fadeIn" width="100%" alt="Animated vermilion and indigo footer banner">
  <strong>Your secrets. Your control.</strong><br>
  Made with care by CartoniQ.
</div>
