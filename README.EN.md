# The GlobalWar 0.4-Alpha world (location pack `levels_0_4_alpha`)

A location pack for the current GlobalWar version. It replaces the game world with the world of 0.4-Alpha:

- 43 levels;
- `all.spawn` with the game graph;
- smart terrains and the starting layout of the factions;
- the PDA map;
- weather and level music;
- transitions, surge shelters and level links for the faction war.

The pack works only while it is selected. The base world stays untouched.

## Installation and selection

1. Put the pack folder into `GlobalWar\addons\` or attach the folder with the packs using the `-addon_dir` key.
2. From the main menu, without a running game, open the console:
   - `level_pack_list` — the list of packs, the active one is marked `(active)`;
   - `level_pack_switch levels_0_4_alpha` — enable this pack;
   - `slot_select world core` — return the base world.
3. Start a new game. Saves of the base world do not load with the pack: the game switches itself to the world of the save.

The pack can be selected at launch: `xrEngine.exe -level_pack levels_0_4_alpha`.

## Levels

Levels of 0.4-Alpha that are not in the base:

- Rostok (`rostok`);
- Motor Depot (`k03_atp`);
- Limansk Railway Station (`l2_9`);
- Metallurgical Plant (`factory`);
- Kurchatov-37 (`gw02_kurchatov`);
- Forgotten Forest (`puzir`);
- Test Range (`hiding_road`);
- Forest Thicket (`aver`);
- Reinforced Area (`gw01_rein`);
- Science Station (`gw00_science`);
- lab X-27 (`labx27`).

The other levels are the 0.4-Alpha versions with its smart terrains. The base levels `l05_bar`, `l06_rostok`
and `k02_trucks_cemetery` do not exist in this world.

## What is inside

| Path in `gamedata\` | What it is |
|---|---|
| `spawns\all.spawn`, `levels\` | the spawn, the graph and the levels of 0.4-Alpha |
| `configs\misc\simulation_objects_props.ltx` | smart terrain properties of 0.4-Alpha; the type templates are taken from the base |
| `configs\misc\simulations\*.ltx` | starting squads: the regular game, the `vs_*` modes, survival |
| `configs\plugins\new_game_start_locations\*.ltx` | starting smart terrains of the factions |
| `configs\misc\simulations\default_custom.ltx`, `configs\misc\simulation_objects_props_custom.ltx`, `configs\creatures\game_relations_custom.ltx` | the faction editor data of this world |
| `configs\game_maps_single.ltx`, `textures\ui\ui_global_map.dds`, `textures\map\` | the PDA maps |
| `configs\misc\level_pack\level_links.ltx`, `configs\ai_tweaks\simulation_objects.ltx` | the level links |
| `configs\scripts\` | the logic of smart terrains and spawn objects |
| `configs\sr_teleport_sections.ltx`, `configs\misc\surge_manager.ltx`, `configs\misc\smart_terrain_masks.ltx` | transitions, shelters, smart terrain masks |
| `configs\misc\trade\` | 13 trade profiles of 0.4-Alpha in the base format, with `supplies_addons.ltx` roles |
| `scripts\gw_location_pack_data.script` | the level and smart terrain tables of this world |
| `configs\text\<language>\st_level_pack_levels_0_4_alpha.xml` | the names of the pack, levels, smart terrains, transitions and anomalies (rus, eng) |
| `textures\` | level, map and loading screen textures that are not in the base |

The factions of 0.4-Alpha are renamed to the base factions:

- `adinkvizicia` → `deathsquadron`;
- `voenstal` → `kontrol`;
- `ryskuspecnaz` → `vgr`;
- `sby` → `dead`.

The named leaders of 0.4-Alpha are replaced by the base leaders (`<faction>_sim_squad_leader`).

## Saves

`save_compat = 1`. If `all.spawn` or the levels are rebuilt so that old saves break, raise `save_compat` in `addon.ltx`.

## Publishing the commits

The pack is several repositories: the levels and `textures` (`gamedata\levels\*`, `gamedata\textures`, GitLab
`great-war/level_packs/0.4-alpha_levels`), `gamedata` (GitLab) and the root of the pack (`addon.ltx`, `catalog\`,
`.github\`, GitHub `Global-War-Addons/levels_0_4_alpha`). Sending the commits of all of them at once (Windows: Git
Bash):

```bash
bash .github/push.sh           # submodules -> gamedata -> root (the root goes without submodules)
bash .github/push.sh --check   # only check what is already pushed and what is left
```
