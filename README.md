# PerfLauncher

Android app and Windows PC companion app for your own Minecraft (Bedrock),
with 21 client-side resource packs built in: 6 core performance packs, 12 new
performance packs and 3 custom look packs. No ads, no telemetry, no account
login, no game files changed.

## Download (release v1.3.0)

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| [PerfLauncher-1.4.0-arm64.apk](../../releases/download/v1.3.0/PerfLauncher-1.4.0-arm64.apk) | Android app 1.4.0 (versionCode 62561675), arm64-v8a, signed release APK, **Inject client** button | 23,197,809 bytes | `824d75eb833e2bcc4a0e70e83f62f2c159ba511e6b47e85a28a8c9eb3cb237ab` |
| [PerfLauncherPC-1.11.0-win-x64.exe](../../releases/download/v1.3.0/PerfLauncherPC-1.11.0-win-x64.exe) | Windows PC companion app 1.11.0, .NET 8 single-file host, **Inject client** button, new GUI | 903,756 bytes | `164533bcc150f21d51bc66cc93a1ffd9f653a525fdc6e35fedc3099fc50fa910` |

All 21 packs are bundled inside both apps; you do not need to install them by
hand. The 6 core packs start ON; the 15 new packs start OFF. There are no
cosmetics in this release: no wings pack and no profile badge. This repository
stores only the README, NOTICE, LICENSE and the release downloads; no
Minecraft files and no third-party APKs are here.

## New in this release: Inject client (Android 1.4.0, Windows PC 1.11.0)

Both apps now have a one-click **Inject client** button. It turns the whole
PerfLauncher client on, loads it into Bedrock, and starts the game.

### Android 1.4.0

- New **Inject client** button on the Home screen, under the title row, with a
  bolt icon and filled with your theme colour. It is also in the small launch
  menu next to Launch.
- One tap turns all 18 performance packs ON and the FPS unlocker ON. The 3
  custom look packs keep your own choice.
- It writes `(user) inject client: ...` to the launch log, shows a short
  message, then runs the normal launch. At launch the launcher loads the
  PerfLauncher runtime into the Bedrock process (Preloader client modules,
  inbuilt mods, the FPS unlocker table and the 21 packs). That is the whole
  client, loaded into Bedrock with one tap.
- The normal **Launch** button still starts the game with your current
  switches and changes no switches.
- 1.4.0 installs as an update over 1.3.0 (same package id and signing key,
  your settings stay).

### Windows PC 1.11.0

- New **Inject client** button on the Home hero, next to **Launch game**. The
  old Data folder button moved to an **Open folder** link on the Bedrock
  Edition apps card.
- One click turns all 18 performance packs ON (the 3 custom look packs keep
  your own choice), applies the whole pack set to every ready data folder,
  starts the first Bedrock app that can run, then loads the bundled client
  helper `PerfClient.dll` into the Minecraft process.
- `PerfClient.dll` is built from `native/PerfClient.c` (in the source) and is
  embedded in the .exe. The app unpacks it to
  `%LOCALAPPDATA%\PerfLauncherPC\client\PerfClient.dll`. The helper only asks
  Windows for more CPU attention for the game:
  - sets the Minecraft process priority to High,
  - turns off power throttling (EcoQoS) for that process,
  - requests a 1 ms system timer for smoother frame pacing.
- The helper does not read or change game memory, game files, gameplay,
  accounts, anti-cheat or the Store licence check. The log shows
  `Client inject: ...` lines and which of the three settings worked. If
  Windows blocks the helper, the log names the error and the game still
  starts with the packs applied.
- The Licence Agreement is now version 1.1 and describes Inject client and
  `PerfClient.dll`. It is shown once after this update; `settings.json` stays.

### Not tested yet

The Inject client buttons and the real injection were built and checked as
files only. They were not run on a phone or on Windows, and no game process
was available, so any effect on FPS is not measured. If Windows reports that
the game process cannot be opened, run PerfLauncher PC as administrator.

### Windows PC 1.10.0: new look (kept in 1.11.0)

- **Left sidebar**: Home / Performance / Switcher / Log navigation, themed
  brand mark and a "Stays on this PC" card with the current theme colour.
- **Home hero**: gradient banner with a lightning emblem, aurora orbs, grid
  and light sweep. Now with "Inject client" and "Launch game".
- **Performance page**: Quick set card with a live "n of 21 packs on"
  summary; packs grouped under Core (6, default ON), Extra (12, default OFF)
  and Custom look (3, default OFF), with On/Off state pills and switches.
- **Theme colour**: 14 presets and **More colours...**, saved as
  `accentColor` in `%LOCALAPPDATA%\PerfLauncherPC\settings.json`. Buttons,
  cards, tabs, switches and tags follow it.
- **Look**: glass cards, dark Explorer scrollbars, rounded Windows 11 corners.

### Android 1.3.0 mega update (kept in 1.4.0)

- Theme colour now drives the aurora orbs, the Launch button and the Home
  title on Android (shades of the picked colour only).
- 3 custom look packs (default OFF, original CC0 art): **Aurora Sky**
  (aurora clouds and starry end sky), **Neon Sun and Moon** (neon sun and
  moon phases) and **Neon Glint** (neon prism glint on enchanted items and
  armour).
- 12 extra performance packs (default OFF, CC0, transparent textures only):
  No-clouds, No-sun, No-moon, No-end-sky, No-end-flash, No-cracks,
  No-pumpkin-blur, No-nausea-overlay, No-beacon-beam, No-crystal-beam,
  No-guardian-beam and No-book-shadow. None has a flipbook file or a
  particles folder, so block animations and particles stay on.
- Quick set (**All packs ON / All packs OFF**) covers all 21 packs.
- All cosmetics stay removed. The upgrade cleanup still deletes the old wings
  pack folder `bedrock_cosmetic_wings` and its entry in
  `global_resource_packs.json` in each game data folder the app manages.
- Kept unchanged: the 6 core performance packs, FPS unlocker table, Switcher
  and Launch check. No new permissions, no ads, no telemetry, no background
  network calls.

## Android install

1. Open the APK link above on the phone and download
   `PerfLauncher-1.4.0-arm64.apk`.
2. Install it. Android may ask to allow installs from the browser. It is
   signed with the PerfLauncher release key, so 1.4.0 installs over older
   versions as an update.
3. Open PerfLauncher. On first run you get a setup console and the Licence
   Agreement.
4. Import your own Minecraft APK, pick your theme colour in Settings, select
   the packs you want on the Perf tab.
5. Tap **Inject client** on the Home screen to turn all 18 performance packs
   and the FPS unlocker ON and start Bedrock with the whole client loaded, or
   tap **Launch** to start with your current switches. The old wings pack is
   deleted from your version data at launch.

## Windows PC

1. Download `PerfLauncherPC-1.11.0-win-x64.exe` and run it. It needs the
   .NET 8 Desktop Runtime x64 (free from Microsoft).
2. First launch opens a setup console and the Licence Agreement (version
   1.1). Agree to continue.
3. On the Home page pick your theme colour or tune packs on the Performance
   page.
4. Press **Inject client** to turn all 18 performance packs ON, start the game
   and load `PerfClient.dll` into it, or press **Launch game** to start with
   your current switches. The old wings pack is deleted from your data folder
   at launch.

## Limits and honest notes

- Built offline and signed with the user's own signing key. Not tested on a
  phone, on Windows or in Minecraft by the builder. The Inject client buttons,
  the Android Home layout change, the Windows DLL injection and the PC 1.10.0
  GUI were not run or viewed on a screen. The 3 custom look packs and the 12
  new packs in Minecraft were not viewed either.
- The launcher helps install client-side resource packs. It does not change
  your Minecraft account, licence, gameplay or game files.
- On Windows, Inject client uses standard Windows calls to load `PerfClient.dll`
  into the Minecraft process (OpenProcess, VirtualAllocEx,
  CreateRemoteThread, LoadLibraryW). Some antivirus software may flag that.
  The helper only sets the process priority to High, turns off power
  throttling for the process and requests a 1 ms timer. If Windows blocks it,
  the log says why and the game still starts with the packs applied.
- No FPS gain is claimed. FPS depends on your device, world and settings.
- Builds are checked as files: version, signature, zipalign, embedded pack
  files and helper DLL, strings and SHA-256. The 1.4.0 APK and the 1.11.0 EXE
  contain all 21 pack folders, no cosmetics assets and no flipbook or
  particle files in the 15 new packs.
- Always compare the SHA-256 of your download with the table above.

## Legal

- LICENSE and NOTICE in this repository keep the attribution and licence terms
  of the original projects (the Apache-2.0 launcher and its licensors, and the
  projects it builds on).
- PerfLauncher is not the original launcher and is not affiliated with it.
- Minecraft is a trademark of Mojang Synergies AB. This project is not
  affiliated with Mojang or Microsoft.
