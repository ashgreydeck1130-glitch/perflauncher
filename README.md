# PerfLauncher

Android app and Windows PC companion app for your own Minecraft (Bedrock),
with 21 client-side resource packs built in: 6 core performance packs, 12 extra
performance packs and 3 custom look packs. No ads, no telemetry, no account
login, no game files changed.

## Download (release v1.3.0)

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| [PerfLauncher-1.5.10-arm64.apk](../../releases/download/v1.3.0/PerfLauncher-1.5.10-arm64.apk) | Android app 1.5.10 (versionCode 62651611), arm64-v8a, signed release APK, 21 packs, Quick Buy: BED WARS, Touch Button Scale over 200% in Options editor, Watermark HUD module, Max performance quick set, Accept sound loops and stops on Launch, Inject client fix, Licence Agreement on every start | 23,218,458 bytes | `75c9c3e8bc11b2cfe6daa9b47804a3810eda8cb706f67fa36efc3c771789bfa7` |
| [PerfLauncherPC-1.15.6-win-x64.exe](../../releases/download/v1.3.0/PerfLauncherPC-1.15.6-win-x64.exe) | Windows PC companion app 1.15.6, .NET 8 single-file host, 21 packs, Max performance quick set, Accept sound loops and stops on Launch game, Inject client into the open game (64-bit address fix), setup console and Licence Agreement on every start | 1,206,860 bytes | `462701ed4060266e5ca34a6c80e713a9474ef21915eb4331ca74c2149ce86148` |

All 21 packs are bundled inside both apps: 6 core packs start ON, 12 extra
performance packs start OFF and 3 custom look packs start OFF. Cosmetics are
removed: no wings pack and no profile badge. This repository stores only
README, NOTICE, LICENSE and the release downloads; no Minecraft files and no
third-party APKs are here. No song is inside the apps.

## Touch button scale, Quick Buy and Watermark (Android 1.5.10)

These three items are in the Android app only. Windows PC 1.15.6 has the bug
fixes listed below.

- **Touch button scale above 200%:** open the Options editor (Content page,
  **Edit Options**) and tap **Touch Button Scale**. Pick 50% to 500% and tap
  **Apply**. The app writes `gfx_touchButton1..7Scale`, `gfx_moveStickScale`,
  `gfx_altStickScale`, `gfx_touchDpadScale` and `gfx_classicButton1..5Scale`
  to `options.txt`. Minecraft's own Customize Controls slider stops at 200%.
  Values above 200% are written straight to `options.txt`; Minecraft may
  still limit or reset them. Close Minecraft before applying.
- **Quick Buy: BED WARS:** new item in Quick Launch. It opens the
  Marketplace page for **BED WARS** by Pickaxe Studios (310 Minecoins)
  with `minecraft://?showStoreOffer=fe6c6125-3c9a-4ef9-837e-b807a5e1ab0a`.
  You confirm the purchase in Minecraft.
- **Watermark (in-game HUD):** new inbuilt module in the mod menu. It shows
  custom text (default `PerfLauncher`) in the top left corner of the game
  screen. Change the text in the module settings (**Watermark text**). Size,
  opacity, lock and Show Everywhere work like FPS Display; drag it in the
  HUD Editor. Turn it on in **Modules**.

Limits: the touch button scale values above 200%, the store link and the
watermark overlay were checked as files only and were not tried in
Minecraft. If Minecraft clamps the button scale values on load, the buttons
stay at the game's limit.

## Bug review fixes (Android 1.5.10, Windows PC 1.15.6)

Android 1.5.10:
- Quick Buy changed from Beware the Warden! to **BED WARS** by Pickaxe
  Studios.
- **Touch Button Scale -> Apply** now saves only the scale keys on top of the
  last saved options. Other unsaved edits in the Options editor stay unsaved.
- The HUD Editor clears its selection when the selected FPS, CPS or Watermark
  overlay is turned off.
- Auto Backup is off. Backup and device-transfer rules exclude `files/xal`
  (saved Xbox account tokens).

Windows PC 1.15.6:
- **Inject client:** the base address of the loaded helper is now read from
  the game process. Before, the 64-bit module handle was cut to 32 bits
  through a thread exit code, so the start call could use a wrong address.
  LoadLibraryW is no longer guessed from the local process when the game
  modules cannot be read. After a 15 s timeout the remote path memory is not
  freed while the thread may still read it.
- **Helper file:** `PerfClient.dll` is reported ready only when the file on
  disk matches the bundled helper byte for byte. A failed write is retried
  once, and the log says when the helper is not ready.
- **Pack switch:** after a partial update (some data folders changed, some
  failed) the switch stays at your choice. `_suppressPackEvents` is reset in
  `finally` blocks.
- `global_resource_packs.json` is written as UTF-8 without BOM.
- The Switcher rejects a pack entry larger than 16 MiB (zip bomb guard).

These fixes were built and checked as files only and were not run on
Windows, Android or in Minecraft.

## Max performance (1.5.8 / 1.15.5)

On the Performance page, in the **Quick set** card, tap **Max performance**.
One tap turns all 18 performance packs ON (6 core + 12 extra visual-strip
packs) and keeps the 3 custom look packs OFF. The FPS unlocker is not changed.
On Android the switches apply at the next Launch; on Windows PC the pack
files are applied to every ready data folder at once. **All packs ON** and
**All packs OFF** still set all 21 switches.

## Review cleanup build (1.5.7 / 1.15.4)

- Reverted the 1x1 texture resize from 1.5.6/1.15.3. Hidden particle and
  glint textures are transparent images of the normal vanilla size again.
- Reverted the extra pack version bump. All five rebuilt core packs are back
  at version 1.0.0 with their original descriptions.
- Removed unused `.mcpack` zip output from `pack-src/build_perf_packs.py`.
  The 21-pack layout is unchanged.
- Corrected the docs: no texture-memory claims.

## What the default ON packs strip

- **No-animation:** flipbook list is empty, so every vanilla animated block
  texture (water, lava, fire, portals, sea lantern, sculk, command blocks and
  more) shows a still frame.
- **No-particles:** all 194 vanilla particle effects are empty emitters
  (0 particles) and particle textures are transparent. Particles are not drawn.
- **No-glint:** both 128x128 enchant glint textures are transparent.
- **No-plants:** non-animated plant textures are transparent (plants still
  exist in the world; only their look changes).
- **No-weather:** rain and snow streaks are transparent; weather still runs.
- **FPS pack:** slows animated textures; No-animation sits above it.
- **Optional packs you can switch ON in Perf (or switch all on with Max
  performance):** No-clouds, No-sun, No-moon, No-end-sky, No-end-flash,
  No-cracks, No-pumpkin-blur, No-nausea-overlay, No-beacon-beam,
  No-crystal-beam, No-guardian-beam, No-book-shadow.
- **Limit:** RenderDragon's own render targets, fog, lighting, shaders and GPU
  buffer memory belong to the game engine. A resource pack does not change
  them. No FPS or memory gain is claimed or measured.

## Accept sound

- Tap **Accept** (Android) or click **Agree and open launcher** (Windows PC):
  your own `accept.mp3` starts. When it ends, it starts again from the
  beginning. Tap **Launch** (Android) or click **Launch game** (Windows PC)
  and the game starts: the sound stops.
- **Android:** put your own `accept.mp3` (or `.wav`, `.ogg`, `.m4a`) in
  `Android/data/org.levimc.launcher/files/`. The app makes that folder and a
  guide file `PUT accept.mp3 HERE.txt` at start; put your file next to the
  note. Without the file, no sound plays. On Android 11 and newer the built-in
  Files app hides `Android/data`; use an app like ZArchiver or a USB cable.
- **Windows PC:** put your own `accept.mp3` or `accept.wav` in the same folder
  as the EXE, or in `%LOCALAPPDATA%\PerfLauncherPC\accept.mp3`. Without that
  file the embedded original jingle plays, loops and stops the same way.
- No copyrighted song is bundled.

## Android Inject client (fix from 1.5.3)

1. Open Minecraft from the **Launch** button in PerfLauncher (import your own
   Minecraft APK first if needed).
2. While the game runs, open the game notification and tap **Open launcher**.
   The Foreground service setting that shows this notification is ON by
   default; you can turn it OFF in Settings.
3. Tap **Inject client** on the launcher Home. It turns all 18 performance
   packs and the FPS unlocker ON (the 3 custom look packs keep your choice),
   applies the packs, injects the client and takes you back to the game.
4. If you tapped **Inject client** when Minecraft was not started from
   PerfLauncher, a dialog offers **Launch game with client ON**. Minecraft
   opened from the home screen or the Play Store cannot be injected into on
   Android.
5. The app also checks its task list for the running game activity, and
   returning to the game re-applies the client services.

## Windows PC features

- **Every start:** setup console window, then Licence Agreement window
  (version 1.3). The launcher opens only after you tick the box and click
  **Agree and open launcher**; **Decline and exit** closes the app.
- **Inject client:** open Minecraft first, then press **Inject client**. It
  turns all 18 performance packs ON, applies them, loads `PerfClient.dll`
  into the running Minecraft process and switches back to the game window.
  The helper only sets process priority to High, turns off power throttling
  for that process and requests a 1 ms timer. It does not read or change game
  memory, game files, account, anti-cheat or the Store licence check. If
  Windows reports the game process cannot be opened, run PerfLauncher PC as
  administrator.
- **Main launcher fixes:** left sidebar fixed; sidebar follows Windows display
  scale; hero buttons size to their text so nothing is cut; hero art stays in
  its own right column; window fits small screens; long folder paths are
  shortened with the full path in the tooltip; bright theme colours use dark
  text; theme dots are 32 px.

## How to use

**Android**

1. Download and install `PerfLauncher-1.5.10-arm64.apk` (update over older
   versions; your settings stay).
2. Open PerfLauncher once, then close it. Copy your own `accept.mp3` into
   `Android/data/org.levimc.launcher/files/` if you want your own sound.
3. Open PerfLauncher, tick the Licence Agreement box and tap **Accept**. Pick
   your theme colour in Settings and your packs on the Perf tab.
4. Tap **Launch** to start Minecraft (the Accept sound stops). For the client,
   use **Open launcher** in the game notification, then **Inject client**.

**Windows PC**

1. Download `PerfLauncherPC-1.15.6-win-x64.exe` and run it. It needs the
   .NET 8 Desktop Runtime x64 (free from Microsoft).
2. Put your own `accept.mp3` next to the EXE if you want your own sound
   (optional; without it the embedded original jingle plays).
3. Every start shows the setup console, then the Licence Agreement window.
   Tick the box and click **Agree and open launcher**.
4. Open Minecraft for Windows, switch to PerfLauncher PC and press **Inject
   client** (it asks you to open the game first if it is closed). **Launch
   game** also starts Minecraft and stops the Accept sound.

## Limits and honest notes

- Built offline and signed with the user's own signing key. Not tested on a
  phone, on Windows or in Minecraft by the builder. The Max performance
  button, the pack overrides, the sound loop and stop, the Inject client
  buttons, the game notification, the help dialog, the Licence Agreement
  screens and the PC main launcher fixes were checked as files only (version,
  signature, zipalign, pack contents, strings, SHA-256) and were not run or
  viewed on a device. The Android 1.5.10 touch button scale values above
  200%, the BED WARS store link, the backup rules and the Watermark HUD
  module were also checked as files only and were not tried in the app or in
  Minecraft.
- No FPS gain is claimed or measured. FPS and memory depend on your device,
  world and settings.
- The apps contain no copyrighted song. The PC app has an original jingle made
  for it; the Android app has no built-in sound.
- The launcher helps install client-side resource packs. It does not change
  your Minecraft account, licence, gameplay or game files.
- On Windows, Inject client uses standard Windows calls to load
  `PerfClient.dll` into the running Minecraft process and brings the Minecraft
  window to the front. Some antivirus software may flag that.
- On Android, pack files written while the game is running may only show up
  when the world loads again. The FPS unlocker is applied live to the running
  game process. PerfLauncher cannot inject into Minecraft opened outside
  PerfLauncher.
- Always compare the SHA-256 of your download with the table above.

## Legal

- LICENSE and NOTICE in this repository keep the attribution and licence
  terms of the original projects (the Apache-2.0 launcher and its licensors,
  and the projects it builds on).
- PerfLauncher is not the original launcher and is not affiliated with it.
- Minecraft is a trademark of Mojang Synergies AB. This project is not
  affiliated with Mojang or Microsoft.
