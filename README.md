<p align="center">
  <img src="assets/pragmata-native-preview.png" alt="PRAGMATA Native banner" width="100%">
  <h1 align="center">PRAGMATA Native for Android</h1>
  <p align="center"><b>Experimental Android / Vulkan / PRAGMATA laboratory build</b></p>
</p>

<p align="center">
  <a href="https://github.com/huseyinzol07/pragmata-native/releases/latest">
    <img alt="Latest Release" src="https://img.shields.io/github/v/release/huseyinzol07/pragmata-native?style=for-the-badge&label=RELEASE">
  </a>
  <img alt="Platform" src="https://img.shields.io/badge/PLATFORM-ANDROID%2013+-3ddc84?style=for-the-badge&logo=android&logoColor=white">
  <img alt="Architecture" src="https://img.shields.io/badge/ABI-arm64--v8a-e65100?style=for-the-badge">
  <img alt="GPU" src="https://img.shields.io/badge/GPU-Adreno%20830-red?style=for-the-badge">
</p>

<p align="center">
  <a href="https://github.com/huseyinzol07/pragmata-native/releases/download/v0.1.4-native/PRAGMATA-Native-0.1.4-native-arm64.apk">
    <img alt="Download APK" src="https://img.shields.io/badge/📦%20DOWNLOAD-APK-4c8eda?style=for-the-badge&logo=android&logoColor=white" height="48">
  </a>
</p>

> **Experimental Android/Vulkan build for PRAGMATA.** Version 0.1.4-native adds 720p and 540p without FSR4 NPU, GSR2 support for Native FG ×2, and in-app updates. Bring your own compatible PRAGMATA files (update `v196608`).

## 🎮 Choosing a resolution

Open **Game settings → Performance → Picture → Output resolution** and restart the game after changing it.

| Output | Internal 3D scene | When to use it |
|---|---|---|
| **864p** · 1536 × 864 | 768 × 432 by default | Keep the default for the most detail. |
| **720p** · 1280 × 720 | 640 × 360, 704 × 396 or 768 × 432 | Start here if frames drop. The lowest internal setting is the default. |
| **540p** · 960 × 540 | 480 × 270 | Reduce GPU work further. Fine details may look softer. |

The launcher uses **Snapdragon GSR2** by default. At 540p, Android scales the picture to your screen. Switching back to 720p or 864p restores your saved presentation filter.

**Native FG ×2** uses GSR2 motion and depth data to generate intermediate frames. The default 30 fps base targets 60 fps output. Under heavy load the app can fall back to real frames. Native FG runs without `Lossless.dll`. You can turn frame generation off or use Classic LSFG with your own DLL.

## 📦 Latest release

| Item | Details |
|---|---|
| 📱 Application | PRAGMATA Native |
| 🏷️ Package | `dev.bananative.android.pragmata.lab` |
| 🔢 Version | [0.1.4-native](https://github.com/huseyinzol07/pragmata-native/releases/tag/v0.1.4-native) (versionCode 5) |
| 🧩 Architecture | `arm64-v8a` |
| 🤖 Android | 13+ (API 33+) |
| 🎯 Target SDK | API 35 |
| 📏 Size | 31,987,974 bytes |
| 🎮 Profile | PRAGMATA — `0400C76024710000` |

### 🔐 SHA-256

```text
e2a45dd0a05061106929d6ab088b446cdc3a46a39572cda862a61ca1bd5246f2
```

## 📲 Installation

### On a phone

1. Download the APK from the [release page](https://github.com/huseyinzol07/pragmata-native/releases/tag/v0.1.4-native).
2. Open the APK. If prompted, allow your browser or file manager to install it.
3. **Upgrading from 0.1.2-native or 0.1.3-native?** Install over the existing app to keep your saves, packs and settings. The signing certificate and package name are unchanged.
4. On a fresh install, add your own game dump and prepare it with the on-device packer.

This is the first build with a built-in update source. After the one-time manual installation, check **Settings → Updates → Check for updates** for future versions. The updater verifies the download size, SHA-256, package, version and signing certificate. Android asks you to confirm installation.

### With ADB

```sh
adb install -r PRAGMATA-Native-0.1.4-native-arm64.apk
```

## 🧪 Target hardware

| Component | Target |
|---|---|
| SoC | Snapdragon 8 Elite — SM8750 |
| GPU | Adreno 830 |
| Android | Android 13+ (API 33+) |
| Architecture | arm64-v8a |
| Recommended RAM | 12 GB+ |

The graphics changes passed 43 Vulkan scenarios and 80 Android surface checks on Adreno 840 using synthetic images. In-game performance on Adreno A7xx remains unverified. Frame rate varies with driver, scene and temperature. If you try it, please share your device, GPU driver, resolution and frame rate in [issue #1](https://github.com/huseyinzol07/pragmata-native/issues/1).

## ⚠️ What this release does not include

- ❌ PRAGMATA game files
- ❌ ROM / NSP / NUP / encryption keys
- ❌ Firmware or proprietary NPU assets
- ❌ `Lossless.dll` or undistributable binaries

The APK contains only the experimental launcher, native host and tools.

## 📜 License

The combined Android build is **GPL-3.0-or-later**. Individual components retain their licenses. See `android/NOTICE.md` and `dm/gfx/vk_android/lsfg/COPYING` in the source archive.

Download the [0.1.4-native Android source archive](https://github.com/huseyinzol07/pragmata-native/releases/download/v0.1.4-native/PRAGMATA-Native-0.1.4-native-source.tar.gz) and start with `BUILD-0.1.4-native.md`. GitHub's automatic source links contain the distribution repository. [SHA-256 checksums for the APK and Android source](https://github.com/huseyinzol07/pragmata-native/releases/download/v0.1.4-native/SHA256SUMS.txt) are available alongside the release.

Upstream projects: [PRAGMATA Android Lab](https://github.com/KintsugiVK/pragmata-android-lab/tree/9cdb99244787d919b218b8ffdb1dc5939e2636f7) and [nxnative](https://github.com/seedds/nxnative).

## 📥 Download

<p align="center">
  <a href="https://github.com/huseyinzol07/pragmata-native/releases/download/v0.1.4-native/PRAGMATA-Native-0.1.4-native-arm64.apk">
    <b>⬇️ Download PRAGMATA Native 0.1.4-native APK</b>
  </a>
  <br><br>
  <b>32 MB • Android 13+ • arm64-v8a</b>
</p>
