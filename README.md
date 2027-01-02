# Sideloader - Mod Loader

![Sideloader](images/banner.png)

**Discord: [Skoinks's Tech Emporium](https://discord.gg/5sax6hjRY)**

Mod loader for SnowRunner on PC. It loads script mods (`.srmod` files), which can add keys, screens and features that mod.io mods can't.

Your game files are not changed. At startup the loader merges the mods into a copy of `initial.pak`, and the game opens that copy.

## Mods

They all come with Sideloader in the zip, so you don't need to download it separately.

- **Overdue Maintenance:** QoL and bugfix pack. https://github.com/skoinks/overdue-maintenance
- **Gearbox Overhaul:** real gear shifters. https://github.com/skoinks/gearbox-overhaul
- **Gauges Overhaul:** the truck's own dials in the outside view. https://github.com/skoinks/exterior-gauges
- **Weather and Effects Overhaul:** weather, wipers, smoke, mud and headlights. https://github.com/skoinks/weather-effects-overhaul
- **Immersive Minimap and GPS:** a minimap in the corner and a GPS on the dash. https://github.com/skoinks/immersive-minimap-and-gps
- **Paint Shop Overhaul:** paint for addons, rims and trailers. https://github.com/skoinks/paint-shop-overhaul
- **Seat and Mirror Adjustment:** move the driver's seat and turn the mirrors. https://github.com/skoinks/seat-and-mirror-adjustment

## Features

- A **MODS** screen in the main menu with every mod's options and keys, and a tab for each kind of mod.
- A **MODS** tab in the in-game Settings, to change them while you play. Options that need a restart are greyed out
  there and are changed in the main menu.
- Keys can be changed for the keyboard, a controller and the buttons of a steering wheel. A controller key can be any button, or two pressed together. Two mods on the same
  key are marked.
- Several mods can change the same part of the game.
- Works with a modded `initial.pak`. If you and a mod changed the same file, yours is kept.
- The MODS screen is in the game's language, translated by AI (corrections are welcome).
- A mod that can't load is left out, and a message at startup says why.

## Requirements

- SnowRunner on PC, Steam or Epic. The Microsoft Store version (Xbox app, Game Pass) is not supported.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

## Install

1. Close the game.
2. Download the zip from Releases.
3. Copy its `scripts` folder into `SnowRunner\Sources\Bin`.
4. Put mods (`.srmod` files) in `Sources\Bin\scripts\srmods`.

It also installs through Spotter Launcher. The `.modinfo.json` and `.banner.png` files in the zip are for it.

On Linux or a Steam Deck, Proton doesn't load `dinput8.dll` by itself. In Steam, set the game's launch options to:

```
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

To update, copy the new `scripts` folder over the old one. `srloader.asi` is the same file in all my mods, and the newest version is always
on the [Releases page](https://github.com/skoinks/sideloader/releases/latest). If a mod's zip has an older one than yours, keep yours. The
first line of `srloader.log` shows the version.

To uninstall, delete `scripts\srloader.asi` and `scripts\srmods`.

## Problems

- **No MODS entry in the main menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in
  `Sources\Bin\scripts`.
- **"The game had opened its files before the Sideloader was started":** start the game again. If it happens often, use Ultimate ASI Loader
  as `dinput8.dll` and keep `srloader.asi` in `Sources\Bin\scripts`.
- **A mod stopped working after a game update:** it needs an update too.

Report problems in Issues and attach `Documents\My Games\SnowRunner\srloader.log`.

## Terms

Free to use. Please don't reupload or modify it. The source code is not included.

Not affiliated with Saber Interactive or Focus Entertainment.
