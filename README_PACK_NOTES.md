# Пак локаций levels_0_4_alpha: что сделано

Пак: `E:\games\stalker\stalker_utils\GlobalWar_addons\0.4-Alpha-levels\`, id `levels_0_4_alpha`, версия 0.1.0, `save_compat = 1`.
Источник мира — `D:\Games\GlobalWar\versions\0.4-Alpha\gamedata`. В игре пак не запускался, движок не собирался.

## 1. Что было до работы

- Подготовка в формате JSGME: `MODS\0.4-Alpha-levels[GW]\gamedata\`. В ней лежали:
  - `levels\` — 43 уровня, байт в байт как в 0.4-Alpha (4030 файлов, 8.2 ГБ);
  - `spawns\all.spawn` — md5 совпадает с 0.4-Alpha.
- Папки `!BACKUP` и `!INSTLOGS` были пустые.
- `addon.ltx`, конфигов, строк и скриптов не было.

### Спавн 0.4-Alpha

Формат v10, граф встроен. В нём:

- 43 уровня с id 1..44 (id 8 нет);
- 23364 объекта;
- 728 смартов. Общих с базой — 102 (у базы 569). Два из общих (`bar_bar`, `ros_road`) стоят на другом уровне.

Все 256 секций объектов спавна есть в дереве `system.ltx` базы.

## 2. Что сделано

Раскладка приведена к `layout.md`:

- `gamedata\` перенесена в корень пака (перенос на том же диске);
- пустые папки JSGME удалены;
- в корне пака: `addon.ltx`, `README.md`, этот файл, `gamedata\`.

### Манифест (`addon.ltx`)

- `[addon]`:
  - `id = levels_0_4_alpha` (стиль соседнего пака `levels_0_3_alpha`);
  - `version = 0.1.0`, `type = location`;
  - `api_min = 0.1.0` — пак содержит `.script`.
- `[location]`:
  - `save_compat = 1`;
  - `name = st_level_pack_levels_0_4_alpha`, `description = …_descr`;
  - `preview = intro\intro_gw00_science_1` — экран загрузки из пака.

### Файлы в `gamedata\configs\`

| Файл | Как собран |
|---|---|
| `misc\simulation_objects_props.ltx` | Шаблоны `[default]`, `[default_*]`, `[actor]` взяты из базы (там `max_population`). Плюс 959 секций смартов 0.4. В ключах группировки переименованы в группировки базы (см. ниже). Секция есть у всех 728 смартов спавна. |
| `misc\simulation_objects_props_custom.ltx`, `creatures\game_relations_custom.ltx` | Пустые, с комментарием. Это данные редактора фракций: их запись уходит в `appdata\level_packs\levels_0_4_alpha\`. |
| `misc\simulations\default.ltx`, `default_custom.ltx` (копия) | Сделаны из `default.ltx` 0.4: 262 смарта. Отброшены 5 смартов, которых нет в спавне. Именные лидеры заменены на `<группировка>_sim_squad_leader` (30 замен), группировки переименованы. Каждый отряд проверен по `system.ltx` базы. |
| `misc\simulations\vs_*.ltx` (41), `survival_mode.ltx`, `empty.ltx` | Набор имён — как в базе. Источник — файлы 0.4. Для `vs_faction_1..10` и `vs_posleduden` файлов в 0.4 нет: они собраны из `vs_stalker` 0.4 со сменой группировки. |
| `plugins\new_game_start_locations\*.ltx` (46) | Имена файлов и секций — как в базе. `default`/`empty` — стартовые смарты 0.4, уровень взят из спавна. Для `vs_*` и `gw_survival` смарты базы отфильтрованы по спавну 0.4. Если секция опустела, подставлены `pre_sim_12`, `pre_baza1`, `pre_sim_3` (predban, как в 0.4). Позиционные секции (gvid/lvid) не переносились: их никто не читает. |
| `game_maps_single.ltx` | `[global_map]` и `global_rect` — из 0.4: они под его `ui_global_map.dds`. `weathers`/`music_tracks` — значения базы для общих уровней. Новым уровням назначены секции музыки базы, потому что музыка 0.4 лежит в `sounds\music\`, а в базе её нет. `[global_map_underground]` нет, подземки рисуются на общей карте, как в 0.4. |
| `misc\level_pack\level_links.ltx`, `ai_tweaks\simulation_objects.ltx` | `target_maps` из 0.4, плюс связь `labx27 <-> l02_garbage`. |
| `misc\trade\*.ltx` (13) | Профили, на которые ссылается логика 0.4 и которых нет в базе: `trade_csky_barman`, `kordon_blokpost`, `kordon_ferma`, `magazin_knigi`, `trade_haos`, `trade_eda`, `trade_zakat`, `bolota_mehdvor`, `kinoteatr_prometeu`, `predbanik_mirotvorec`, `rad_antenna_monolith`, `trade_b1_csky`, `trade_smart_terrain_6_4`. Формат как в базе: `profiles\profiles.ltx` (цены базы), `supplies_addons.ltx`, `[supplies_generic]` с родителями-ролями. В ассортименте оставлены только предметы, которые есть в базе. Проверено `utils\check_trade_supplies.py`: OK. |
| `scripts\` (1859 файлов) | Логика объектов и смартов спавна 0.4, ссылки пройдены рекурсивно. Ниже — правило для файлов, которые есть и в базе. |
| `sr_teleport_sections.ltx`, `misc\smart_terrain_masks.ltx` | Файлы 0.4 без изменений. |
| `misc\surge_manager.ltx` | Список укрытий 0.4, сверенный со спавном: 496 рестрикторов. |
| `text\rus|eng\st_level_pack_levels_0_4_alpha.xml` | 855 / 854 строк. Состав: название и описание пака, имена 11 новых уровней (подпись, `st_level_name_*`, `st_level_name_s_*`), 21 подсказка переходов `sr_to_*_lc`, 625 смартов (id = имя смарта, как в базе), 175 подписей аномалий. Русский текст — из 0.4 (`sim_script_to_text.script`, `st_levels.xml`), английский переведён. |

Правило для файлов `scripts\`, которые есть и в базе:

- 82 одинаковых не копировались.
- 111 взяты из 0.4: составы работ смартов и аномалии под спавн 0.4.
- 42 оставлены как в базе: это фиксы логики без новых имён.
- 37 исправлены: `same_faction` → `sameFaction`, имена NPC переименованных группировок, `trade_voenstal`/`trade_ryskuspecnaz` → `trade_kontrol`/`trade_vgr`, лидеры через `is_npc_match`, пропущенная `}` в `jup_b19_sr_zombied_squad`.

### `gamedata\scripts\gw_location_pack_data.script`

Это скрипт базы (UTF-8, CRLF), в котором заменены таблицы:

- `level_names`, `level_names_s` — 43 уровня;
- `uniqueSmarts` — 67 из `sim_smart` 0.4;
- `mutants_tier_by_lvl` — 40 уровней из `sim_tables` 0.4; отряды проверены по базе;
- `anomaly_zone_spots` — 175 из `pda` 0.4;
- `active_levels` — все 43 id. В 0.4 `y04_pole` (id 38) был исключён; здесь он включён, это обычный уровень;
- `labs` — 10 подземных уровней. В 0.4 туда ошибочно входил id 38;
- `level_offsets` — 43 из `sim_tables` 0.4.

Код загрузки `level_links` — из базы. Синтаксис проверен на `xray-16\bin\x64\Release\LuaJIT.dll`.

### Текстуры (`gamedata\textures\`)

- 1309 файлов, 509 МБ. Это текстуры геометрии уровней, которых нет в базе: 628 dds и 595 thm.
- Маски terrain 4 уровней.
- 38 карт `map\map_*`.
- `ui\ui_global_map.dds` из 0.4.
- 50 экранов загрузки `intro\intro_<уровень>_N.dds` для 10 новых уровней.

Меши, звуки и частицы копировать не понадобилось: всё есть в базе. `gamemtl.xr` 0.4 и базы совпадают побайтно.

### Переименования группировок

По позиции в `[game_relations] communities`:

- `adinkvizicia` → `deathsquadron`;
- `voenstal` → `kontrol`;
- `ryskuspecnaz` → `vgr`;
- `sby` → `dead`.

`terrorust` не группировка ни в 0.4, ни в базе.

Номера team (`plans\addons_api_support\17-…`) пак не трогает: `game_relations.ltx` — из базы.

### Что берётся из базы без копии

Эти файлы совпадают с 0.4 (с учётом переименований): `settings\allowed_respawn.ltx`, `plugins\faction_quick_travel.ltx`, `misc\task_manager.ltx`, `game_story_ids.ltx`, `game_spawn_story_ids.ltx`, `misc\smart_names.ltx`.

## 3. Проверка

`catalog\validator\gw_addon_tool.py check` с моим снимком базы `vdev`: **RESULT: READY**, ошибок нет.

| Находка | Что это |
|---|---|
| `namespace_string` | Новые id строк без префикса `levels_0_4_alpha_`. Так и должно быть: id задают движок и скрипты (имя уровня, имя смарта, `st_level_name_*`, `hint` переходов). |
| `merge_plan_unavailable` | Нет `gw_merge.exe`: какие заменённые текстовые файлы базы будут сливаться, не проверено. |
| `replaces_base` | Пак заменяет 2863 файла базы, но только пока он активен. |
| `package_unknown_file` (ожидается) | В корне пакета разрешены только `addon.ltx`, `README*`, `LICENSE*`, `CHANGELOG*`, а этот `PACK_NOTES.md` лежит в корне. Перед упаковкой его нужно убрать или перенести в `catalog\`. |

Размер `gamedata` — 8.9 ГБ, 7364 файла. Упаковка пойдёт частями по 2 ГиБ.

Не проверено: репозиторий и карточка `catalog\` (нет `--repo`), слияние через `gw_merge`.

## 4. Что не сделано или под вопросом

- **Шейдеры.** В `shaders.xr` базы нет 5 блендеров, которые используют уровни:
  - `levels\science_asfalt`, `levels\science_earth`, `levels\science_grass` — terrain `gw00_science`;
  - `def_shaders\def_aref_noblend`, `effects\water_no_env` — `l09_deadcity`.

  Без них вылета нет, но эти поверхности рисуются через `stub_default`. Собран `shaders.xr` базы с этими блендерами из 0.4: `C:\Users\ruut\AppData\Local\Temp\claude\36325194fd568bdd\77794319-86c3-4a04-b1b2-a7e5123f42a4\scratchpad\lvl04deps\shaders_merged.xr`, скрипт `merge_shaders.py` рядом. В пак он **не положен**: файл целиком перекрыл бы `shaders.xr` базы. Решать разработчику.
- **Ресурсы, которых нет нигде** (в 0.4 было так же): `terrain\terrain_deadcity_mask`, `terrain\terrain_l2_6_mask`, `map\map_labx27`, `act\act_green_stalker_head_bump(#)`.
- **Захардкоженные смарты базы.** Режимы vs и выживание завязаны на `pre_military_main`, а в спавне 0.4 его нет:
  - в режиме `vs_` лидер игрока не создаётся (`sim_brain.SMART_NAME_SPAWN_OWN_LEADER`);
  - запасная точка `VS_FALLBACK_START_SMART` не предлагается;
  - «Выживание» (`gw_survival_*`, `gw_game_modes`) в этом мире не работает.

  Таблицы базы по уровням (`dynamic_news_helper`, `level_weathers` — границы, `xr_statistic`) не знают новых уровней.
- **Логика** (наследие 0.4, вылетов нет, только предупреждения в логе):
  - схемы `alarm@`/`defence@` у работ Укрепрайона;
  - `sr_territory`, `companion@`;
  - 26 работ на отсутствующие `logic@`, 16 — на несуществующие файлы;
  - 275 звуковых тем и 4 диалога, которых нет;
  - переход `esc_space_restrictor_to_ds_tonnel` без секции.
- **Карты.** 13 карт уровней 0.4 с тем же `bound_rect`, что у базы, — 30 МБ. Их можно удалить, если раскладка совпадает.
- **Английские названия** переведены автоматически: АТП → "Motor Depot", аномалии — по смыслу. Стоит вычитать.
- **В торговых профилях** цены — из профилей базы, а не из таблиц 0.4 (свои таблицы `trade_generic_*` 0.4 не переносились). Предметы 0.4, которых нет в базе (например, `wpn_ak74m`, `pso`, `ekp`), выброшены.
- **Сам `all.spawn`** не пересобирался: объекты и смарты именно те, что были в 0.4.

## 5. Как проверить в игре

```bat
xrEngine.exe -addon_dir "E:\games\stalker\stalker_utils\GlobalWar_addons" -level_pack levels_0_4_alpha
```

Или в главном меню: `level_pack_list`, затем `level_pack_switch levels_0_4_alpha`.

Учтите: `-addon_dir` подключит и соседний `0.3-Alpha-levels` — это тоже пак, но активен только выбранный.

В логе (`GlobalWar\appdata\logs\openxray_ruut.log`, читать от последнего `Initializing File System`):

1. `* [level_pack] (active) 'levels_0_4_alpha' 0.1.0, save_compat 1`;
2. `* [slots] applying the content of the start: world 'gw_base' -> 'levels_0_4_alpha'`, затем `the content is applied`;
3. строк `does not ship` быть не должно;
4. новая игра: выбор группировки, старт на её смарте, загрузка уровня без `Can't create entity`, `FATAL! добавь смарт террейн`, `no terrain_mask`;
5. `[gw_eoc] find_targets: N level(s) with M link(s) from misc\level_pack\level_links.ltx` — без строки `levels not in the game graph ignored`;
6. ПДА: глобальная карта и подписи уровней, названия смартов, метки аномалий;
7. переходы между уровнями; экраны загрузки новых уровней; выброс и укрытия;
8. торговцы с профилями 0.4: Кордон, Болота, Предбанник и другие;
9. режим `vs_*`, редактор фракций (запись в `appdata\level_packs\levels_0_4_alpha\`);
10. сохранение, загрузка, `slot_select world core` и загрузка сейва пака — игра должна переключиться сама;
11. вид `gw00_science` и `l09_deadcity` (шейдеры, см. выше).

## 6. Риски

- Пак перекрывает около 2.9 тыс. файлов базы: логику `scripts\`, конфиги мира, текстуры. Если в базе правят эти файлы, в паке остаётся их старая версия.
- После пересборки `all.spawn` нужно поднять `save_compat`.
- Скрипты базы, которые читают мимо слоёв ФС (`axr_dynamic_spawn`), видят файлы базы.
- Сверка путей патрулей (`path_walk`, `path`/`reject_path`) не делалась: данных путей нет в разборе спавна.

## Вспомогательные данные

Генераторы и логи лежат в `C:\Users\ruut\AppData\Local\Temp\claude\36325194fd568bdd\77794319-86c3-4a04-b1b2-a7e5123f42a4\scratchpad\`. Папка временная.

- `me04\` — мои генераторы и логи:
  - `gen.py` → `gen_log.txt`;
  - `gen_lpd.py`;
  - `gen_text.py`;
  - `gen_trade.py`;
  - `strings_need.json`;
  - `translations.json`.
- `lvl04deps\` — ресурсы.
- `lp04\` — логика.
- `sp04.json` — разбор спавна.
