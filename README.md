# PerfLauncher

Android app and Windows PC companion app for your own Minecraft (Bedrock),
with 21 client-side resource packs built in: 6 core performance packs, 12 new
performance packs and 3 custom look packs. No ads, no telemetry, no account
login, no game files changed.

## Download (release v1.3.0)

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| [PerfLauncher-1.5.6-arm64.apk](../../releases/download/v1.3.0/PerfLauncher-1.5.6-arm64.apk) | Android app 1.5.6 (versionCode 62630332), arm64-v8a, signed release APK, **Inject client** fix, Licence Agreement on every start, own Accept sound loops and stops on Launch, **stronger RenderDragon visual stripping** | 23,201,905 bytes | `e582ef1fcef78065046e2a34625f6a21ef4f8b65005e679795ae8f703da70782` |
| [PerfLauncherPC-1.15.3-win-x64.exe](../../releases/download/v1.3.0/PerfLauncherPC-1.15.3-win-x64.exe) | Windows PC companion app 1.15.3, .NET 8 single-file host, **Inject client** into the open game, setup console and Licence Agreement on every start, own Accept sound loops and stops on Launch, **stronger RenderDragon visual stripping**, main launcher fixes | 1,200,716 bytes | `d7e64df007df3384bd45455f2e2545166552d3fd74ebe6452ca7e04eb1b69efa` |

All 21 packs are bundled inside both apps. The 6 core packs start ON; the 15
new packs start OFF. There are no cosmetics in this release: no wings pack
and no profile badge. This repository stores only README, NOTICE, LICENSE and
the release downloads; no Minecraft files and no third-party APKs are here.
No song is inside the apps.

## New in 1.5.6 / 1.15.3: more visual stripping, less hidden texture memory

- **What the default ON packs strip (RenderDragon)**:
  - **No-animation (ON, 1.0.1)**: the flipbook list is empty, so every
    vanilla animated block texture (water, lava, fire, portals, sea lantern,
    sculk, command blocks and more) shows a still frame.
  - **No-particles (ON, 1.0.1)**: all 194 vanilla particle effects are empty
    emitters (0 particles). Every particle texture is now a 1x1 transparent
    image, so particle texture memory drops to almost nothing.
  - **No-glint (ON, 1.0.1)**: both enchant glint textures are now 1x1
    transparent images, so enchanted items and armor draw no glint overlay
    and load less texture memory.
  - **Also ON by default**: No-plants (plant textures transparent), No-weather
    (rain and snow streaks transparent), FPS pack (slows animated textures;
    No-animation sits above it).
  - **Optional OFF packs**: No-clouds, No-sun, No-moon, No-end-sky,
    No-end-flash, No-cracks, No-pumpkin-blur, No-nausea-overlay,
    No-beacon-beam, No-crystal-beam, No-guardian-beam, No-book-shadow.
    Switch them on in Perf for more stripping. The 3 custom look packs stay
    OFF.
- **What a resource pack cannot change**: RenderDragon's own render targets,
  fog, lighting, shader effects and GPU buffer memory belong to the game
  engine. PerfLauncher does not patch the engine for these, so it does not
  claim a fixed memory or FPS number. The packs only remove what the resource
  pack system controls.
- Updated pack versions are 1.0.1, so the game takes the new files at the
  next Launch. No new permissions, no network calls.

## Accept sound: starts on Accept, loops, stops on Launch

- Tap **Accept** (Android) or click **Agree and open launcher** (Windows PC):
  your own `accept.mp3` starts playing. When it ends it starts again from the
  beginning. When you tap **Launch** (Android) or click **Launch game**
  (Windows PC) and the game starts, the sound stops.
- **Android**: your own `accept.mp3` (or `.wav`, `.ogg`, `.m4a`) in
  `Android/data/org.levimc.launcher/files/` repeats with
  `MediaPlayer.setLooping(true)` and stops with `stopAcceptSound()` before
  Minecraft starts. The app makes that folder and a guide file
  `PUT accept.mp3 HERE.txt` at start; put your file next to the note, not
  inside it. Without the file, no sound plays. On Android 11 and newer the
  built-in Files app hides `Android/data`; use an app like ZArchiver or a USB
  cable.
- **Windows PC**: put your own `accept.mp3` or `accept.wav` in the same folder
  as `PerfLauncherPC.exe`, or use
  `%LOCALAPPDATA%\PerfLauncherPC\accept.mp3`. When the sound stops, the app
  seeks to the start and plays it again (`StartAcceptLoopTimer`). When you
  click **Launch game**, `LicenseForm.StopAcceptSound()` stops the timer, the
  SoundPlayer loop and closes the MCI alias. Without your file the embedded
  original jingle plays, loops, and stops the same way.
- No copyrighted song is bundled.

## Android 1.5.3: Inject client fix (kept in 1.5.6)

- **How Inject client works**: open Minecraft from the **Launch** button in
  PerfLauncher. While it runs, open the game notification and tap **Open
  launcher**. The launcher Home opens with the game still running. Tap
  **Inject client**: it turns all 18 performance packs ON and the FPS
  unlocker ON (the 3 custom look packs keep your own choice), applies the
  packs to the running game, injects the client, and takes you back to the
  game. The client (Preloader runtime, inbuilt mods, FPS unlocker, packs)
  loads only into Minecraft started by PerfLauncher. Minecraft opened from the
  home screen or the Play Store is a different app; Android does not let
  PerfLauncher inject into it.
- **Game notification ON by default**: the Foreground service setting (which
  shows the game notification with the **Open launcher** action) is ON by
  default. You can turn it OFF in Settings at any time.
- **Help dialog**: if you tap **Inject client** when Minecraft was not started
  from PerfLauncher, a dialog explains this and offers **Launch game with
  client ON**, which starts Minecraft through PerfLauncher with the 18
  performance packs and the FPS unlocker ON (and stops the Accept sound).
- **Stronger running check**: the app also looks in its task list for the
  running game activity, and coming back to the game re-applies the client
  services.
- **Licence Agreement on every start**: tick the box and tap **Accept**;
  **Exit** closes the app.

## Windows PC 1.15.0 features (kept in 1.15.3)

- **Setup console and Licence Agreement on every start**: each launch shows
  the black setup console window (progress bars), then the Licence Agreement
  window (version 1.3). The launcher opens only after you tick the box and
  click **Agree and open launcher**. **Decline and exit** closes the app.
- **Inject client**: open Minecraft first, then press **Inject client**. It
  turns all 18 performance packs ON, applies them, loads `PerfClient.dll`
  into the running Minecraft process and switches back to the Minecraft
  window. The helper only sets the process priority to High, turns off power
  throttling for that process and requests a 1 ms system timer. It does not
  read or change game memory, game files, accounts, anti-cheat or the Store
  licence check.
- **Kept main launcher fixes**: left sidebar fixed (the Switcher and Log tabs
  are visible again); sidebar grows with the Windows display scale so
  "PerfLauncher" no longer wraps; hero buttons size to their text so
  "Launch game" is not cut; hero art stays in its own right column; the
  window fits small screens; long folder paths are shortened with the full
  path in the tooltip; bright theme colours use dark text; theme dots are
  32 px.

## Not tested yet

All features were built and checked as files only: the updated pack image
sizes, the sound loop and stop, the Inject client buttons, the
return-to-game step, the Android game notification and help dialog, the
licence screens, the sound file lookup and the PC launcher fixes. They were
not run on a phone, on Windows or in Minecraft here, and no FPS or memory
gain is measured. If Windows reports that the game process cannot be opened,
run PerfLauncher PC as administrator.

## Also included (from earlier versions)

- **Android**: theme colour drives the aurora orbs, Launch button and Home
  title; 3 custom look packs (Aurora Sky, Neon Sun and Moon, Neon Glint,
  default OFF, original CC0 art); 12 extra performance packs (No-clouds,
  No-sun, No-moon, No-end-sky, No-end-flash, No-cracks, No-pumpkin-blur,
  No-nausea-overlay, No-beacon-beam, No-crystal-beam, No-guardian-beam,
  No-book-shadow; default OFF, CC0, no flipbook or particle files); Quick set
  covers all 21 packs; old wings pack folder `bedrock_cosmetic_wings` and
  UUID `d4f2a6b1-8c3e-4f5a-9b7d-1e2c3a4b5d6f` are removed from game data at
  launch. No new permissions, no ads, no telemetry, no background network
  calls.
- **Windows PC**: left sidebar with Home / Performance / Switcher / Log,
  themed hero banner, grouped Core / Extra / Custom look pack sections,
  Theme colour card (14 presets + More colours...), glass cards, dark
  Explorer scrollbars and rounded Windows 11 corners.

## How to use

**Android**

1. Download and install `PerfLauncher-1.5.6-arm64.apk` (update over older
   versions; your settings stay).
2. Open PerfLauncher once, then close it. Copy your own `accept.mp3` into
   `Android/data/org.levimc.launcher/files/` if you want your own Accept
   sound.
3. Open PerfLauncher. Tick the Licence Agreement box and tap **Accept**.
   Import your own Minecraft APK if you have not yet, pick your theme colour
   in Settings, and choose packs on the Perf tab.
4. Tap **Launch** to start Minecraft (the Accept sound stops). While the game
   runs, open the game notification and tap **Open launcher**, then tap
   **Inject client** on the launcher Home. You go back to the running game
   with the client injected. If you tapped **Inject client** without starting
   the game from PerfLauncher, use **Launch game with client ON** in the
   dialog.

**Windows PC**

1. Download `PerfLauncherPC-1.15.3-win-x64.exe` and run it. It needs the
   .NET 8 Desktop Runtime x64 (free from Microsoft).
2. Put your own `accept.mp3` in the same folder as the EXE (optional; without
   it the embedded original jingle plays).
3. Every start shows the setup console, then the Licence Agreement window.
   Tick the box and click **Agree and open launcher**.
4. Open Minecraft for Windows, switch to PerfLauncher PC and press **Inject
   client**. If Minecraft is not open, it asks you to open it first. You can
   also press **Launch game** to start Minecraft (the Accept sound stops).

## Limits and honest notes

- Built offline and signed with the user's own signing key. Not tested on a
  phone, on Windows or in Minecraft by the builder. The 1x1 transparent
  textures, the sound loop and stop, the Inject client buttons, the
  return-to-game step, the game notification, the help dialog, the live FPS
  unlocker call on Android, the Windows DLL injection and the
  window-to-front call were not run or viewed on a screen.
- RenderDragon shader, fog, lighting and render-target memory are part of the
  game engine. PerfLauncher resource packs do not touch them, and PerfLauncher
  does not modify Minecraft game files or the engine. No FPS or memory gain is
  claimed or measured; FPS and memory depend on your device, world and
  settings.
- The apps contain no copyrighted song. The PC app has an original jingle
  made for it; the Android app has no built-in sound. Your own `accept.mp3`
  file, if you add one, plays when you accept.
- The launcher helps install client-side resource packs. It does not change
  your Minecraft account, licence, gameplay or game files.
- On Windows, Inject client uses standard Windows calls to load
  `PerfClient.dll` into the running Minecraft process (OpenProcess,
  VirtualAllocEx, CreateRemoteThread, LoadLibraryW) and brings the Minecraft
  window to the front (SetForegroundWindow). Some antivirus software may flag
  that. If Windows blocks it, the log says why and the game keeps running.
- On Android, pack files written while the game is running may only show up
  when the world loads again. The FPS unlocker is applied live to the running
  game process. PerfLauncher cannot inject into Minecraft opened outside
  PerfLauncher.
- Builds are checked as files: version, signature, zipalign, embedded pack
  files and their image sizes, helper DLL and sound code, strings and
  SHA-256. Both apps contain all 21 pack folders, no cosmetics assets and no
  flipbook or particle files in the 15 new packs.
- Always compare the SHA-256 of your download with the table above.

## Legal

- LICENSE and NOTICE in this repository keep the attribution and licence
  terms of the original projects (the Apache-2.0 launcher and its licensors,
  and the projects it builds on).
- PerfLauncher is not the original launcher and is not affiliated with it.
- Minecraft is a trademark of Mojang Synergies AB. This project is not
  affiliated with Mojang or Microsoft.
