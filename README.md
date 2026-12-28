# BaldiZX V1.5.0

### Advanced Mod Menu for Baldi's Basics Classic Remastered

BaldiZX is an unofficial, free single-player modification menu for the Steam version of Baldi's Basics Classic Remastered, developed using C#, BepInEx and Unity.

**Version:** 1.5.0  
**Platform:** Windows PC  
**Status:** Public Beta  
**Price:** Completely Free  
**Developer:** BEATGAMERyt

---

## Installation Guide

### Step 1 — Download BepInEx

1. Locate the file labelled **BepInEx** in this GitHub repository.
2. Click on the file.
3. Click **Download raw file** in the top-right corner.
4. Wait for the download to finish.
5. Extract the downloaded ZIP file.

### Step 2 — Install BepInEx

1. Open Steam.
2. Navigate to your Library.
3. Right-click **Baldi's Basics Classic Remastered**.
4. Select **Manage → Browse local files**.
5. Extract the BepInEx files directly into the main game folder, where the `BALDI.exe` file is located.
6. Launch the game once.
7. Wait until the main menu loads.
8. Close the game.

You should now have a BepInEx folder containing a plugins folder.

### Step 3 — Download BaldiZX

1. Return to this GitHub repository.
2. Click `BaldiZX.Plugin.dll`.
3. Click **Download raw file** in the top-right corner.
4. Copy the downloaded DLL.
5. Open your Baldi's Basics installation folder.
6. Navigate to `BepInEx/plugins`.
7. Paste `BaldiZX.Plugin.dll` into the plugins folder.

If you are updating from an older version, replace the previous BaldiZX DLL rather than keeping multiple copies.

### Step 4 — Launch the game

Launch Baldi's Basics Classic Remastered through Steam.

Once you enter a playable level, press **F6** to open the main mod menu.

The desktop trainer is not required to access the in-game menus.

---

## Keybinds

| Key | Function |
|---|---|
| F6 | Open or close the main cheat menu |
| F7 | Open or close the entity spawning menu |
| F8 | Enable or disable Item ESP |
| F9 | Enable or disable Notebook ESP |
| F10 | Enable or disable collectible tracer lines |
| F11 | Open the Ending Starter or cancel ending preparation |

---

## Features

### Player Modifications

- Speed Boost
- Infinite Stamina
- Invincibility
- Noclip

### Entity Modifications

- Remove Baldi
- Freeze Baldi
- Disable All NPCs
- Entity tracking

### Notebook Modifications

- Collect All Notebooks
- Auto Collect Notebooks
- Notebook ESP

### Entity Spawner

- Searchable NPC prefab browser
- Spawn multiple copies of an NPC
- Spawn entities in front of the player
- Spawn entities behind the player
- Spawn entities at random available locations
- Despawn individual spawned NPCs
- Despawn all spawned NPCs
- Automatic cursor unlocking
- World pausing while the spawning menu is open
- Tabbed Unity interface

### Advanced ESP

BaldiZX displays information about NPCs, items and notebooks, including coloured tracer lines.

| Entity | ESP Colour |
|---|---|
| Baldi | Green |
| Principal of the Thing | Navy Blue |
| Playtime | Red |
| Arts and Crafters | White |
| 1st Prize | Light Blue |
| Items | Yellow |
| Notebooks | Purple |

Additional collectible ESP features include:

- Item name detection
- Distance indicators
- Automatic removal of collected-item markers
- Lower-screen tracer origins
- Independent ESP toggles

### Ending Starter — Experimental

- Random Ending
- Classic Normal Ending
- Party Ending
- NULL Boss Fight preparation
- Automatic style loading
- Notebook and exit preparation
- Automatic teleportation
- Preparation cancellation

NULL must already be available in your save. The Ending Starter may restart your current run.

### Interface Features

- Premium dark interface
- Neon green accents
- In-game cheat menu
- Native Unity spawning interface
- Multiple navigation tabs
- Live notifications
- Optional desktop trainer compatibility

---

## Troubleshooting

### The mod menu does not open

- Confirm that BepInEx is correctly installed.
- Confirm that `BaldiZX.Plugin.dll` is inside `BepInEx/plugins`.
- Restart the game completely.
- Enter a playable level and press F6.
- Check `BepInEx/LogOutput.log` for errors.

### The spawning menu does not work

Disable Remove Baldi and Disable All NPCs before spawning entities. These modifications may interfere with spawned NPCs.

### The Ending Starter does not work

Disable Noclip, Remove Baldi, Disable All NPCs and Auto Collect Notebooks before starting an ending.

Some game sequences require specific unlock conditions and may not work correctly when other modifications are active.

---

## Uninstallation

1. Close Baldi's Basics Classic Remastered.
2. Open the game's installation folder.
3. Navigate to `BepInEx/plugins`.
4. Delete `BaldiZX.Plugin.dll`.
5. Launch the game again.

---

## Important Information

BaldiZX is currently in public beta. Some features are experimental and may contain bugs or compatibility issues. Back up your game saves before using modifications.

BaldiZX is an unofficial fan-made project and is not affiliated with, endorsed by, or sponsored by Basically Games.

The original game is not included. You must have your own legitimate copy of Baldi's Basics Classic Remastered.

This modification is intended for personal, single-player experimentation and entertainment.

---

## Support

If you encounter a bug, please report it using the **Issues** section of this GitHub repository.

Include the following information:

- Your game version
- Your BaldiZX version
- The feature that caused the issue
- Any relevant BepInEx error messages

---

**Developed by BEATGAMERyt**

**BaldiZX — Take Control of the Schoolhouse.**

If you enjoy the project, consider giving this repository a star!
