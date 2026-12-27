<p align="center">
  <img src="https://raw.githubusercontent.com/mdimranff11220-del/RS-Launcher-Releases/main/rs_logo.png" alt="RS Launcher" width="96" height="96" />
</p>

<h1 align="center">RS Launcher</h1>

<p align="center">
  Fast, mobile-first Android Minecraft: Java Edition launcher built for <strong>Royal SMP Bangladesh</strong> (<code>play.royallsmp.net</code>).<br />
  <small>Unofficial modified version forked from <a href="https://github.com/ZalithLauncher/ZalithLauncher2">Zalith Launcher 2</a> (GPL-3.0).</small>
</p>

<p align="center">
  <a href="https://github.com/mdimranff11220-del/RS-Launcher-Releases/releases/latest">Download v1.4.6 (Latest)</a> ·
  <a href="https://discord.gg/9xVfSG9KsF">Royal SMP Discord</a> ·
  <a href="#supported-versions">Supported Versions</a> ·
  <a href="#how-it-compares">How it compares</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#credits">Credits</a>
</p>

---

RS Launcher is the launcher we maintain for **Royal SMP Bangladesh** (`play.royallsmp.net`). It runs Minecraft: Java Edition on Android and ships pre-configured with GPU-aware renderer presets, one-tap FPS mods, a flat game-native loading splash, MojoLauncher/Pojav HUD control import & export, and in-place SHA-256 updates so players spend less time fighting settings and more time playing.

This is the **public releases repository**. Verified APKs, live update metadata (`version.json`), and wallpaper catalogs (`wallpapers.json`) live here.

## Download & In-Place Update

Latest release: **[v1.4.6 (`Releases → Latest`)](https://github.com/mdimranff11220-del/RS-Launcher-Releases/releases/latest)**

| File | Size | Package / Target |
| :--- | :--- | :--- |
| [RS-Launcher-v1.4.6-arm64-v8a.apk](https://github.com/mdimranff11220-del/RS-Launcher-Releases/releases/download/v1.4.6/RS-Launcher-v1.4.6-arm64-v8a.apk) | 179.28 MB | **Recommended.** Standard 64-bit (`arm64-v8a`) release APK for modern Android phones (`com.royalsmp.rslauncher`). |
| [RS-Launcher-v1.4.6-Universal.apk](https://github.com/mdimranff11220-del/RS-Launcher-Releases/releases/download/v1.4.6/RS-Launcher-v1.4.6-Universal.apk) | 362.89 MB | All-ABI fallback (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) for 32-bit devices or emulators (`com.royalsmp.rslauncher`). |
| [RS-Launcher-v1.4.6-debug-arm64.apk](https://github.com/mdimranff11220-del/RS-Launcher-Releases/releases/download/v1.4.6/RS-Launcher-v1.4.6-debug-arm64.apk) | 215.12 MB | Optional side-by-side tester build (`RS Launcher Debug` / `com.royalsmp.rslauncher.debug`); upgrades in place over earlier debug builds signed with the same key. |

**Verified Checksums (SHA-256)**

```text
2536687b4b95b17ec327c43a53e51d01b9c319e7fe60283d55437d76a48e617c  RS-Launcher-v1.4.6-arm64-v8a.apk
26822b68eb860cc1e2c6a5c63d184bd3a49f04304aa2df9e690b1de73657467c  RS-Launcher-v1.4.6-Universal.apk
0754a28b8baae2fa2937fa3f6bd2d48e4298aa3b9675baa4f02e1ab5d4c3e775  RS-Launcher-v1.4.6-debug-arm64.apk
```

Official releases from `v1.4.1` onward share the exact same signing key and verify SHA-256 checksums before installing, so in-app and manual APK updates upgrade cleanly without losing worlds, mods, accounts, or HUD layouts.

## Supported Versions

- **Minecraft: Java Edition:** **`1.21.x – 26.x`** (Fabric, Vanilla, Forge, NeoForge); legacy **`1.8 – 1.20.x`** also supported via auto-selected `GL4ES` / `NG-GL4ES`.
- **Android OS:** **`Android 9+`** (`minSdk 26` / Android 8.0+ compatible; actively tested on **`Android 16`**).
- **Render / Eco Scale:** **`65%–80%`** Low-Heat Eco to **`100%`** Native — **`80%` Eco 60 FPS** with **`guiScale:0` (Auto)** is recommended for crisp HUD proportions and cool phone temperatures.

## How it compares

Instead of making up fake FPS numbers, here is an honest look at built-in defaults out of the box compared to upstream **Zalith Launcher 2** and **PojavLauncher**:

<p align="center">
  <img src="docs/comparison.png" alt="RS Launcher vs Zalith Launcher 2 and PojavLauncher feature scale" width="100%" />
</p>

- **Where RS Launcher is stronger:** Flat game-native loading splash with live JVM log ticker, one-tap FPS mod stack (`Sodium`, `ImmediatelyFast`, `Lithium`, `FerriteCore`, `EntityCulling`, `Dynamic FPS`), GPU × MC version auto-renderer defaults, `Eco 60 FPS` (`80%` scale + `guiScale:0` Auto), MojoLauncher/Pojav HUD control import/export/share, offline Minecraft wallpapers with video audio control, in-app landscape `.jar` mod importer, and built-in Royal SMP status + Discord Rich Presence.
- **Where upstream launchers are ahead:** Both Zalith Launcher 2 and PojavLauncher have a longer release history, much larger global communities, and wider language translation coverage.

## Key Features & What's New in v1.4.6

- **RS Classic (ZL1) Default Layout & Swipeable Controls:** Bundled authentic Zalith Launcher 1 / Pojav v8 responsive layout (`RS Classic (ZL1)`) with 360° sprint-lock joystick, pass-through combat buttons (`PRI`, `SEC`, `Jump`), toggle `Shift`, `Tools` drawer, and true ZL1 `isSwipeable` finger-slide tracking across buttons.
- **Full-Screen ZL1 Visual Control Editor (Home & Live In-Game):** Tap **Edit layout** on any `RS Classic` or `Mojo` layout from Home, Settings, or live in-game (`≡ → Edit layout`) to drag buttons/drawers/joysticks with 8dp Snap Grid, add buttons/drawers/joysticks, bind up to 4 macro keys, customize size/opacity/colors/toggle/swipeable/pass-through, and save directly back to lossless raw `.json`.
- **Clean RS Launcher Branding:** Updated player-facing control tabs (`RS Native`, `RS Classic`, `Mojo`) and dialogs while preserving full GPL-3.0 attribution in **Settings → About** and `LICENSE`.
- **Dual-Mode Controls (`RS Native`, `RS Classic`, `Mojo`):** 3 clear control sections across Home Edit HUD, Settings → Controls, and in-game `≡ → Controls` with lossless raw PojavLauncher / MojoLauncher JSON & v9 ZIP support (thread-safe expression evaluator, drawers, 360° joystick + sprint lock, zero stuck keys) plus optional Convert to RS Native.
- **HUD Opacity, Size & Joystick Sensitivity Sliders:** Tune Joystick Opacity (10–100%), Buttons/Keys Opacity, Joystick Size, Sensitivity, Deadzone, and Overall HUD Scale non-destructively per layout across RS, Pojav, and Mojo.
- **Idempotent Optimize Presets:** Fixed-target Eco · 80%, Balanced · 90%, and Quality · 100% (with guiScale:0 Auto and 1-tap Restore 100%) so repeated taps never shrink scale further.
- **Redesigned Obsidian Glass Update Modal:** Brass-gold #DFB454 update dialog with {current} → v{latest} pill, scrollable numbered WHAT'S NEW, inline SHA-256 verified download progress (%, MB / MB), and direct GitHub release link.
- **Vivid Home Wallpaper:** True-color decoding with lighter, targeted scrims and natural framing on 20:9 phones.
- **Swipeable Server Selector:** Swipe between pinned `play.royallsmp.net` (Royal SMP), your saved / `servers.dat` servers, and Main Menu; **Play** launches the selected one.
- **Safer Updates:** Falls back to the GitHub Releases API with SHA-256 verification and shows full error messages.
- **Loader-Safe FPS Mods:** Fabric / Quilt / Forge / NeoForge aware (Vanilla is never modified), with compatible Iris + Sodium pinning for `26.1.2` Fabric.
- **Recommended Setup:** One-tap `26.1.2` Fabric setup when no version is installed, plus RAM guardrails for 4 / 6 / 8 GB phones.
- **Flat Game-Native Loading Splash:** Replaces the old centered modal with a full-bleed matte `#0C0E12` launch screen featuring the `RS LAUNCHER` wordmark, deduplicated `MC / Loader / Renderer` subtitle, flat `4dp` warm-gold progress bar, `~9 Hz` live JVM log ticker (`GameLogHub` ring buffer), `MM:SS` timer, `View log`, `Cancel launch` (kills launching JVM cleanly), smooth `220ms` fade-out on frame 1, and non-conflicting top-left `≡` menu with manual `Show controls` toggle.
- **Auto GUI Scale (`guiScale:0`) & Eco 80% Scale:** Keeps `guiScale:0` (Auto) in `options.txt` and raises the `Low-Heat / Eco 60 FPS` scale cap to `80%` so in-game buttons stay sharp and properly proportioned.
- **MojoLauncher / Pojav Control Import, Export & Share:** Import plain `.json` or MojoLauncher v9 ZIP-wrapped `.json` layouts (`editorVersion` 8–12) and export/share layouts as RS Native or MojoLauncher v9 `.json`.
- **Custom Backgrounds & Landscape Mod Importer:** 5 bundled offline Minecraft wallpapers (`Aurora Mountains`, `Cozy Cabin`, `Sunlit Garden`, `Blossom Pond`, `Meadow Cottage`) with preloaded thumbnails (zero black flash), `Custom image` / `Custom video` labels, video mute + volume slider, and an in-app landscape `.jar` mod browser that avoids system-picker portrait flips.
- **Royal SMP Quick-Join & Live Servers Modal:** Pinned `play.royallsmp.net` with `servers.dat` merge, colored MOTDs, cached favicons, smooth fading Home marquee, and Discord Rich Presence.

## Quick Setup

1. Download and install **`RS-Launcher-v1.4.6-arm64-v8a.apk`** from **[Releases → Latest](https://github.com/mdimranff11220-del/RS-Launcher-Releases/releases/latest)**.
2. Open RS Launcher and let first-time components finish unpacking.
3. Add your Microsoft or offline account, pick your Minecraft version (e.g. Fabric `1.21.x` or `26.1.2`), and tap **Play**.
4. Optional: tap **FPS mods** on the Home bar to install the performance pack, or **Import JSON** / **Edit HUD → Export / Share HUD** to move layouts with MojoLauncher/PojavLauncher.
5. Join **Royal SMP Bangladesh** at **`play.royallsmp.net`** (Java Edition).

## Community, Support & Bug Reports

- **Official Royal SMP Discord:** https://discord.gg/9xVfSG9KsF
- **Server IP (Java Edition):** `play.royallsmp.net`

If something crashes or looks broken, report it in the Royal SMP Discord or open an issue here with:
- Your phone model, RAM, and Android version
- Launcher version (e.g., `v1.4.6`)
- Minecraft version and loader (Vanilla, Fabric, Forge, NeoForge)
- Renderer selected and a screenshot or `mclo.gs` crash log

## FAQ

**Why does it say "App not installed" when I update?**
Your previous copy was likely signed with a different key (for example, an early unsigned or third-party build). Back up your worlds or control JSONs first, uninstall the old app, then install the official APK from Releases. Official releases from `v1.4.1` onward share the same signing key so updates install cleanly in place.

**Which renderer should I pick?**
Leave it on **Auto** unless a specific mod or shader tells you otherwise:
- Adreno / Xclipse: `GL4ES` on `1.8–1.16.5`, `MobileGlues` on `1.17+` and `26.x`.
- Mali / low-end / unknown GPU: `GL4ES` on `1.8–1.16.5`, `NG-GL4ES` on `1.17–1.20.4`, `MobileGlues` on `1.20.5+` and `26.x`.
- PowerVR: `GL4ES` on `1.8–1.21.4`, `MobileGlues` on `1.21.5+` and `26.x`.

**My phone lags or gets hot on 4 GB RAM.**
Use the `arm64-v8a` build, install the one-tap **FPS mods** pack, turn on **`Low-Heat / Eco 60 FPS`**, and keep render distance at `6` chunks.

**Is this the official Zalith Launcher?**
No. RS Launcher is an unofficial modified version maintained separately for Royal SMP Bangladesh. Please do not report RS Launcher bugs to the Zalith Launcher 2 maintainers.

## Credits

**RS Launcher Maintainers (Royal SMP Bangladesh)**
- **`mr_nasa`** (`mdimranff11220-del`)
- **`saroarshuvo71`** (`shuvosaroar7-code`)

**Upstream Projects**
- **[Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2)** by **MovTery and contributors** (`GPL-3.0`). RS Launcher is an unofficial modified version based on this project.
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
