# Sideloader

![Sideloader](images/banner.png)

A mod loader for SnowRunner on PC. It loads mods that change the game's scripts: new keys, new screens, new behaviour. Mods from
mod.io can't do that.

It never changes your game files. At startup it merges your mods into a private copy of `initial.pak` and has the game open that copy.
Remove the loader and you have the plain game back.

It does nothing by itself. You need mods made for it, which are files ending in `.srmod`. These come with the loader already in
their zips, so you don't need this download for them:

- **Overdue Maintenance**, a QoL and bugfix pack: https://github.com/skoinks/overdue-maintenance
- **Gearbox Overhaul**, real gear shifters: https://github.com/skoinks/gearbox-overhaul

## What it does

- Adds a **MODS** entry to the main menu, with every mod's options and keys on one screen.
- Keys can be changed there, for the keyboard and for a controller. Two mods on the same key are marked.
- Several mods can change the same part of the game, and the loader fits them together.
- Works with an `initial.pak` you've already edited. Where you and a mod changed the same file, yours is kept.
- A mod that can't load is left out and the rest still load. A message at startup says which.

## What you need

- SnowRunner on PC. It's made for and tested on the Steam version.
- **Ultimate ASI Loader**, 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`, next to `SnowRunner.exe`. Many mod setups already
  have it. If yours doesn't, get it from https://github.com/ThirteenAG/Ultimate-ASI-Loader

## Install

1. Close the game.
2. Download the newest zip from the Releases page, on the right.
3. Copy the `scripts` folder from the zip into `SnowRunner\Sources\Bin`. You should have `Sources\Bin\scripts\srloader.asi`.
4. Start the game. The main menu has a MODS entry.

To update, copy the new `scripts` folder over the old one. Your settings are kept.

## Adding and removing mods

Put a mod's `.srmod` file in `Sources\Bin\scripts\srmods` and restart the game. To remove a mod, delete its file.

Some mods come with their own copy of `srloader.asi`. If Windows asks to replace it, keep the newer one. The first line of
`srloader.log` says which version is running.

## Uninstall

Delete `scripts\srloader.asi` and the `scripts\srmods` folder. Nothing else was changed. Leave `dinput8.dll` if other mods use it.

The merged copy is in `%LOCALAPPDATA%\SrModLoader`, and you can delete that folder too.

## If something's wrong

- **No MODS entry in the menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in `Sources\Bin\scripts`.
- **A mod is missing:** the message at startup says why.
- **After a game update:** a mod may switch itself off until it's updated.

The log is `Documents\My Games\SnowRunner\srloader.log`. Please attach it when you report a problem in Issues.

## Source and terms

This repo has the downloads and the bug reports, not the source code.

Sideloader is free to use. Please don't reupload or modify it. Link here instead.

Sideloader is a fan project. It isn't made or endorsed by Saber Interactive or Focus Entertainment.
