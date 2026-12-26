# PerfLauncher

Android app and Windows PC companion app for your own Minecraft (Bedrock),
with 21 client-side resource packs built in: 6 core performance packs, 12 new
performance packs and 3 custom look packs. No ads, no telemetry, no account
login, no game files changed.

## Download (release v1.3.0)

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| [PerfLauncher-1.3.0-arm64.apk](../../releases/download/v1.3.0/PerfLauncher-1.3.0-arm64.apk) | Android app 1.3.0 (versionCode 62542486), arm64-v8a, signed release APK | 23,197,809 bytes | `fce3679af2fb606ba8a2109ddfc234e0a783dd37c8cceaf5008655c57853d477` |
| [PerfLauncherPC-1.10.0-win-x64.exe](../../releases/download/v1.3.0/PerfLauncherPC-1.10.0-win-x64.exe) | Windows PC companion app 1.10.0, new GUI, .NET 8 single-file host | 816,204 bytes | `2b375d33b241e926cb152e5c9673ca9a9ef44bb55b301f0ad02f697f6d9f1605` |

All 21 packs are bundled inside both apps; you do not need to install them by
hand. The 6 core packs start ON; the 15 new packs start OFF. There are no
cosmetics in this release: no wings pack and no profile badge. This repository
stores only the README, NOTICE, LICENSE and the release downloads; no
Minecraft files and no third-party APKs are here.

## New in this release

### Windows PC 1.10.0: new look

The Windows companion app has a new desktop look. Android stays at 1.3.0. The
21 packs, the Switcher logic, the settings and the local-only behaviour do not
change.
- **Left sidebar**: themed brand mark, Home / Performance / Switcher / Log
  navigation with an accent rail and icon tiles, and a "Stays on this PC"
  card that shows the current theme colour. The old top tab bar is gone.
- **Home hero**: larger gradient banner with a lightning emblem on orbit
  rings, drifting aurora orbs, a soft grid and light sweep. "Launch game" and
  "Data folder" sit under the title; the sign-in tip is below them. All of it
  follows the picked theme colour.
- **Home cards**: Performance shows the live "Packs active" count. Switcher
  has "Textures only" and "No shaders" tags. Theme colour shows the hex value
  beside its header. Bedrock Edition apps has cleaner state and path text.
- **Performance page**: the Quick set card is accent tinted and shows a live
  "n of 21 packs on" summary. The packs are grouped under Core performance
  packs (6, default ON), Extra performance packs (12, default OFF) and Custom
  look packs (3, default OFF), each with a count tag. Every pack card has an
  icon chip, an On/Off state pill and the switch on the title row.
- **Switcher page**: page header, accent-tinted action card with the convert
  button and shader warning, then a Conversion report console.
- **Log page**: Copy log and Clear log moved into the page header; the
  console fills the rest of the page.
- **Look**: deep gradient backdrop with soft accent glows and a faint dot
  grid, rounded cards with glass sheen, dark Explorer scrollbars where
  Windows supports them, rounded window corners on Windows 11, and a Licence
  Agreement header that follows the theme colour.
- **Theme colour** stays on the Home page: 14 presets and **More colours...**
  (Windows colour dialog). The pick is saved in
  `%LOCALAPPDATA%\PerfLauncherPC\settings.json` (`accentColor`) and used at
  the next start.
- PC 1.10.0 needs the free Microsoft .NET 8 Desktop Runtime x64 and installs
  over 1.9.x in the same folder; `settings.json` stays.

### Android 1.3.0 (and PC 1.9.0): mega update and theme colour

Theme colour:
- Android: the three aurora orbs, the Launch button and the Home title now use
  the theme colour you pick in Settings. Every shade comes from your pick; no
  fixed cyan or indigo.
- Windows PC: the **Theme colour** card (also in 1.10.0). Buttons, the hero
  card, cards, tabs, switches and tags follow it. Emerald is still the default.
- The 1.2.2 new look stays and now follows your theme colour.

3 custom look packs (default OFF, original CC0 art):
- **Aurora Sky**: aurora clouds and a dark starry end sky.
- **Neon Sun and Moon**: neon sun and neon moon phases.
- **Neon Glint**: neon prism glint on enchanted items and armour.

12 new performance packs (default OFF, CC0, transparent textures only):
No-clouds, No-sun, No-moon, No-end-sky, No-end-flash, No-cracks,
No-pumpkin-blur, No-nausea-overlay, No-beacon-beam, No-crystal-beam,
No-guardian-beam and No-book-shadow.

None of the 15 new packs has a flipbook file or a particles folder, so block
animations and particles stay exactly as in vanilla. All 15 are made of
transparent textures of the vanilla size.

Other changes:
- Quick set (**All packs ON / All packs OFF**) now covers all 21 packs.
- The Perf page has a **Custom look packs** section for the 3 look packs.
- All cosmetics stay removed. The upgrade cleanup still deletes the old wings
  pack folder `bedrock_cosmetic_wings` and its entry in
  `global_resource_packs.json` in each game data folder the app manages.
- Kept unchanged: the 6 core performance packs, FPS unlocker table, Switcher
  and Launch check.
- No new permissions, no ads, no telemetry, no background network calls.

### Version notes

- Android 1.3.0 (versionCode 62542486) installs as an update over 1.2.x and
  older; same package id and signing key, your settings stay. The 15 new packs
  start OFF.
- Windows PC 1.10.0 needs the free Microsoft .NET 8 Desktop Runtime x64 and
  installs over 1.9.x in the same folder.

## Android install

1. Open the APK link above on the phone and download
   `PerfLauncher-1.3.0-arm64.apk`.
2. Install it. Android may ask to allow installs from the browser. It is
   signed with the PerfLauncher release key, so 1.3.0 installs over older
   versions as an update.
3. Open PerfLauncher. On first run you get a setup console and the Licence
   Agreement.
4. Import your own Minecraft APK, pick your theme colour in Settings, select
   the packs you want on the Perf tab, then press Launch. The old wings pack is
   deleted from your version data at launch.

## Windows PC

1. Download `PerfLauncherPC-1.10.0-win-x64.exe` and run it. It needs the
   .NET 8 Desktop Runtime x64 (free from Microsoft).
2. First launch opens a setup console and the Licence Agreement.
3. On the Home page pick your theme colour. On the Performance page choose the
   packs you want, then press Launch game. The old wings pack is deleted from
   your data folder at Launch.

## Limits and honest notes

- Built offline and signed with the user's own signing key. Not tested on a
  phone, on Windows or in Minecraft by the builder. The PC 1.10.0 GUI was not
  viewed on a Windows PC. The Android theme-colour look, the 3 custom look
  packs and the 12 new packs in Minecraft were not viewed on a screen either.
- The launcher helps install client-side resource packs. It does not change
  your Minecraft account, licence, gameplay or game files.
- No FPS gain is claimed. FPS depends on your device, world and settings.
- Builds are checked as files: version, signature, zipalign, embedded pack
  files, strings and SHA-256. The 1.3.0 APK and the 1.10.0 EXE contain 21 pack
  folders (all hidden by default except the 6 core packs), no cosmetics assets
  and no flipbook or particle files in the 15 new packs.
- Always compare the SHA-256 of your download with the table above.

## Legal

- LICENSE and NOTICE in this repository keep the attribution and licence terms
  of the original projects (the Apache-2.0 launcher and its licensors, and the
  projects it builds on).
- PerfLauncher is not the original launcher and is not affiliated with it.
- Minecraft is a trademark of Mojang Synergies AB. This project is not
  affiliated with Mojang or Microsoft.
