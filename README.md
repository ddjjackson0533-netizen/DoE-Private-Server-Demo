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

The mod works **only inside a Private Server room** (a room with a room code that public players cannot join by accident).

- In normal public games the mod does nothing.
- Weapons are never modified, and nothing from the Private Server is sent to the official leaderboards or your official save.

## What's new in 0.85

- **The Final Boss is a giant.** The MMO golem is now 150 times the game's golem: about 1 km to the top of its head, with floating rocks up to about 1.6 km. Its weak points are on its feet, legs and core.
- **Faster open world.** Town visibility precomputed in the editor (houses you cannot see are not drawn), a triangle budget for very heavy models, and in VR an adaptive resolution meant to hold your frame rate (based on Titanfall 2's "Adaptive Resolution FPS Target"; not yet tested in a headset). Measured on a PC in flat mode: up to 16 % faster in the village than 0.84.
- **The demo look.** The Pure Nature demo scenes' light, fog, town reflections and grass are used in the open world.

## Problems?

Send these two files to the mod author:

- `updater\update-log.txt` (in the folder you unzipped)
- `BepInEx\LogOutput.log` (in the game folder)

Some antivirus programs flag `winhttp.dll`. That file is how BepInEx loads mods into the game.

This is a fan project. It is not made, endorsed or supported by the developers of Dungeons of Eternity.
