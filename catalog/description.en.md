# Locations 0.4-Alpha (`levels_0_4_alpha`)

A location pack for the current GlobalWar version. It replaces the game world with the world of 0.4-Alpha:
43 levels, its own `all.spawn` with the embedded game graph, its own smart terrains, simulation, PDA map,
weather and level transitions. The pack is a `type = location` addon: its files are mounted only while the
pack is active, the base world stays untouched.

## Levels that are not in the base

Rostok (`rostok`), Motor Depot (`k03_atp`), Limansk Railway Station (`l2_9`), Metallurgical Plant (`factory`),
Kurchatov-37 (`gw02_kurchatov`), Forgotten Forest (`puzir`), Test Range (`hiding_road`), Forest Thicket (`aver`),
Reinforced Area (`gw01_rein`), Science Station (`gw00_science`), lab X-27 (`labx27`).

The other levels are the 0.4-Alpha versions with their own smart terrains. The base levels `l05_bar`,
`l06_rostok` and `k02_trucks_cemetery` do not exist in this world.

## Installation

The pack installs like any addon: the folder with `addon.ltx` into `GlobalWar\addons\`, or from the catalog
via the launcher.

## Enabling the pack

- Launch key `-level_pack levels_0_4_alpha` (or `-slot world=levels_0_4_alpha`).
- From the main menu, without a game: console `level_pack_switch levels_0_4_alpha`. The choice is saved in `g_level_pack`.
- To return the game world: `slot_select world core`.
- Check: the console `level_pack_list` must show `(active) 'levels_0_4_alpha' 0.1.0, save_compat 1`.

## Saves

A new game is required in the pack. A save remembers its own pack: a save of the built-in world loads on the
built-in world, a save of this pack loads on this pack. When `all.spawn` or the levels are rebuilt, `save_compat`
is raised and old saves do not load.
