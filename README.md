# Adaptive Cornering Lights

Headlights that swing into the curve while you steer, for the standard SCS trucks in **Euro Truck Simulator 2** and **American Truck Simulator** (game version 1.62, Windows).

This is the plugin. You also need the companion mod from the Steam Workshop.

## Download

Click `AdaptiveCorneringLights_Plugin_1.0.zip` in the file list above, then the download button.

## Virus warning?

Some scanners may flag the plugin because it is unsigned and changes headlight angles in the game's memory. In our VirusTotal check on 23 Dec 2026, 1 of 64 scanners flagged it (Cynet, no specific virus name). It has no network functions, and the full source code is included in the zip.

[Check it yourself on VirusTotal](https://www.virustotal.com/gui/file/9bf7c68144464d4a356a2dc4fb0b126c32b0041ef9a0fbaeb585f12d7204365c)

## Install

1. Close the game.
2. Unzip and copy `AdaptiveCorneringLights.dll` to `bin\win_x64\plugins` in the game folder. Create the `plugins` folder if it is missing. The same file works for both games.
3. Activate the mod "Adaptive Cornering Lights" and place it above all other headlight mods.
4. Switch on low beam, wait about 10 seconds, steer.

`Ctrl+Alt+K` switches the effect off and on. To uninstall, delete the DLL.

## Good to know

- Mod trucks are not supported, they keep normal lights.
- The plugin changes light angles in the game's memory. Single player only.
- No internet access, writes no files. The source code is included in the zip.
- After a game update it may stop working until it is adapted. The lights are then simply normal.

## Deutsch

Die Scheinwerfer schwenken beim Lenken in die Kurve, bei allen Standard-Trucks von SCS. Spiel beenden, `AdaptiveCorneringLights.dll` aus der ZIP-Datei nach `bin\win_x64\plugins` im Spielordner kopieren und den Mod aus dem Steam Workshop über alle anderen Licht-Mods stellen. Dann Abblendlicht an, etwa 10 Sekunden warten, lenken. `Strg+Alt+K` schaltet aus und ein. Nur Einzelspieler.

## Credits

Idea and testing: Jörg. Code written with the help of Claude (AI).
The memory layout of the light records was learned from [ets2-adaptive-beam](https://github.com/JcGoAshore/ets2-adaptive-beam) by JcGoAshore (MIT licence, included in the zip).
Not affiliated with SCS Software.
