# Мир GlobalWar 0.4-Alpha (пак локаций `levels_0_4_alpha`)

Пак локаций для текущей версии GlobalWar. Он заменяет мир игры миром версии 0.4-Alpha:

- 43 уровня;
- `all.spawn` с графом;
- смарты и стартовый расклад группировок;
- карта ПДА;
- погода и музыка уровней;
- переходы, укрытия от выброса и связи уровней для войны группировок.

Пак работает только пока он выбран. Мир базы остаётся нетронутым.

## Установка и выбор

1. Положите папку пака в `GlobalWar\addons\` или подключите папку с паками ключом `-addon_dir`.
2. В главном меню, без запущенной игры, откройте консоль:
   - `level_pack_list` — список паков, у активного пометка `(active)`;
   - `level_pack_switch levels_0_4_alpha` — включить этот пак;
   - `slot_select world core` — вернуть мир базы.
3. Начните новую игру. Сейвы базового мира с паком не грузятся: игра сама переключится на мир сейва.

Пак можно выбрать сразу при запуске: `xrEngine.exe -level_pack levels_0_4_alpha`.

## Уровни

Уровни 0.4-Alpha, которых нет в базе:

- Росток (`rostok`);
- АТП (`k03_atp`);
- Вокзал Лиманска (`l2_9`);
- Металлургический завод (`factory`);
- Курчатов-37 (`gw02_kurchatov`);
- Забытый лес (`puzir`);
- Испытательный полигон (`hiding_road`);
- Лесная чаща (`aver`);
- Укрепрайон (`gw01_rein`);
- Научная станция (`gw00_science`);
- лаборатория X-27 (`labx27`).

Остальные уровни — версии 0.4-Alpha с её смартами. Уровней базы `l05_bar`, `l06_rostok` и `k02_trucks_cemetery` в этом мире нет.

## Что внутри

| Путь в `gamedata\` | Что это |
|---|---|
| `spawns\all.spawn`, `levels\` | спавн, граф и уровни 0.4-Alpha |
| `configs\misc\simulation_objects_props.ltx` | свойства смартов 0.4-Alpha; шаблоны типов взяты из базы |
| `configs\misc\simulations\*.ltx` | стартовые отряды: обычная игра, режимы `vs_*`, выживание |
| `configs\plugins\new_game_start_locations\*.ltx` | стартовые смарты группировок |
| `configs\misc\simulations\default_custom.ltx`, `configs\misc\simulation_objects_props_custom.ltx`, `configs\creatures\game_relations_custom.ltx` | данные редактора фракций этого мира |
| `configs\game_maps_single.ltx`, `textures\ui\ui_global_map.dds`, `textures\map\` | карты ПДА |
| `configs\misc\level_pack\level_links.ltx`, `configs\ai_tweaks\simulation_objects.ltx` | связи уровней |
| `configs\scripts\` | логика смартов и объектов спавна |
| `configs\sr_teleport_sections.ltx`, `configs\misc\surge_manager.ltx`, `configs\misc\smart_terrain_masks.ltx` | переходы, укрытия, маски смартов |
| `configs\misc\trade\` | 13 торговых профилей 0.4-Alpha в формате базы, с ролями `supplies_addons.ltx` |
| `scripts\gw_location_pack_data.script` | таблицы уровней и смартов этого мира |
| `configs\text\<язык>\st_level_pack_levels_0_4_alpha.xml` | названия пака, уровней, смартов, переходов и аномалий (rus, eng) |
| `textures\` | текстуры уровней, карт и экранов загрузки, которых нет в базе |

Группировки 0.4-Alpha переименованы в группировки базы:

- `adinkvizicia` → `deathsquadron`;
- `voenstal` → `kontrol`;
- `ryskuspecnaz` → `vgr`;
- `sby` → `dead`.

Именных лидеров 0.4-Alpha заменяют лидеры базы (`<группировка>_sim_squad_leader`).

## Сейвы

`save_compat = 1`. Если пересобрать `all.spawn` или уровни так, что старые сейвы ломаются, поднимите `save_compat` в `addon.ltx`.

## Публикация коммитов

Пак — это несколько репозиториев: уровни и `textures` (`gamedata\levels\*`, `gamedata\textures`, GitLab
`great-war/level_packs/0.4-alpha_levels`), `gamedata` (GitLab) и корень пака (`addon.ltx`, `catalog\`, `.github\`,
GitHub `Global-War-Addons/levels_0_4_alpha`). Отправка коммитов по всем сразу (Windows: Git Bash):

```bash
bash .github/push.sh           # сабмодули -> gamedata -> корень (корень уходит без сабмодулей)
bash .github/push.sh --check   # только проверить, что уже отправлено и что осталось
```
