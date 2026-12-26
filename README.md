# PerfLauncher

Android app and Windows PC companion app for your own Minecraft (Bedrock),
with 21 client-side resource packs built in: 6 core performance packs, 12 new
performance packs and 3 custom look packs. No ads, no telemetry, no account
login, no game files changed.

## Download (release v1.3.0)

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| [PerfLauncher-1.5.2-arm64.apk](../../releases/download/v1.3.0/PerfLauncher-1.5.2-arm64.apk) | Android app 1.5.2 (versionCode 62569373), arm64-v8a, signed release APK, **Inject client** into the open game, Licence Agreement on every start, own Accept sound | 23,201,905 bytes | `5e62468c5809d03886206581f34dc1b0376e4902f880b3a0408a07803671f59f` |
| [PerfLauncherPC-1.15.0-win-x64.exe](../../releases/download/v1.3.0/PerfLauncherPC-1.15.0-win-x64.exe) | Windows PC companion app 1.15.0, .NET 8 single-file host, **Inject client** into the open game, setup console and Licence Agreement on every start, own Accept sound, main launcher fixes | 1,198,156 bytes | `0c27c142915c4f1b80ccec3dcadbfdc76086f70203f8da7ac122801aa3db2c3c` |

All 21 packs are bundled inside both apps; you do not need to install them by
hand. The 6 core packs start ON; the 15 new packs start OFF. There are no
cosmetics in this release: no wings pack and no profile badge. This repository
stores only the README, NOTICE, LICENSE and the release downloads; no
Minecraft files and no third-party APKs are here. No song is inside the apps.

## New in this release: own Accept sound and Licence Agreement on every start

Both apps now ask you to accept the Licence Agreement on every start, and both
can play your own sound file when you tap Accept. No copyrighted song is
bundled. You add your own audio file yourself.

### Android 1.5.2

- **Licence Agreement on every start**: tick "I have read the Licence
  Agreement and I agree to it." and tap **Accept** to open the launcher;
  **Exit** closes the app.
- **Own Accept sound**: at start the app creates the folder
  `Android/data/org.levimc.launcher/files/` and puts a small guide file
  `PUT accept.mp3 HERE.txt` inside it. Copy your own sound file into that
  folder, rename it to `accept.mp3` (`.wav`, `.ogg` and `.m4a` also work), and
  it plays when you tap Accept. Without that file, no sound plays. On Android
  11 and newer the built-in Files app hides `Android/data`; use an app like
  ZArchiver or a USB cable to copy the file.
- **Inject client (from 1.5.0, unchanged)**: new **Inject client** button on
  the Home screen, under the title row, with a bolt icon and filled with your
  theme colour. It is also in the small launch menu next to Launch. **Open
  the game first.** If the game is not open, a message asks you to open
  Minecraft first and nothing starts. If the game is open, one tap turns all
  18 performance packs ON and the FPS unlocker ON (the 3 custom look packs
  keep your own choice), writes `(user) inject client: ...` to the launch log,
  applies the packs to the running game's data folders, configures the FPS
  unlocker live through the loaded native library, makes the client overlay
  services active, and then takes you back to the running game. The game
  keeps its original state. Because Minecraft runs inside PerfLauncher, the
  Preloader runtime and your native mods are already in the running game.
- **Open launcher** action on the game notification (foreground mode): opens
  the launcher Home while the game stays open, so you can tap **Inject
  client**. The notification itself still takes you back to the game.
- 1.5.2 installs as an update over 1.5.0 and older (same package id and
  signing key, your settings stay).

### Windows PC 1.15.0

- **Setup console and Licence Agreement on every start**: each launch shows
  the black setup console window (progress bars), then the Licence Agreement
  window (version 1.3). The launcher opens only after you tick the box and
  click **Agree and open launcher**. **Decline and exit** closes the app. The
  accepted version is still saved in `settings.json`, but it no longer skips
  these windows.
- **Own Accept sound**: put your own sound file in the **same folder as
  `PerfLauncherPC.exe`** and rename it to `accept.mp3` (`accept.wav` also
  works; `%LOCALAPPDATA%\PerfLauncherPC\accept.mp3` also works). It plays
  when you click **Agree and open launcher**. If no file is there, the short
  original 3.2 s rock-style jingle embedded in the app plays. No copyrighted
  song is bundled.
- **Kept from 1.14.0 / 1.14.1**: left sidebar fixed (removed the window
  compositing and wrong backdrop shift that drew large hero text over the
  sidebar tabs; the Switcher and Log tabs are visible again); the sidebar
  grows with the Windows display scale (244 px at 100%, 305 px at 125%,
  366 px at 150%) so "PerfLauncher" no longer breaks over two lines; the hero
  buttons size to their text so "Launch game" is no longer cut to
  "Launch ga..."; hero artwork stays in its own 250 px right column; the
  start window is clamped to the desktop work area so it fits small screens;
  hero art is cached in a bitmap; long data folder paths are shortened in the
  middle with the full path in the tooltip; bright theme colours use dark
  text; theme dots are 32 px.
- Not viewed on a Windows screen and not heard: these builds were checked as
  files only. Please check the licence screens and the Accept sound on your
  PC.

### Windows PC 1.12.0: Inject client into the open game (kept in 1.15.0)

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
- 1.15.0 installs over older versions in the same folder and `settings.json`
  stays.

### Not tested yet

The Inject client buttons, the return-to-game step, the new notification
action and the real injection were built and checked as files only. They were
not run on a phone or on Windows, and no game process was available, so any
effect on FPS is not measured. The every-start licence screens, the Accept
sound file lookup and playback, and the PC 1.13.0 to 1.15.0 main launcher
fixes were also checked as files only: the screens were not viewed and no
sound was heard. If Windows reports that the game process cannot be opened,
run PerfLauncher PC as administrator.

### Windows PC 1.10.0 look (kept in 1.15.0)

- Left sidebar with Home / Performance / Switcher / Log navigation; hero banner
  with lightning emblem and aurora orbs; grouped Core (6, default ON), Extra
  (12, default OFF) and Custom look (3, default OFF) pack sections with On/Off
  pills; Theme colour card (14 presets + More colours...); glass cards, dark
  Explorer scrollbars and rounded Windows 11 corners.

### Android 1.3.0 mega update (kept in 1.5.2)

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
   `PerfLauncher-1.5.2-arm64.apk`.
2. Install it. Android may ask to allow installs from the browser. It is
   signed with the PerfLauncher release key, so it installs over older
   versions as an update.
3. Open PerfLauncher once, then close it. The app makes the folder
   `Android/data/org.levimc.launcher/files/` with the guide file
   `PUT accept.mp3 HERE.txt` inside it.
4. Copy your own sound file into that folder and rename it to `accept.mp3`.
   Use an app like ZArchiver or a USB cable if the built-in Files app hides
   `Android/data`.
5. Open PerfLauncher. Tick the Licence Agreement box and tap **Accept**; your
   song plays. Import your own Minecraft APK, pick your theme colour in
   Settings, select the packs you want on the Perf tab.
6. Tap **Launch** to start the game.
7. While the game is open, pull down the notification and tap **Open
   launcher** (the game stays open in the background), then tap **Inject
   client** on the launcher Home. The client is injected into the running game
   and you go back to it. The game notification itself also returns to the
   game.

## Windows PC

1. Download `PerfLauncherPC-1.15.0-win-x64.exe` and run it. It needs the
   .NET 8 Desktop Runtime x64 (free from Microsoft).
2. Put your own sound file in the same folder as the EXE and rename it to
   `accept.mp3` (optional; without it the embedded original jingle plays).
3. Every start shows the setup console (black progress window), then the
   Licence Agreement window (version 1.3). Tick the box and click **Agree and
   open launcher** to continue; your song plays. Decline and exit closes the
   app.
4. On the Home page pick your theme colour or tune packs on the Performance
   page.
5. Open Minecraft for Windows from the Microsoft Store or the Start menu.
6. While Minecraft is open, switch to PerfLauncher PC and press **Inject
   client**. It turns all 18 performance packs ON, applies the packs, loads
   `PerfClient.dll` into the running game and switches back to the Minecraft
   window. If Minecraft is not open, the app asks you to open it first.

## Limits and honest notes

- Built offline and signed with the user's own signing key. Not tested on a
  phone, on Windows or in Minecraft by the builder. The Inject client buttons,
  the return-to-game step, the "Open launcher" notification action, the live
  FPS unlocker call on Android, the Windows DLL injection and the window-to-
  front call were not run or viewed on a screen. The 3 custom look packs and
  the 12 new packs in Minecraft were not viewed either. The licence screens,
  the own-sound lookup and the PC main launcher fixes were not viewed or
  heard on a device either.
- The apps contain no copyrighted song. The PC app has an original jingle
  made for it; the Android app has no built-in sound. Your own `accept.mp3`
  file, if you add one, plays when you accept.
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
  files, helper DLL and sound code, strings and SHA-256. Both apps contain
  all 21 pack folders, no cosmetics assets and no flipbook or particle files
  in the 15 new packs.
- Always compare the SHA-256 of your download with the table above.

## Legal

- LICENSE and NOTICE in this repository keep the attribution and licence terms
  of the original projects (the Apache-2.0 launcher and its licensors, and the
  projects it builds on).
- PerfLauncher is not the original launcher and is not affiliated with it.
- Minecraft is a trademark of Mojang Synergies AB. This project is not
  affiliated with Mojang or Microsoft.
