# Private Server – Public Demo

An unofficial fan mod for **Dungeons of Eternity** (PC / Steam). It adds a **PRIVATE SERVER** button to the main menu with two destinations:

- **OUTPOST**: the classic Private Server outpost.
- **MMO OPEN WORLD**: an open world with quests, bosses and its own progression.

## Install

1. Open the newest release on the right (**Releases**) and download **`Private Server Demo.zip`**.
2. Unzip it anywhere, for example your Desktop. Keep the files together.
3. Double-click **`Update.bat`**.
   - It finds your game, downloads the newest version and installs it.
   - The first time it downloads about 2.5 GB (the open world). Later updates download only what changed.
   - If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.
4. Start the game. The first start after installing takes a few minutes, and a black console window may appear. Wait for the main menu, then press **PRIVATE SERVER**.

## Update

Double-click `Update.bat` again.

## Uninstall

Double-click `Uninstall.bat`. The game then starts without mods. Your saves and settings are kept.

## Where the mod works

The rings, Infinity and the weapon editor work **only inside the Private Server**.

- In normal public games the mod does nothing, and modified weapons go back to their normal stats.
- Nothing from the Private Server is sent to the official leaderboards.

## Problems?

Send these two files to the mod author:

- `updater\update-log.txt` (in the folder you unzipped)
- `BepInEx\LogOutput.log` (in the game folder)

Some antivirus programs flag `winhttp.dll`. That file is how BepInEx loads mods into the game.

This is a fan project. It is not made, endorsed or supported by the developers of Dungeons of Eternity.
