# PerfLauncher

Android app and Windows PC companion app for your own Minecraft (Bedrock) on Android, with six client-side performance resource packs and launcher cosmetics built in. No ads, no telemetry, no account login, no game files changed.

## Download (release v1.2.0)

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| [PerfLauncher-1.2.0-arm64.apk](../../releases/download/v1.2.0/PerfLauncher-1.2.0-arm64.apk) | Android app 1.2.0 (versionCode 62532272), arm64-v8a, signed release APK | 22,999,891 bytes | `b5fd971591e4380526aa1d1b44e65d2d68d1373a32fe49d2dfd33069f05b8209` |
| [PerfLauncherPC-1.8.0-win-x64.exe](../../releases/download/v1.2.0/PerfLauncherPC-1.8.0-win-x64.exe) | Windows PC companion app 1.8.0, .NET 8 single-file host | 619,594 bytes | `93531e7292dc27156366b3efa42adf4428f656c88945d1f23c3e37573306765e` |

The six performance resource packs (FPS, No Animations, No Particles, No Plants, No Weather, No Glint) and the angel Wings cosmetic pack are bundled inside both apps. You do not need to install them by hand. This repository stores only the README, NOTICE, LICENSE and the release downloads; no Minecraft files and no third-party APKs are here.

## New in this release

### Angel wings (Android 1.2.0, Windows PC 1.8.0)

- The Wings pack is rebuilt as feathered angel wings. Each wing has six long feathers whose top edges rise and fall in an arc from the shoulder, a layered top ridge and a root pad that joins the wing to the back (11 cubes per wing, span about 27 blocks, top about y 34). Feather textures are bright at the tip and shaded at the root with barb grooves.
- Default wing color is now Classic (white). Emerald, Diamond, Gold, Redstone and Amethyst tint the same feathers. Wing motion (Off, Slow, Normal, Fast) is unchanged.
- The wings are client-side only: your skin, cape, armor and held items stay the same. Other players see the wings only if they also use the pack. No game files or gameplay change.
- Pack version is 1.1.0.

### Launcher cosmetics work out of the box

- Emerald is now the default profile badge on both apps. If you picked None before, it stays None; tap Emerald or another badge to turn one on.
- Android: the badge card shows a live "Home preview" chip that changes on each tap, and the badge chip in the Home tip row is brighter (11sp bold).
- Windows PC: the home card badge and badge card highlight work the same way as before.
- Badges are a launcher look only; they do not change Minecraft.

### Version notes

- Android 1.2.0 (versionCode 62532272) installs as an update over 1.1.9; same package id and signing key, your settings stay.
- Windows PC 1.8.0 needs the free Microsoft .NET 8 Desktop Runtime x64.

## Android install

1. Open the APK link above on the phone and download `PerfLauncher-1.2.0-arm64.apk`.
2. Install it. Android may ask to allow installs from the browser. It is signed with the PerfLauncher release key, so 1.2.0 installs over 1.1.9 as an update.
3. Open PerfLauncher. On first run you get a setup console and the Licence Agreement.
4. Choose Minecraft, select the packs and cosmetics you want, then press Launch.

### Launcher cosmetics (Android)

- Home screen, tip row: shows your profile badge.
- Settings -> Performance -> Profile badge (launcher look): pick None, Emerald, Diamond, Gold, Redstone or Amethyst. The Home preview chip shows the result.
- Settings -> Performance -> Wings (in Minecraft): turn on the pack, pick the wing color (Classic white by default), wing motion, and press Save. Then launch Minecraft.

## Windows PC

1. Download `PerfLauncherPC-1.8.0-win-x64.exe` and run it. It needs the .NET 8 Desktop Runtime x64 (free from Microsoft).
2. First launch opens a setup console and the Licence Agreement.
3. Point it at your Minecraft 1.21.x installation, choose packs and cosmetics, then press Launch.
4. Badge: Home card -> Profile badge. Wings: Wings card -> enable, color, motion.

## Limits and honest notes

- Built offline and signed with the user's own signing key. Not tested on a phone, on Windows or in Minecraft by the builder. The new wing look was not viewed in Minecraft; the badge preview and chip were not viewed on a phone or on Windows.
- The launcher helps install client-side resource packs. It does not change your Minecraft account, licence, gameplay or game files.
- No FPS gain is claimed. FPS depends on your device, world and settings.
- Builds are checked as files: version, signature, zipalign, embedded pack files and SHA-256.
- Always compare the SHA-256 of your download with the table above.

## Legal

- LICENSE and NOTICE in this repository keep the attribution and licence terms of the original projects (LeviLauncher and its licensors, and the projects it builds on).
- PerfLauncher is not the original LeviLauncher and is not affiliated with it.
- Minecraft is a trademark of Mojang Synergies AB. This project is not affiliated with Mojang or Microsoft.
