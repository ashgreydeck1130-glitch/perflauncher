# PerfLauncher

Android app and Windows PC companion app for your own Minecraft (Bedrock), with six client-side performance resource packs built in. No ads, no telemetry, no account login, no game files changed.

## Download (release v1.2.2)

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| [PerfLauncher-1.2.2-arm64.apk](../../releases/download/v1.2.2/PerfLauncher-1.2.2-arm64.apk) | Android app 1.2.2 (versionCode 62535516), arm64-v8a, signed release APK | 22,977,836 bytes | `6cb6979259cdc01f17771e74118701029c1f316dc636b716a630ef1266342a16` |
| [PerfLauncherPC-1.8.2-win-x64.exe](../../releases/download/v1.2.2/PerfLauncherPC-1.8.2-win-x64.exe) | Windows PC companion app 1.8.2, .NET 8 single-file host | 569,930 bytes | `6302e7818e2fc9fd64302a83d74b48afca2ea42ea7b0038455d5a42e49e873eb` |

The six performance resource packs (FPS, No Animations, No Particles, No Plants, No Weather, No Glint) are bundled inside both apps. You do not need to install them by hand. There are no cosmetics in this release: no wings pack and no profile badge. This repository stores only the README, NOTICE, LICENSE and the release downloads; no Minecraft files and no third-party APKs are here.

## New in this release: cooler look (Android 1.2.2, Windows PC 1.8.2)

- Android: animated aurora backdrop on the Home screen with a deep space gradient, three drifting glow orbs (emerald, cyan, indigo) and twinkling stars; translucent glass cards with a glowing accent edge; neon gradient Launch button with a bright glass edge; gradient Home title with a soft glow; deeper space-black dark theme.
- Windows PC: glass cards with a top highlight and corner glow; animated hero card with a faint tech grid, three glow orbs, a sliding light sweep and rising sparks; neon gradient buttons with a halo; glowing switches; gradient tabs and tags; hatched top bar with a brighter moving streak.
- All cosmetics stay removed. The upgrade cleanup still deletes the old wings pack folder `bedrock_cosmetic_wings` and its entry in `global_resource_packs.json` in each game data folder the app manages.
- Kept unchanged: the six performance packs, Quick set (All packs ON / All packs OFF), FPS unlocker table, Switcher and Launch check.
- No new permissions, no ads, no telemetry, no background network calls.

### Version notes

- Android 1.2.2 (versionCode 62535516) installs as an update over 1.2.1, 1.2.0 and older; same package id and signing key, your settings stay.
- Windows PC 1.8.2 needs the free Microsoft .NET 8 Desktop Runtime x64.

## Android install

1. Open the APK link above on the phone and download `PerfLauncher-1.2.2-arm64.apk`.
2. Install it. Android may ask to allow installs from the browser. It is signed with the PerfLauncher release key, so 1.2.2 installs over older versions as an update.
3. Open PerfLauncher. On first run you get a setup console and the Licence Agreement.
4. Choose Minecraft, select the performance packs you want, then press Launch. The old wings pack is deleted from your version data at this launch.

## Windows PC

1. Download `PerfLauncherPC-1.8.2-win-x64.exe` and run it. It needs the .NET 8 Desktop Runtime x64 (free from Microsoft).
2. First launch opens a setup console and the Licence Agreement.
3. Point it at your Minecraft 1.21.x installation, choose the performance packs you want, then press Launch. The old wings pack is deleted from your data folder at Launch.

## Limits and honest notes

- Built offline and signed with the user's own signing key. Not tested on a phone, on Windows or in Minecraft by the builder. The new look was not viewed on a phone or on Windows.
- The launcher helps install client-side resource packs. It does not change your Minecraft account, licence, gameplay or game files.
- No FPS gain is claimed. FPS depends on your device, world and settings.
- Builds are checked as files: version, signature, zipalign, embedded pack files, strings and SHA-256. The 1.2.2 APK and 1.8.2 EXE contain no cosmetics assets and no cosmetics settings UI; only the legacy cleanup strings remain. The new GUI code is present in both builds (checked in the APK and EXE files), but the GUI was not viewed on a screen by the builder.
- Always compare the SHA-256 of your download with the table above.

## Legal

- LICENSE and NOTICE in this repository keep the attribution and licence terms of the original projects (LeviLauncher and its licensors, and the projects it builds on).
- PerfLauncher is not the original LeviLauncher and is not affiliated with it.
- Minecraft is a trademark of Mojang Synergies AB. This project is not affiliated with Mojang or Microsoft.
