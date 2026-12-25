# PerfLauncher

Android app and Windows PC companion app for your own Minecraft (Bedrock), with six client-side performance resource packs built in. No ads, no telemetry, no account login, no game files changed.

## Download (release v1.2.1)

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| [PerfLauncher-1.2.1-arm64.apk](../../releases/download/v1.2.1/PerfLauncher-1.2.1-arm64.apk) | Android app 1.2.1 (versionCode 62534196), arm64-v8a, signed release APK | 22,977,836 bytes | `cce52b8a36f30c4b2dc5c968563be5b9afaf145265d43992f524bcb0aa1526b3` |
| [PerfLauncherPC-1.8.1-win-x64.exe](../../releases/download/v1.2.1/PerfLauncherPC-1.8.1-win-x64.exe) | Windows PC companion app 1.8.1, .NET 8 single-file host | 564,810 bytes | `42982893576ff42bd90b1eb234b433b40596f8661c7a1c6b172f2614b8bb7454` |

The six performance resource packs (FPS, No Animations, No Particles, No Plants, No Weather, No Glint) are bundled inside both apps. You do not need to install them by hand. There are no cosmetics in this release: no wings pack and no profile badge. This repository stores only the README, NOTICE, LICENSE and the release downloads; no Minecraft files and no third-party APKs are here.

## New in this release: all cosmetics removed (Android 1.2.1, Windows PC 1.8.1)

- The wings cosmetic resource pack and the launcher profile badges lowered game FPS, so they are removed completely from both apps: no wings assets, no badge or wings cards, chips or settings, and no cosmetic code.
- Upgrading removes the old wings pack folder `bedrock_cosmetic_wings` and its entry in `global_resource_packs.json` from each game data folder the app manages, so the old pack is not left active. The old pack was on by default in 1.2.0 / 1.8.0; if your FPS dropped after that update, install this build, open the app and launch the game once (or run Launch) to clear it.
- To clear it by hand: delete `resource_packs/bedrock_cosmetic_wings` in your Minecraft data folder, and remove the pack entry with id `d4f2a6b1-8c3e-4f5a-9b7d-1e2c3a4b5d6f` from `minecraftpe/global_resource_packs.json`.
- Kept unchanged: the six performance packs, Quick set (All packs ON / All packs OFF), FPS unlocker table, Switcher and Launch check.

### Version notes

- Android 1.2.1 (versionCode 62534196) installs as an update over 1.2.0 and older; same package id and signing key, your settings stay.
- Windows PC 1.8.1 needs the free Microsoft .NET 8 Desktop Runtime x64.

## Android install

1. Open the APK link above on the phone and download `PerfLauncher-1.2.1-arm64.apk`.
2. Install it. Android may ask to allow installs from the browser. It is signed with the PerfLauncher release key, so 1.2.1 installs over 1.2.0 and older as an update.
3. Open PerfLauncher. On first run you get a setup console and the Licence Agreement.
4. Choose Minecraft, select the performance packs you want, then press Launch. The old wings pack is deleted from your version data at this launch.

## Windows PC

1. Download `PerfLauncherPC-1.8.1-win-x64.exe` and run it. It needs the .NET 8 Desktop Runtime x64 (free from Microsoft).
2. First launch opens a setup console and the Licence Agreement.
3. Point it at your Minecraft 1.21.x installation, choose the performance packs you want, then press Launch. The old wings pack is deleted from your data folder at Launch.

## Limits and honest notes

- Built offline and signed with the user's own signing key. Not tested on a phone, on Windows or in Minecraft by the builder.
- The launcher helps install client-side resource packs. It does not change your Minecraft account, licence, gameplay or game files.
- No FPS gain is claimed. FPS depends on your device, world and settings.
- Builds are checked as files: version, signature, zipalign, embedded pack files, strings and SHA-256. The 1.2.1 APK and 1.8.1 EXE contain no cosmetics assets and no cosmetics settings UI; only the legacy cleanup strings remain.
- Always compare the SHA-256 of your download with the table above.

## Legal

- LICENSE and NOTICE in this repository keep the attribution and licence terms of the original projects (LeviLauncher and its licensors, and the projects it builds on).
- PerfLauncher is not the original LeviLauncher and is not affiliated with it.
- Minecraft is a trademark of Mojang Synergies AB. This project is not affiliated with Mojang or Microsoft.
