# Day Length

Makes each in-game day last longer in real time. It changes nothing until you set `DayLength`. Set it to 2 and each day lasts twice as long.

A day in Survival Log goes by fast. Day Length slows the game clock by the amount you set, and everything that runs on the clock slows with it: hunger and other needs, plant growth, disaster countdowns and the time actions take. You get more real time to think and plan each day, and since everything slows together, a day still costs the same food and disasters still come on the same day.

## Features

- **Longer days**: set `DayLength` to how many times longer a day should last. 1 (the default) is the normal day length. 2 means a day takes twice as long in real time. Any value from 0.25 to 10 works.
- **Everything keeps pace**: hunger and other needs, plant growth, disaster countdowns and action times all run on the same clock, so they all stretch with the day. A day still costs the same food, and disasters still come on the same day as before.
- **Shorter days too**: a value below 1 makes days shorter instead. 0.5 means a day goes by in half the real time.
- **Every save**: the day length is set each time you load a save, in every save and every chapter.

Day Length only changes how fast game time passes. It writes nothing into your save and does not edit game files. You can remove it at any time, and the next save you load runs at the normal day length.

It shows no text of its own, so it works with the game set to any language. On Mod Manager's Mods screen, the settings show in English, Chinese, Korean, Japanese, Russian, French and Spanish. Korean, Japanese, Russian, French and Spanish are machine translations and need Exiled's Toolkit 0.47.0 or later (0.53.1 for Spanish). The game has no French pack, so to get French, pick it in the Toolkit's `Language` setting.

## Known issues and limits

- **Actions take longer in real time.** Actions cost game time, and game time now passes more slowly, so with 2x days an action takes twice as long. To keep actions as fast as before, raise the action speeds in the Action Speed mod by the same amount.
- **The day length is rounded.** The game counts time with a whole number, so the day length you get can be a little off from the one you set. The log shows the length you actually got (see Troubleshooting).
- **The Day Length setting on the game's difficulty screen stacks with it.** The patch notes call that setting Time Flow. After the disaster, a day at home lasts about 6 minutes on Standard, about 10 minutes on Relaxed and about 16 minutes on Leisurely. This mod makes those days longer again: Relaxed with a day length of 2 gives about 20 minutes a day. The game speeds up your own actions and gives you faster speed-up buttons to make up for the slower setting, but not for this mod.
- **A new day length starts the next time you load a save.** The save you're playing keeps its current day length until then.

## Requirements

- Survival Log 1.2.24806. Built and tested on this version. A game update can break it until the mod is updated.
- The [BepInEx Pack for Survival Log](https://www.nexusmods.com/survivallog/mods/12), the BepInEx 6 (IL2CPP) build for the game.
- [Exiled's Toolkit](https://github.com/AnExiledDev/SurvivalLog-ExiledToolkit) 0.20.0 or newer. Day Length does not load without it. It applies settings changed on the Mod Manager's Mods screen without restarting the game, and lets each world keep its own day length.
- Optional: [Mod Manager](https://www.nexusmods.com/survivallog/mods/73). With it, you can change every setting in game on its Mods screen and see what each one does, without opening the config file.

## Install

1. Install the [BepInEx Pack for Survival Log](https://www.nexusmods.com/survivallog/mods/12) (if no other mods were installed before, start the game once so BepInEx finishes setup, then quit).
2. Install Exiled's Toolkit. Download `ExiledToolkit-x.y.z.zip` from [its latest release](https://github.com/AnExiledDev/SurvivalLog-ExiledToolkit/releases/latest) or from [Nexus Mods](https://www.nexusmods.com/survivallog/mods/61), and extract it into the game folder (the folder with `SurvivalLog.exe`).
3. Download `DayLength-x.y.z.zip` from the [latest release](https://github.com/AnExiledDev/SurvivalLog-DayLength/releases/latest) or from [Nexus Mods](https://www.nexusmods.com/survivallog/mods/50).
4. Extract the zip into the game folder (the folder with `SurvivalLog.exe`). It holds a `BepInEx` folder, so the DLL lands in the right place. When asked, merge the folders. The result should be:
   `C:\Program Files (x86)\Steam\steamapps\common\Survival Log\BepInEx\plugins\DayLength.dll`

## Uninstall

Delete `DayLength.dll` from the `BepInEx\plugins` folder. For a clean slate, also delete `BepInEx\config\com.dev.survivallog.daylength.cfg`.

## Keys

None. Day Length has no hotkeys and no buttons.

## Configuration

Settings live in `BepInEx\config\com.dev.survivallog.daylength.cfg`, created the first time the game starts with the mod. Change it in game on the Mod Manager's Mods screen, or edit the file while the game is closed. A new day length takes effect the next time you load a save. See [CONFIG.md](CONFIG.md) for every setting. Each world can keep its own day length. Pick it in Customizable Difficulty when you start a new world, or change it for the world you're playing on the Mods screen.

## Troubleshooting

Day Length writes to `BepInEx\LogOutput.log`. Check it for these lines:

- `Day Length 0.3.6 started` when the game starts.
- `hooked the world start` right after. A line starting with `could not hook` instead means a game update broke the mod, and days keep their normal length.
- `days will be Nx as long from the next save load`, where N is your setting. It shows when the game starts and again each time you change the setting.
- `time scale A -> B, days are Nx as long` each time you load a save. N is the day length you actually got after rounding. If this line is missing, the setting is 1 or the game's clock was already at that speed.

## Feedback and bug reports

Found a bug, have an idea, or something feels off? Come say hi in the [unofficial modding Discord for Survival Log](https://discord.gg/pDrQtqbZgb). You can also post in the Posts tab of the mod's Nexus Mods page. When reporting a bug, attach `BepInEx\LogOutput.log`.

To reach me directly, message `exiled.dev` on Discord. You can find me in the [unofficial modding Discord](https://discord.gg/pDrQtqbZgb) and the [official Survival Log Discord](https://discord.gg/MZGg4gQAUe). I'm also on X as [@AnExiledDev](https://x.com/AnExiledDev).

A Survival Log wiki with detailed documentation for all of my mods is coming soon.

## Build

This is a BepInEx 6 IL2CPP plugin. It compiles against BepInEx and the game's IL2CPP interop assemblies, so a game install with BepInEx set up and started once is required. Those assemblies come from the game and are not part of this repo. The .NET 8 SDK is required.

```
dotnet build src/DayLength -c Release -p:GameDir="C:\path\to\Survival Log"
```

`GameDir` is the game folder. The project file's default is a path on my PC, so you'll need to set your own. Compiling also needs Exiled's Toolkit 0.20.0 or newer: point `-p:ToolkitDll="C:\path\to\ExiledToolkit.dll"` at its DLL. The output DLL is at `src\DayLength\bin\Release\DayLength.dll`.

The unit tests cover the day length math and need nothing from the game:

```
dotnet test tests/DayLength.Tests
```

## License

MIT. Copyright (c) 2026 AnExiledDev. See [LICENSE](LICENSE).
