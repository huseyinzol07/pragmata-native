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
  <a href="https://github.com/huseyinzol07/pragmata-native/releases/download/v0.1.5-native/PRAGMATA-Native-0.1.5-native-arm64.apk">
    <img alt="Download APK" src="https://img.shields.io/badge/📦%20DOWNLOAD-APK-4c8eda?style=for-the-badge&logo=android&logoColor=white" height="48">
  </a>
</p>

> **Experimental Android/Vulkan build for PRAGMATA.** Version 0.1.5-native fixes the shader-library build so every shader in the verified PRAGMATA profile completes, adds recovery for interrupted preparation, and keeps the 720p and 540p options without FSR4 NPU plus GSR2 support for Native FG ×2. Bring your own compatible PRAGMATA files (update `v196608`).

## 🎮 Choosing a resolution

Open **Game settings → Performance → Picture → Output resolution** and restart the game after changing it.

| Output | Internal 3D scene | When to use it |
|---|---|---|
| **864p** · 1536 × 864 | 768 × 432 by default | Keep the default for the most detail. |
| **720p** · 1280 × 720 | 640 × 360, 704 × 396 or 768 × 432 | Start here if frames drop. The lowest internal setting is the default. |
| **540p** · 960 × 540 | 480 × 270 | Reduce GPU work further. Fine details may look softer. |

The launcher uses **Snapdragon GSR2** by default. At 540p, Android scales the picture to your screen. Switching back to 720p or 864p restores your saved presentation filter.

**Native FG ×2** uses GSR2 motion and depth data to generate intermediate frames. The default 30 fps base targets 60 fps output. Under heavy load the app can fall back to real frames. Native FG runs without `Lossless.dll`. You can turn frame generation off or use Classic LSFG with your own DLL.

## 🧩 Shader-library fix

This release fixes the incomplete Vulkan shader library reported in [issue #4](https://github.com/huseyinzol07/pragmata-native/issues/4):

- Separate image loads now use the correct Vulkan image type, and gather queries preserve their independent coordinates and sampler bias.
- Texture-query size, level, sample and multisample operations are translated correctly, including direct TXQ level-3 queries.
- The four missing DLC mesh layouts are derived from verified package records instead of assumed layouts.
- Preparation can resume from validated results. A failed shader is retried rather than silently skipped, and `DMSH_VK_REQUIRE_ALL=1` keeps an incomplete library from being reported as finished.
- On the verified profile, the DLC build completes **36,779 / 36,779** shaders and the DLC-free build completes **36,649 / 36,649** shaders. Every generated module passes SPIR-V validation for Vulkan 1.3.

## 📦 Latest release

| Item | Details |
|---|---|
| 📱 Application | PRAGMATA Native |
| 🏷️ Package | `dev.bananative.android.pragmata.lab` |
| 🔢 Version | [0.1.5-native](https://github.com/huseyinzol07/pragmata-native/releases/tag/v0.1.5-native) (versionCode 6) |
| 🧩 Architecture | `arm64-v8a` |
| 🤖 Android | 13+ (API 33+) |
| 🎯 Target SDK | API 35 |
| 📏 Size | 32,250,118 bytes |
| 🎮 Profile | PRAGMATA — `0400C76024710000` |

### 🔐 SHA-256

```text
be86fa23d5d4db17be377aea4f33f572fc68a48254476e56eb1ff7cd19a5c6e7
```

## 📲 Installation

### On a phone

1. Download the APK from the [release page](https://github.com/huseyinzol07/pragmata-native/releases/tag/v0.1.5-native).
2. Open the APK. If prompted, allow your browser or file manager to install it.
3. **Upgrading from 0.1.2-native, 0.1.3-native or 0.1.4-native?** Install over the existing app to keep your saves, packs and settings. The signing certificate and package name are unchanged.
4. On a fresh install, add your own game dump and prepare it with the on-device packer. If a previous preparation stopped with failed shaders, use **Retry** or **Resume**; after choosing **Try anyway**, use **Update shaders** when the card offers it.

The 0.1.4-native line introduced the built-in update source. After the one-time manual installation, check **Settings → Updates → Check for updates** for future versions. The updater verifies the download size, SHA-256, package, version and signing certificate. Android asks you to confirm installation.

### With ADB

```sh
adb install -r PRAGMATA-Native-0.1.5-native-arm64.apk
```

## 🧪 Target hardware

| Component | Target |
|---|---|
| SoC | Snapdragon 8 Elite — SM8750 |
| GPU | Adreno 830 |
| Android | Android 13+ (API 33+) |
| Architecture | arm64-v8a |
| Recommended RAM | 12 GB+ |

The 0.1.5 shader path passed 43 Vulkan scenarios on Adreno 840, including full-library preparation, resumable results and real GPU execution of the corrected gather and texture-query shaders. In-game performance on Snapdragon 8 Gen 2 / Adreno 740 remains unverified. Frame rate varies with driver, scene and temperature. If you try it, please share your device, GPU driver, resolution and frame rate in [issue #4](https://github.com/huseyinzol07/pragmata-native/issues/4).

## ⚠️ What this release does not include

- ❌ PRAGMATA game files
- ❌ ROM / NSP / NUP / encryption keys
- ❌ Firmware or proprietary NPU assets
- ❌ `Lossless.dll` or undistributable binaries

The APK contains only the experimental launcher, native host and tools.

## 📜 License

The combined Android build is **GPL-3.0-or-later**. Individual components retain their licenses. The APK includes notices, build settings and all changes under `assets/licenses/`.

To reproduce the 0.1.5-native source, check out [PRAGMATA Android Lab at `9cdb992`](https://github.com/KintsugiVK/pragmata-android-lab/tree/9cdb99244787d919b218b8ffdb1dc5939e2636f7). From the root of that checkout, run `unzip -p /path/to/PRAGMATA-Native-0.1.5-native-arm64.apk assets/licenses/shaders.patch | git apply --binary --whitespace=nowarn -`. See `docs/REPRODUCIBILITY.md` for build instructions and `android/NOTICE.md` for credits, including [nxnative](https://github.com/seedds/nxnative).

## 📥 Download

<p align="center">
  <a href="https://github.com/huseyinzol07/pragmata-native/releases/download/v0.1.5-native/PRAGMATA-Native-0.1.5-native-arm64.apk">
    <b>⬇️ Download PRAGMATA Native 0.1.5-native APK</b>
  </a>
  <br><br>
  <b>32 MB • Android 13+ • arm64-v8a</b>
</p>
