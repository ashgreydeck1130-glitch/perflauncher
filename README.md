# PerfLauncher — downloads

PerfLauncher is a launcher for Minecraft Bedrock Edition on Android, with a Windows PC companion app. It adds six performance resource packs, a Java-to-Bedrock pack switcher, launcher profile badges and a client-side wings cosmetic.

This repository holds the **downloads only**. It does not hold the app source code.

All files are attached to the [latest release](../../releases/latest) as release assets. Website: https://perflauncher-download-dzj1ry.freebuff.site

## Android app

| File | Version | Size | SHA-256 |
|---|---|---|---|
| [PerfLauncher-1.1.9-arm64.apk](../../releases/download/v1.1.9/PerfLauncher-1.1.9-arm64.apk) | 1.1.9 | 22,995,795 bytes (21.9 MiB) | `7e5b87b8a98610a8d9a39d6135484a92eb74f9d2202f2209553125cb70c160fd` |

- Package: `org.levimc.launcher`, arm64-v8a, min Android 9 (made for Android 14+), target SDK 35.
- Signed with a self-signed PerfLauncher key, zipaligned, APK Signature Scheme v3.
- Licence: Apache-2.0.
- 1.1.9 installs as an update over 1.1.8 (same package id and signing key); your settings stay.

**New in 1.1.9**
- **Wings (in Minecraft):** a new bundled resource pack (`bedrock_cosmetic_wings`) puts 3D wings on your player in third person. The Perf page has a **Wings** card: On/Off switch (ON by default), **Wing color** (Classic, Emerald, Diamond, Gold, Redstone, Amethyst) and **Wing motion (flap back and forth)** (Off, Slow, Normal, Fast). At launch the app installs the pack, applies your color and motion, and lists it after the six performance packs. Switching Wings off removes it.
- The wings are client-side only. Your own skin, model, cape, armor and held items stay. There is no gameplay change. Other players see the wings only if they also use the pack.
- **Profile badge fix:** the badge chip now sits on the Home screen's tip row, so it is not clipped. The card is renamed **Profile badge (launcher look)**.
- The six performance packs, **All packs ON / All packs OFF** quick set and the badge picker work as before.

**Install on Android**
1. Download `PerfLauncher-1.1.9-arm64.apk` on your phone.
2. Open it. If Android blocks it, allow **Install unknown apps** for the browser or file manager you used, then tap Install again.
3. Keep the official Minecraft app installed (licence check).
4. Open PerfLauncher, tap **Import APK** and pick your own Minecraft APK/APKS (1.26.71).
5. Open the **Perf** tab: set the six pack switches, the profile badge and the Wings card, then tap **Launch**.
6. After a launch, tap **View launch log** to see what was applied.

## Windows PC app

| File | Version | Size | SHA-256 |
|---|---|---|---|
| [PerfLauncherPC-1.7.0-win-x64.exe](../../releases/download/v1.1.9/PerfLauncherPC-1.7.0-win-x64.exe) | 1.7.0 | 610,378 bytes (0.6 MiB) | `1ae4c791b25f557b5642fe93af498c13548ccf327a58fc2339eeb0384c7cc77a` |

- Needs Windows 10/11 x64 and the free Microsoft .NET 8 Desktop Runtime (x64). It is a small app host file; the runtime is not bundled: https://dotnet.microsoft.com/download/dotnet/8.0
- The .exe is not code-signed, so Windows SmartScreen may show a warning on first run.
- The first launch opens a setup console and a Licence Agreement window.
- Licence: Apache-2.0.

**New in 1.7.0**
- **Wings (in Minecraft):** the Perf page now has a Wings card: On/Off switch (ON by default), **Wing color** (Classic, Emerald, Diamond, Gold, Redstone, Amethyst) and **Wing motion (flap back and forth)** (Off, Slow, Normal, Fast). The app installs the Wings pack into every ready Minecraft for Windows data folder, writes your color and motion into it, and adds it after the six performance packs in `global_resource_packs.json`. **Launch** applies it too; switching Wings off removes it.
- The badge card is renamed **Profile badge (launcher look)**.
- The six pack switches, **Quick set** (All packs ON / All packs OFF), the Switcher, launch check and Launch work as before.
- Settings are saved in `settings.json` (`wingsEnabled`, `wingColor`, `wingFlap`).

**Install on PC**
1. Install the .NET 8 Desktop Runtime (x64).
2. Download and run `PerfLauncherPC-1.7.0-win-x64.exe`.
3. Follow the first-run setup and accept the Licence Agreement.
4. On the **Perf** tab set the six pack switches, the profile badge and the Wings card. The app writes the packs to your Minecraft for Windows data folder and updates `minecraftpe/global_resource_packs.json`.
5. Click **Launch** on the Home tab.

## Resource packs

Both apps already contain these packs. Download a `.mcpack` here only if you want to install a pack by hand (open the file with Minecraft, or import it in Minecraft's resource pack settings).

| File | Use | Version | Size | SHA-256 |
|---|---|---|---|---|
| [bedrock-perf-fps.mcpack](../../releases/download/v1.1.9/bedrock-perf-fps.mcpack) | FPS pack (unlocks the FPS limit; no flipbook file) | 1.0.0 | 2,878 bytes | `2634510ecd13a75cb4a31d378364c7988b72d2aaa078e42568f788036f8cbdcb` |
| [bedrock-perf-noanim.mcpack](../../releases/download/v1.1.9/bedrock-perf-noanim.mcpack) | No-animation pack (`flipbook_textures.json` is empty) | 1.0.0 | 1,437 bytes | `bf3d4521d833e18dfd3bf544547e8b751b5e04c24b8ce5ff58451b4b9bc9fece` |
| [bedrock-perf-noparticles.mcpack](../../releases/download/v1.1.9/bedrock-perf-noparticles.mcpack) | No-particles pack (all particles emptied) | 1.0.0 | 80,490 bytes | `a7dca5969d78d21f1e61a7cf3815edb748059b7704b80e441744805d37ca906c` |
| [bedrock-perf-noplants.mcpack](../../releases/download/v1.1.9/bedrock-perf-noplants.mcpack) | No-plants pack (plant textures made transparent) | 1.0.0 | 27,467 bytes | `eb16eccf097ff730990e51dbdbce94ec0681bf6e8b94e78c8bc84c877c888850` |
| [bedrock-perf-noweather.mcpack](../../releases/download/v1.1.9/bedrock-perf-noweather.mcpack) | No-weather pack (rain and snow texture made transparent) | 1.0.0 | 1,561 bytes | `c3d8bd00ab3ae572014311662b57c5efeff04aea99b35f5ca7b762ad44d69d7b` |
| [bedrock-perf-noglint.mcpack](../../releases/download/v1.1.9/bedrock-perf-noglint.mcpack) | No-glint pack (enchanted glint textures made transparent) | 1.0.0 | 1,791 bytes | `5e4fbd209a9d0ca633a6e53da7fb6698c06a64e6ccb8977912bb367f1731eca1` |
| [bedrock-cosmetic-wings.mcpack](../../releases/download/v1.1.9/bedrock-cosmetic-wings.mcpack) | Wings cosmetic pack (default look: Emerald, normal flap) | 1.0.0 | 5,822 bytes | `bf20aa4c47c6427d2e3fd73fb529b81aca88d977fd5bfa6c8c037242ff142838` |

The apps rewrite the wings texture and animation for the color and motion you choose. The `.mcpack` here has the default look.

## What was checked, and limits

- The APK, the .exe and the packs were checked as files: valid JSON and zip files, decoded textures, APK signature, alignment and badging, embedded files and text in both apps, and download size and SHA-256 on the website.
- They were **not run in Minecraft** here. The wings pack was **not loaded in Minecraft**, so whether the game accepts the extra player render controller and how the wings, colors and flap motion look is unverified. If a game update changes `player.entity.json` and the wings stop showing, switch Wings off on the Perf page to remove the pack.
- The Wings card, the badge chip and the new buttons were not viewed on a phone or on Windows.
- No FPS gain is claimed. Measure FPS on your own device, with the same world and view.
- PerfLauncher does not contain Minecraft, does not bypass the licence, and has no cheats, ads or telemetry. You need your own Minecraft APK and your own Microsoft account.
- Not affiliated with Mojang Studios or Microsoft.

## Licence

PerfLauncher is Apache-2.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). The six performance resource packs and the Wings cosmetic pack are CC0-1.0. The Wings pack's `entity/player.entity.json` is based on the `player.entity.json` sample from Mojang/bedrock-samples.
