# ExileLens

[![ExileLens: hover an item, press F2, know what to do with it](docs/images/promo.svg)](https://iexpulsion.github.io/ExileLens/)

**[The ExileLens website](https://iexpulsion.github.io/ExileLens/)** has the full guide, screenshots and the changelog.

**Beta:** things may break or read wrong. Please report what you find in [Issues](../../issues).

An overlay for Path of Exile 2. Hover an item, press **F2**, and a small popup beside the cursor says what to do with
it for your build: **Equip**, **Keep for Later**, **Craft**, **Salvage**, **Disenchant** or **Sell**, with what you'd
gain and lose against the gear you wear. Build Lab ranks the skills a class and weapon can use at each stage of the
game and makes Gear Weights, a numbered passive route and a loot filter for your build, measured with Path of
Building's own math.

## Download

Get `ExileLens.exe` from the [latest release](../../releases/latest). It's a single file with nothing to install: put
it in a folder of its own and run it.

- 64-bit Windows 10 (version 2004 or later) or 11.
- Path of Exile 2 in **Windowed Fullscreen** (Options > Graphics), so the popups can draw over the game.
- ExileLens reads the screen as measured at **1920 × 1080**. At other sizes it tells you, and markers, the Character
  panel read and Trial routes may be off. Item checks work at any size.

The first time you run it, Windows may show "Windows protected your PC", because ExileLens isn't from a big
publisher. Choose **More info**, then **Run anyway**.

## Is It Safe to Use?

Each key press on an item sends one Ctrl+C to the game, the same thing you'd press yourself, and reads the item text
it copies. ExileLens never reads game memory and never sends input to the game on its own. Pictures of the screen stay
in memory only.

## Reporting a Problem

Open an [issue](../../issues/new) with what you did, what you expected and what happened. The log helps: in the
ExileLens window, Settings > Settings Folder > Open Folder > `exilelens.log`.

## Support

ExileLens is free. If it saves you time, you can [sponsor its development](https://github.com/sponsors/iExpulsion).

## License

Free for noncommercial use under the [PolyForm Noncommercial License 1.0.0](LICENSE). Build Lab uses
[Path of Building Community (PoE2)](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) (MIT License);
each release includes `THIRD-PARTY-NOTICES.txt`.

ExileLens is a fan-made tool, not affiliated with or endorsed by Grinding Gear Games.
