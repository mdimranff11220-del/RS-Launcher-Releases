<p align="center">
  <img src="https://raw.githubusercontent.com/mdimranff11220-del/RS-Launcher-Releases/main/rs_logo.png" alt="RS Launcher" width="96" height="96" />
</p>

<h1 align="center">RS Launcher</h1>

<p align="center">
  An Android launcher for Minecraft: Java Edition, tuned for Royal SMP Bangladesh and everyday phones.<br />
  <small>Unofficial modified version based on <a href="https://github.com/ZalithLauncher/ZalithLauncher2">Zalith Launcher 2</a> (GPL-3.0).</small>
</p>

<p align="center">
  <a href="https://github.com/mdimranff11220-del/RS-Launcher-Releases/releases/tag/v1.4.1">Download v1.4.1</a> ·
  <a href="#how-it-compares">How it compares</a> ·
  <a href="#what-we-changed">What we changed</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#credits">Credits</a>
</p>

---

RS Launcher is the launcher we maintain for **Royal SMP Bangladesh** (`play.royallsmp.net`). It runs Minecraft: Java Edition on Android and comes pre-configured with renderer presets, FPS mods, and Pojav/Mojo control import fixes so players spend less time digging through settings and more time playing.

This is the **public releases repository**. APKs, update metadata (`version.json`), and wallpaper catalogs live here.

## Download

Latest release: **[v1.4.1](https://github.com/mdimranff11220-del/RS-Launcher-Releases/releases/tag/v1.4.1)**

| File | Size | Who should pick it |
| :--- | :--- | :--- |
| [RS-Launcher-v1.4.1-arm64-v8a.apk](https://github.com/mdimranff11220-del/RS-Launcher-Releases/releases/download/v1.4.1/RS-Launcher-v1.4.1-arm64-v8a.apk) | 178.68 MB | **Recommended.** Works on almost every Android phone made in the last 5-6 years. |
| [RS-Launcher-v1.4.1-Universal.apk](https://github.com/mdimranff11220-del/RS-Launcher-Releases/releases/download/v1.4.1/RS-Launcher-v1.4.1-Universal.apk) | 362.30 MB | Only use this if the `arm64-v8a` APK refuses to install on an older 32-bit device. |

**Checksums (SHA-256)**

```text
4696da528a9ce78bea15470ee99cf3fd50a59f0b48c8a715aab7a11cbc534ab2  RS-Launcher-v1.4.1-arm64-v8a.apk
d4ed89cd5c49652c6b9f1a855eceb160829d4c79db403726d38062689bc44cc6  RS-Launcher-v1.4.1-Universal.apk
```

Requires Android 8.0 or newer. The in-app updater checks these SHA-256 hashes before installing any update and refuses mismatched files.

## How it compares

Instead of making up fake FPS numbers, here is an honest look at built-in defaults out of the box compared to upstream **Zalith Launcher 2** and **PojavLauncher**:

<p align="center">
  <img src="docs/comparison.png" alt="RS Launcher vs Zalith Launcher 2 and PojavLauncher feature scale" width="100%" />
</p>

- **Where RS Launcher is stronger:** One-tap FPS mod setup (`Sodium`, `ImmediatelyFast`, `Lithium`, `FerriteCore`, `EntityCulling`, `Dynamic FPS`), GPU × MC version auto-renderer defaults, `Eco 60 FPS` and memory cleanup before launch, Pojav/Mojo JSON control import fixes, offline Minecraft wallpapers with video audio control, and built-in Royal SMP status + Discord Rich Presence.
- **Where upstream launchers are ahead:** Both Zalith Launcher 2 and PojavLauncher have a longer release history, much larger global communities, and wider language translation coverage.

## What we changed

- **Auto renderer selection:** Picks between `GL4ES`, `NG-GL4ES`, and `MobileGlues` based on your phone's GPU (Adreno, Mali, PowerVR, Xclipse) and the Minecraft version you are launching, with RAM-aware GLSL cache sizing.
- **One-tap FPS pack:** Installs a clean Fabric performance setup (`Sodium`, `ImmediatelyFast`, `Lithium`, `FerriteCore`, `EntityCulling`, and `Dynamic FPS`), plus a `Low-Heat / Eco 60 FPS` option for phones that heat up quickly.
- **Pojav / Mojo control JSON importer:** Imports older and newer control layouts (`editorVersion` 8 to 12), fixes broken joystick sizes from exported `Smooth*.json` presets, and scales buttons properly to phone screens.
- **Royal SMP ready:** Pins `play.royallsmp.net` with live server status, favicons, MOTD colors, and Discord Rich Presence.
- **Custom backgrounds:** Supports local images, looping videos (with mute and volume control, auto-muted in game), and 5 built-in Minecraft themes that work offline.
- **Lower memory overhead:** Frees background video and image caches before starting Minecraft, removes forced full GC pauses during gameplay, and tunes JVM defaults for 4 GB+ devices.

## Quick setup

1. Download and install the **`arm64-v8a`** APK above.
2. Open RS Launcher and let the first-time components finish unpacking.
3. Add your account, pick your Minecraft version, and tap **Play**.
4. Optional: tap **FPS mods** on the home bar to install the performance pack, or **Import JSON** if you already have a control layout from PojavLauncher.
5. Join Royal SMP at **`play.royallsmp.net`** (Java Edition).

## FAQ

**Why does it say "App not installed" when I update?**
Your old copy was probably signed with a different key (for example, a debug test build). Back up your worlds or control JSONs first, uninstall the old app, then install the official APK from Releases. Official releases from `v1.4.1` onward share the same signing key so normal updates work over each other.

**Which renderer should I pick?**
Leave it on **Auto** unless a specific mod or shader tells you otherwise. For reference:
- Adreno / Xclipse: `GL4ES` on `1.8-1.16.5`, `MobileGlues` on `1.17+` and `26.x`.
- Mali / low-end / unknown GPU: `GL4ES` on `1.8-1.16.5`, `NG-GL4ES` on `1.17-1.20.4`, `MobileGlues` on `1.20.5+` and `26.x`.
- PowerVR: `GL4ES` on `1.8-1.21.4`, `MobileGlues` on `1.21.5+` and `26.x`.

**My phone lags or gets hot on 4 GB RAM.**
Use the `arm64-v8a` build, enable the one-tap **FPS mods** pack, turn on `Low-Heat / Eco 60 FPS`, and lower render distance to 6-8 chunks.

**Is this the official Zalith Launcher?**
No. RS Launcher is an unofficial modified version maintained separately for Royal SMP Bangladesh. Please do not report RS Launcher bugs to the Zalith Launcher 2 maintainers.

## Reporting bugs

If something crashes or looks broken, open an issue in this repository with:
- Your phone model, RAM, and Android version
- Launcher version (for example `v1.4.1`)
- Minecraft version and loader (Vanilla, Fabric, Forge, NeoForge)
- Renderer selected and a short screenshot or crash log if you have one

## Credits

**RS Launcher Maintainers (Royal SMP Bangladesh)**
- **`mr_nasa`** (`mdimranff11220-del`)
- **`saroarshuvo71`** (`shuvosaroar7-code`)

**Upstream Projects**
- **[Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2)** by MovTery and contributors (GPL-3.0). RS Launcher is an unofficial modified version based on this project.
- **PojavLauncher** for the core Java Edition launching engine on Android.

**Key Open-Source Libraries**
- `MobileGlues` by MobileGL-Dev (LGPL-2.1)
- `NG-GL4ES` by Sebastien Chevalier, Ryan Hileman, BZLZHH (MIT)
- `LWJGL` (BSD-3-Clause)
- `MMKV` by Tencent (BSD-3-Clause)
- `OkHttp` by Square (Apache 2.0)
- `Coil` by Coil Contributors (Apache 2.0)
- `AndroidX Media3` (Apache 2.0)

## License

This project is distributed under the **GNU General Public License v3.0 (GPL-3.0)**, following the upstream Zalith Launcher 2 license and Section 7 additional terms:
- RS Launcher is clearly marked as an **Unofficial Modified Version** and does not use the name "ZalithLauncher" or "ZL".
- Original copyright notices and the root `LICENSE` file are preserved.
- Upstream proprietary User Agreement and Privacy Policy files are not bundled or copied.

*Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.*
