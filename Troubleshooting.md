## Where the logs are

Everything the hub writes is next to `K78CheatHub.exe`:

- `x86\bootstrap.log` (32-bit games) or `x64\bootstrap.log` (64-bit games) says whether the cheat module started in the game.
- `games\<game>\` has the module's own log: `<module>.log` for most games, `module.log` for the .NET and Unity games, `bridge.log` for the Lua games and Project Zomboid. If the module refused to start, the reason is in there after `refused:`.

Attach both when you report a bug.

## The hub won't connect

**Wrong game version.** Most modules are made for one exact game build and refuse anything else, so a game update can break them until I catch up. The README's games table lists the version each module expects. The log says `refused:` and names the version it found.

**A mod or script extender is running.** The hub does the same job as my cheat menu mods, so it won't run next to them, and several games refuse while their script extender is loaded. Check the "Before you connect" column in the README for your game. In short:

- Skyrim SE: start through Steam, not `skse64_loader.exe`
- Fallout 4: start through Steam, not `f4se_loader.exe`
- Fallout 3: no FOSE
- Fallout: New Vegas: move `nvse_steam_loader.dll` out of the game folder while you use the hub
- Enderal: move `EnderalCheatMenu.dll` out of `Data\SKSE\Plugins` (SKSE itself can stay)
- Bannerlord: untick the Bannerlord Cheat Menu in the launcher
- Total War: WARHAMMER III, Hades II, Slay the Spire 2, Isaac: turn the mods off

**Skyrim SE or Enderal: the Address Library is missing.** Both need `Data\SKSE\Plugins\versionlib-1-7-104-0.bin` in the game folder, from the "Address Library for SKSE Plugins" mod on Nexus. You don't need SKSE itself, only that file. The log says `refused: the Address Library ... is not in the game folder`.

**The game runs as administrator.** The hub can't see a game that runs with higher rights than the hub itself. Start the game normally.

**Vampire Survivors / Vampire Crawlers.** These need BepInEx 6 (build be.790), installed and started once. After the first connect, restart the game so BepInEx loads the hub's plugin.

**The Settlers 4.** Needs Settlers United's S4ModApi 2.3.2, and the game has to be started by you (Ubisoft Connect), not by the Play button.

## A cheat does nothing

- Load a save first. Most cheats need a player in the world, and some games (Cyberpunk 2077, Project Zomboid) only accept cheats once a save is loaded.
- Multiplayer pauses all cheats on purpose.
- Hotkeys only work while the game window is in front.
- Dragon Age: Origins: giving items works after one game restart once the hub has connected.
- The Binding of Isaac: the cheats show up in the first room of a run.

If it still does nothing, open an issue with the logs and say which cheat.

## Antivirus warnings

K78 Cheat Hub uses Injector.exe and Injector64.exe to load game modules into running games. Some antivirus programs flag these files.

If your antivirus blocks a file, leave it blocked and keep protection enabled. Check the release notes for updates. A matching SHA-256 checksum confirms you have the published file. It doesn't establish that the file is safe to run.

Each release lists its SHA-256 and a VirusTotal link. The release zips get 1 detection out of about 66 engines, from Bkav Pro only. Single modules inside get 1 or 2 from small machine-learning engines (Bkav, Cynet, SecureAge). None of the big vendors flag it. I reported these as false positives to all three on 30 November 2026.

## The hub says there's an update

It checks GitHub's latest release when it starts. Download the new zip and unpack it over the old folder, or into a new one. Your hotkeys and the cheats you had on are in `settings.json` next to the exe, so copy that file over if you use a new folder.
