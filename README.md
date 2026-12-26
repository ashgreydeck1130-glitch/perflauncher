# PerfLauncher

Android app and Windows PC companion app for your own Minecraft (Bedrock),
with 21 client-side resource packs built in: 6 core performance packs, 12 new
performance packs and 3 custom look packs. No ads, no telemetry, no account
login, no game files changed.

## Download (release v1.3.0)

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| [PerfLauncher-1.5.0-arm64.apk](../../releases/download/v1.3.0/PerfLauncher-1.5.0-arm64.apk) | Android app 1.5.0 (versionCode 62563273), arm64-v8a, signed release APK, **Inject client** into the open game | 23,201,905 bytes | `2b03ba4de60888f43c99bffc46d3f3d7816dfc9e0e59b631d84ebff3ab09a9d2` |
| [PerfLauncherPC-1.14.1-win-x64.exe](../../releases/download/v1.3.0/PerfLauncherPC-1.14.1-win-x64.exe) | Windows PC companion app 1.14.1, .NET 8 single-file host, **Inject client** into the open game, setup console and Licence Agreement on every start, Accept sound, main launcher fixes | 1,196,620 bytes | `9073c9e376566cc2f6eb9d9ba2ecaf30b9f8b29f41244d687ac6ceb6a9cb2dbb` |

All 21 packs are bundled inside both apps; you do not need to install them by
hand. The 6 core packs start ON; the 15 new packs start OFF. There are no
cosmetics in this release: no wings pack and no profile badge. This repository
stores only the README, NOTICE, LICENSE and the release downloads; no
Minecraft files and no third-party APKs are here.

## New in this release: Inject client works on the open game

**Open the game first.** If Minecraft is closed, **Inject client** does not
start it; it tells you to open the game first. When the game is open, one
click turns the whole client on, injects it into the running game and takes
you back to it.

### Android 1.5.0

- New **Inject client** button on the Home screen, under the title row, with a
  bolt icon and filled with your theme colour. It is also in the small launch
  menu next to Launch.
- If the game is not open: a message asks you to open Minecraft first. Nothing
  starts.
- If the game is open: one tap turns all 18 performance packs ON and the FPS
  unlocker ON (the 3 custom look packs keep your own choice), writes
  `(user) inject client: ...` to the launch log, applies the packs to the
  running game's data folders, configures the FPS unlocker live through the
  loaded native library, makes the client overlay services active, and then
  takes you back to the running game. The game keeps its original state.
- Because Minecraft runs inside PerfLauncher, the Preloader runtime and your
  native mods are already in the running game. The injection switches the
  whole performance client on and returns you to it.
- New **Open launcher** action on the game notification (foreground mode):
  it opens the launcher Home while the game stays open, so you can tap
  **Inject client**. The notification itself still takes you back to the game.
- 1.5.0 installs as an update over 1.4.0 (same package id and signing key,
  your settings stay).

### Windows PC 1.14.1 fixes (main launcher)

Version 1.14.1 makes the setup console and Licence Agreement show on every
start. Version 1.14.0 fixed the left sidebar and added the Accept sound:

- **Setup console and Licence Agreement on every start (1.14.1)**: each
  launch shows the black setup console window (progress bars), then the
  Licence Agreement window (version 1.3). The launcher opens only after you
  tick the box and click **Agree and open launcher** (the Accept sound plays).
  **Decline and exit** closes the app. The accepted version is still saved in
  `settings.json`, but it no longer skips these windows.
- **Left sidebar fixed**: removed the window compositing and the wrong
  backdrop shift added in 1.13.0. They drew large hero text over the sidebar
  tabs. The Switcher and Log tabs are visible again.
- **Display scaling**: the sidebar now grows with the Windows display scale
  (244 px at 100%, 305 px at 125%, 366 px at 150%), so "PerfLauncher" no
  longer breaks over two lines. The hero buttons size to their text and icon
  with the current font, so "Launch game" is no longer cut to "Launch ga...".
- **Sound on Accept**: clicking **Agree and open launcher** plays a short
  original 3.2 s rock-style jingle embedded in the app (`accept.wav`, 282,284
  bytes, works offline). It is an original tune made for this app. It is not
  the YouTube song "Demon Shot" from "Goddess Drunk Reflex": that song is
  copyrighted and is not downloaded or bundled here.
- **Kept from 1.13.0**: hero artwork stays in its own 250 px right column
  (text never runs under it); start window is clamped to the desktop work
  area so it fits small screens (for example 1366 x 768); hero art is cached
  in a bitmap and the animation runs only while Home is visible; long data
  folder paths are shortened in the middle with the full path in the tooltip;
  bright theme colours use dark text on buttons and emblems; icon chips are
  brighter and theme dots are 32 px.
- Not viewed on a Windows screen and not heard: these fixes and the Accept
  sound were built and checked as files only. Please check the app on your PC
  and report anything that still looks or sounds wrong.

### Windows PC 1.12.0: Inject client into the open game (kept in 1.14.1)

- New **Inject client** button on the Home hero, next to **Launch game**. The
  old Data folder button is an **Open folder** link on the Bedrock Edition
  apps card.
- If Minecraft is not open: the log says to open Minecraft first. The game is
  not started.
- If Minecraft is open: one click turns all 18 performance packs ON (the 3
  custom look packs keep your own choice), applies the whole pack set to every
  ready data folder, loads the bundled client helper `PerfClient.dll` into the
  running Minecraft process, and brings the Minecraft window back to the front
  (restores it if it is minimized).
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
  Windows blocks the helper, the log names the error and the game keeps
  running.
- Pack files changed while the game is open show up when the world loads
  again or after a game restart.
- 1.14.1 installs over 1.14.0 / 1.13.0 / 1.12.0 in the same folder and
  `settings.json` stays.

### Not tested yet

The Inject client buttons, the return-to-game step, the new notification
action and the real injection were built and checked as files only. They were
not run on a phone or on Windows, and no game process was available, so any
effect on FPS is not measured. The Windows PC 1.13.0 to 1.14.1 fixes, the
start flow (setup console and Licence Agreement on every start) and the
Accept sound were also checked as files only: the window was not viewed on a
Windows screen and the sound was not heard. If Windows reports that the game
process cannot be opened, run PerfLauncher PC as administrator.

### Windows PC 1.10.0 look (kept in 1.14.1)

- Left sidebar with Home / Performance / Switcher / Log navigation; hero banner
  with lightning emblem and aurora orbs; grouped Core (6, default ON), Extra
  (12, default OFF) and Custom look (3, default OFF) pack sections with On/Off
  pills; Theme colour card (14 presets + More colours...); glass cards, dark
  Explorer scrollbars and rounded Windows 11 corners.

### Android 1.3.0 mega update (kept in 1.5.0)

- Theme colour drives the aurora orbs, the Launch button and the Home title.
- 3 custom look packs (default OFF, original CC0 art): **Aurora Sky**,
  **Neon Sun and Moon** and **Neon Glint**.
- 12 extra performance packs (default OFF, CC0, transparent textures only):
  No-clouds, No-sun, No-moon, No-end-sky, No-end-flash, No-cracks,
  No-pumpkin-blur, No-nausea-overlay, No-beacon-beam, No-crystal-beam,
  No-guardian-beam and No-book-shadow. None has a flipbook file or a
  particles folder, so block animations and particles stay on.
- Quick set (**All packs ON / All packs OFF**) covers all 21 packs. The old
  wings pack folder `bedrock_cosmetic_wings` and its UUID
  `d4f2a6b1-8c3e-4f5a-9b7d-1e2c3a4b5d6f` are removed from game data at launch.
- Kept unchanged: the 6 core performance packs, FPS unlocker table, Switcher
  and Launch check. No new permissions, no ads, no telemetry, no background
  network calls.

## Android install

1. Open the APK link above on the phone and download
   `PerfLauncher-1.5.0-arm64.apk`.
2. Install it. Android may ask to allow installs from the browser. It is
   signed with the PerfLauncher release key, so 1.5.0 installs over older
   versions as an update.
3. Open PerfLauncher. On first run you get a setup console and the Licence
   Agreement.
4. Import your own Minecraft APK, pick your theme colour in Settings, select
   the packs you want on the Perf tab.
5. Tap **Launch** to start the game.
6. While the game is open, pull down the notification and tap **Open
   launcher** (the game stays open in the background), then tap **Inject
   client** on the launcher Home. The client is injected into the running game
   and you go back to it. The game notification itself also returns to the
   game.

## Windows PC

1. Download `PerfLauncherPC-1.14.1-win-x64.exe` and run it. It needs the
   .NET 8 Desktop Runtime x64 (free from Microsoft).
2. Every start shows the setup console (black progress window), then the
   Licence Agreement window (version 1.3). Tick the box and click **Agree and
   open launcher** to continue; a short jingle plays. Decline and exit closes
   the app.
3. On the Home page pick your theme colour or tune packs on the Performance
   page.
4. Open Minecraft for Windows from the Microsoft Store or the Start menu.
5. While Minecraft is open, switch to PerfLauncher PC and press **Inject
   client**. It turns all 18 performance packs ON, applies the packs, loads
   `PerfClient.dll` into the running game and switches back to the Minecraft
   window. If Minecraft is not open, the app asks you to open it first.

## Limits and honest notes

- Built offline and signed with the user's own signing key. Not tested on a
  phone, on Windows or in Minecraft by the builder. The Inject client buttons,
  the return-to-game step, the "Open launcher" notification action, the live
  FPS unlocker call on Android, the Windows DLL injection and the window-to-
  front call were not run or viewed on a screen. The 3 custom look packs and
  the 12 new packs in Minecraft were not viewed either. The Windows PC
  1.13.0 to 1.14.1 main launcher fixes and the every-start console and
  Licence Agreement were not viewed on a Windows screen either, and the
  Accept jingle was not heard here.
- The Accept jingle is an original tune generated for this app. The song
  "Demon Shot" from "Goddess Drunk Reflex" is copyrighted; it is not
  downloaded from YouTube and not included.
- The launcher helps install client-side resource packs. It does not change
  your Minecraft account, licence, gameplay or game files.
- On Windows, Inject client uses standard Windows calls to load `PerfClient.dll`
  into the running Minecraft process (OpenProcess, VirtualAllocEx,
  CreateRemoteThread, LoadLibraryW) and brings the Minecraft window to the
  front (SetForegroundWindow). Some antivirus software may flag that. The
  helper only sets the process priority to High, turns off power throttling
  for the process and requests a 1 ms timer. If Windows blocks it, the log
  says why and the game keeps running.
- On Android, pack files written while the game is running may only show up
  when the world loads again. The FPS unlocker is applied live to the running
  game process.
- No FPS gain is claimed. FPS depends on your device, world and settings.
- Builds are checked as files: version, signature, zipalign, embedded pack
  files, helper DLL and sound file, strings and SHA-256. The 1.5.0 APK and the
  1.14.1 EXE contain all 21 pack folders, no cosmetics assets and no flipbook
  or particle files in the 15 new packs.
- Always compare the SHA-256 of your download with the table above.

## Legal

- LICENSE and NOTICE in this repository keep the attribution and licence terms
  of the original projects (the Apache-2.0 launcher and its licensors, and the
  projects it builds on).
- PerfLauncher is not the original launcher and is not affiliated with it.
- Minecraft is a trademark of Mojang Synergies AB. This project is not
  affiliated with Mojang or Microsoft.
