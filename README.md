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
  <a href="https://github.com/huseyinzol07/pragmata-native/releases/download/v0.1.6-native/PRAGMATA-Native-0.1.6-native-arm64.apk">
    <img alt="Download APK" src="https://img.shields.io/badge/📦%20DOWNLOAD-APK-4c8eda?style=for-the-badge&logo=android&logoColor=white" height="48">
  </a>
</p>

> **Experimental Android/Vulkan build for PRAGMATA.** Version 0.1.6-native reuses compatible shaders from 0.1.4 and 0.1.5. Install the update over the existing app and keep your pack and working folder. Bring your own game files (update `v196608`).

## 🧩 Updating your shaders

If you saw “59 of 36779 shaders did not build” in 0.1.4, you can update directly to 0.1.6. The new version addresses [the request in issue #4](https://github.com/huseyinzol07/pragmata-native/issues/4#issuecomment-8125241369).

| Your installation | What to do |
|---|---|
| 0.1.4 finished after **Try anyway** | Open the game page and tap **Update shaders**. If you dismissed the prompt, use **Storage → Prepare again** and choose the shader update. The app can recover shaders from the old pack even after the temporary files were removed. |
| Preparation failed or paused on 0.1.4 or 0.1.5 | Tap **Retry** or **Resume** on the existing job. Keep the game dump, pack and working folder in place. |
| 0.1.5 already finished successfully | Your library is current. No shader update is needed. |
| Fresh install or no compatible pack or saved results | Prepare the game from your dump. A full build is required. |

**Checking existing shaders** can count through all 36,779 entries. Wait for **Reused** and **Rebuilding** to see how many shaders need work. For example, `Reused: 36,698 · Rebuilding: 7 / 81` means the app has finished 7 of the 81 shaders it needs to rebuild.

The app rebuilds missing, failed or invalid entries and shaders affected by the [0.1.5 image-query and mesh fixes](https://github.com/huseyinzol07/pragmata-native/releases/tag/v0.1.5-native), including linked vertex shaders. When DLC 1 is absent, the app excludes its 130 optional shaders.

### Validation

These results use **synthetic NVN2 programs** with the profile's stage counts and shader pairings. The test started from a 0.1.4 **Try anyway** library with 36,720 entries.

| Test set | Reused | Rebuilt | Total |
|---|---:|---:|---:|
| With DLC 1 | 36,698 | 81 | 36,779 |
| Without DLC 1 | 36,559 | 90 | 36,649 |

Both updated libraries matched clean builds byte for byte. All generated modules passed Vulkan 1.3 SPIR-V validation. The full test rebuilt the 59 missing shaders and 22 affected entries. With 12,913 results already saved by a partial 0.1.5 update, only 38 shaders needed rebuilding. Your counts and waiting time depend on your dump, cached data and device.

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
| 🔢 Version | [0.1.6-native](https://github.com/huseyinzol07/pragmata-native/releases/tag/v0.1.6-native) (versionCode 7) |
| 🧩 Architecture | `arm64-v8a` |
| 🤖 Android | 13+ (API 33+) |
| 🎯 Target SDK | API 35 |
| 📏 Size | 32,282,886 bytes |
| 🎮 Profile | PRAGMATA — `0400C76024710000` |

### 🔐 SHA-256

```text
bc490c2dc834ce613b2cad21f27012e9ecbfc4d0118cb133db3a29a87d4070f6
```

## 📲 Installation

### On a phone

1. On 0.1.4 or 0.1.5, open **Settings → Updates → Check for updates**. You can also [download the APK](https://github.com/huseyinzol07/pragmata-native/releases/tag/v0.1.6-native) manually, including on earlier versions.
2. Open the APK and confirm installation. If prompted, allow your browser, file manager or PRAGMATA Native to install it.
3. **Install over your current app.** Keep app data, saves, settings and packs in place. The package name and signing certificate are unchanged.
4. On a fresh install, add your own compatible dump and prepare the game on the device.

The built-in updater checks the download size, SHA-256, package, version and signing certificate.

### With ADB

```sh
adb install -r PRAGMATA-Native-0.1.6-native-arm64.apk
```

## 🧪 Target hardware

| Component | Target |
|---|---|
| SoC | Snapdragon 8 Elite — SM8750 |
| GPU | Adreno 830 |
| Android | Android 13+ (API 33+) |
| Architecture | arm64-v8a |
| Recommended RAM | 12 GB+ |

The graphics tests on Adreno 840 cover 43 Vulkan scenarios and GPU readback for synthetic gather and texture-query programs. Gameplay, rendering in the first cutscene and shader preparation time on Snapdragon 8 Gen 2 / Adreno 740 remain unverified. To report an update problem, please share the previous app version, device, reused and rebuilt counts, and `0400C76024710000-work/ondevice/logs/shaders.log` in [issue #4](https://github.com/huseyinzol07/pragmata-native/issues/4). Remove private paths before sharing logs.

## ⚠️ What this release does not include

- ❌ PRAGMATA game files
- ❌ ROM / NSP / NUP / encryption keys
- ❌ Firmware or proprietary NPU assets
- ❌ `Lossless.dll` or undistributable binaries

The APK contains only the experimental launcher, native host and tools.

## 📜 License

The combined Android build is **GPL-3.0-or-later**. Individual components retain their licenses. The APK includes notices, build settings and all changes under `assets/licenses/`.

To reproduce the 0.1.6-native source, check out [PRAGMATA Android Lab at `9cdb992`](https://github.com/KintsugiVK/pragmata-android-lab/tree/9cdb99244787d919b218b8ffdb1dc5939e2636f7). From the root of that checkout, run `unzip -p /path/to/PRAGMATA-Native-0.1.6-native-arm64.apk assets/licenses/shaders.patch | git apply --binary --whitespace=nowarn -`. See `docs/REPRODUCIBILITY.md` for build instructions and `android/NOTICE.md` for credits, including [nxnative](https://github.com/seedds/nxnative).

## 📥 Download

<p align="center">
  <a href="https://github.com/huseyinzol07/pragmata-native/releases/download/v0.1.6-native/PRAGMATA-Native-0.1.6-native-arm64.apk">
    <b>⬇️ Download PRAGMATA Native 0.1.6-native APK</b>
  </a>
  <br><br>
  <b>32 MB • Android 13+ • arm64-v8a</b>
</p>
