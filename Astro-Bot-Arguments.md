# ASTRO BOT (PPSA21564) Startup Arguments

Source: `F:\PS5\ASTRO BOT-PPSA21564-v01.018\PPSA21564\eboot.bin` (259,312,827 bytes) + `data/prein/*.xml` on disk.

## PART 1 — Simple

Think of `args.txt` as a cheat note you slip to the game before it wakes up.

File: `PPSA21564/args.txt` (loaded as `/app0/args.txt` by the game).

Current content:

```text
-package -sequence product -mode product -odxBinary -perfDisplay false -debugDisplay false -debugInput false
```

How to use:

1. Close the game.
2. Open `args.txt` in Notepad.
3. Add / change words, save.
4. Start the game. It reads the line on boot. It logs with `ARGS: file: %s` / `ARGS: line: %s`.

What each word in the default line means:

- `-package` = "I am a real packaged game, not a dev build."
- `-sequence product` = "Use the real retail level list." Alternative is `demo`.
- `-mode product` = "Run in retail mode."
- `-odxBinary` = "Load fast binary level cache, don't re-parse text."
- `-perfDisplay true` = "Show FPS/perf numbers." Use `false` or `none` to hide.
- `-debugDisplay false` = "Hide debug drawing." Use `true` to show.
- `-debugInput false` = "Hide debug input." Use `true` to show.
- `-skipIntro` = "Skip logos and intro movies, go straight to game."

Quick recipes (replace whole `args.txt` line):

Fast boot to hub:

```text
-package -sequence product -mode product -odxBinary -skipIntro -perfDisplay false -debugDisplay false -debugInput false -lvl hub_crashsite
```

Boot straight to a level:

```text
-package -sequence product -mode product -odxBinary -skipIntro -lvl underwater_aerial_garden
-package -sequence product -mode product -odxBinary -skipIntro -lvl booster_construction
-package -sequence product -mode product -odxBinary -skipIntro -lvl enemy_gorilla
-package -sequence product -mode product -odxBinary -skipIntro -lvl final_stage
-package -sequence product -mode product -odxBinary -skipIntro -lvl worldmap
```

Boot to title / test:

```text
-package -sequence product -mode product -odxBinary -skipIntro -title
-package -sequence product -mode product -odxBinary -skipIntro -title title_controller_ship
-package -sequence product -mode product -odxBinary -skipIntro -test
```

Offline / no network hang:

```text
-package -sequence product -mode product -odxBinary -skipIntro -psnNego -p2pWatchDog
```

Show everything for debugging:

```text
-package -sequence product -mode product -odxBinary -skipIntro -perfDisplay true -debugDisplay true -debugInput true -debugSettings
```

Rule: `-lvl`, `-room`, `-intent`, `-title` want a level `File` name (see level list below). If the name is wrong the game prints `PauseMenu returned invalid transition. Jump to WorldMap.` and drops you at worldmap.

---

## PART 2 — Detailed

### How this was extracted

- `eboot.bin` = 416-byte container + ELF at `0x1A0` (`7F 45 4C 46` at fileoff 416). Strings (~1.65M null-terminated tokens) at ~134-139 MB.
- Split binary on `0x00`, kept `2..300` byte printable tokens. Matched `^-[A-Za-z]`.
- 231 raw dash tokens, mostly noise (Havok `-jk -x -P`, asset `-Camera- -BASICS-`, props `-Duration -MicInput*`). Filtered to ~29 real engine CLI flags: long lowercase names, count 1, no trailing `-`.
- Cross-checked with `/app0/args.txt @0x8113ADC`, `ARGS: file: %s @0x8144432`, `ARGS: line: %s @0x81A59E3`, adjacent string literals, and `data/prein/product_levels.xml` (125 levels), `demo_levels.xml` (19), `review_levels.xml` (2224), `user_test_levels.xml` (141), `levels/` dirs (184).
- `ForceLangEn @0x80991B1` + `/usb0 @0x80991BD` sit right before `========main()=========` — legacy flags.

Confidence: HIGH for the 8 args in `args.txt`. MEDIUM-HIGH for the rest (name + adjacency + source path evidence, no assembly decompile).

### Full argument table

| Arg              | Fileoff     | Type          | Values                      | What it does                                                                                                                                                                                                             |
| ---------------- | ----------- | ------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `-package`       | `0x8099227` | flag          | —                           | Packaged/product boot path. After `main()`, near `German/Romanian`.                                                                                                                                                      |
| `-sequence`      | `0x835EF03` | string        | `product`, `demo`           | Which `data/prein/<value>_levels.xml` to use. `product_levels.xml` vs `demo_levels.xml`. `Can't use ResetLevel in product sequence`.                                                                                     |
| `-mode`          | `0x81D673B` | string        | `product`, `demo`           | Retail vs demo mode.                                                                                                                                                                                                     |
| `-odxBinary`     | `0x8174241` | flag          | —                           | Use binary ODX cache. Adjacent `-automation`, `/app0/debuginfo.txt`.                                                                                                                                                     |
| `-automation`    | `0x817424C` | flag          | —                           | Automation/CI run. Reads `/app0/debuginfo.txt` (P4 `Change 268610`, git `5c2a77065d`).                                                                                                                                   |
| `-perfDisplay`   | `0x8269192` | bool/enum     | `true`, `false`, `none`     | Perf HUD. Table shows `demo \| -perfDisplay \| none`. `args.txt` uses `true`.                                                                                                                                            |
| `-debugDisplay`  | `0x812C376` | bool          | `true`, `false`             | Debug draw overlay.                                                                                                                                                                                                      |
| `-debugInput`    | `0x8281FCF` | bool          | `true`, `false`             | Debug input. Next to `data/host_read_files.txt`.                                                                                                                                                                         |
| `-skipIntro`     | `0x81E0C08` | flag          | —                           | Skip intro, go to `ProductNextSequence`. Different from `DebugSkipIntro` prop `@0x809CC35`.                                                                                                                              |
| `-showLogo`      | `0x8105308` | flag          | —                           | Force `ps_logo`/`team_logo`. Inverse of `-skipIntro`.                                                                                                                                                                    |
| `-odx`           | `0x80EC8B4` | string?       | path                        | ODX text path override (vs `-odxBinary`).                                                                                                                                                                                |
| `-lvl`           | `0x814A050` | string        | level `File`                | Direct level boot. See list below.                                                                                                                                                                                       |
| `-room`          | `0x8083393` | string        | room/level `File`           | ShareService room boot. `ShareService.cpp \| speedrun_springpunch \| -room` — default `speedrun_springpunch`. Try any level `File`. Also `Room0`, `PauseMenuRoom`, `FinalBossRoomFinisher` exist as room objects.        |
| `-intent`        | `0x82D449E` | string        | level `File` / intent event | PSN GameIntent boot. `/host/ \| -intent \| ProductNextSequence::EnterState \| GameIntent::Extract`. Logs: `Set next level by intent: %s`, `Parse intent: %s`, `Get game intent event: "%s"`, `Unknown GameIntent event`. |
| `-title`         | `0x80A37BB` | flag/string   | — or `File`                 | Boot to title. Adjacent `-test`, `StartLevel %s`, `data/prein/save_data/next_sequence.xml`. Bare `-title` or `-title title_controller_ship` / `-title test_title_hub`.                                                   |
| `-test`          | `0x80A3779` | flag          | —                           | Boot to test path. Paired with `-title`.                                                                                                                                                                                 |
| `-worldmap`      | `0x828C202` | flag/string   | — or level                  | Boot to worldmap. Next to `ProductNextSequence`, `overrideLevel`, `data/debug_menu_def.xml`, `collectible_viewer`.                                                                                                       |
| `-finalStage`    | `0x825AB77` | flag/string   | —                           | Jump to final stage. See `FinalStageState::kFinalBoss...`, `FinalStagePlayType::...`.                                                                                                                                    |
| `-viewer`        | `0x81D967F` | flag          | —                           | Asset viewer. Prev `ps5_builder_plate`, next `NonFreezeTime`. Try with `collectible_viewer`, `ps5_builder_plate`.                                                                                                        |
| `-app0`          | `0x80B18E4` | string?       | path                        | Override `/app0/` mount. Prev `/app0/`.                                                                                                                                                                                  |
| `-audio`         | `0x81A59E3` | flag/string   | —                           | Audio debug. Right after `ARGS: line: %s`.                                                                                                                                                                               |
| `-ds4`           | `0x817DC1E` | flag          | —                           | Force DS4 path. Next to `ChangeLevelByDpad`.                                                                                                                                                                             |
| `-psnNego`       | `0x81169F4` | flag          | —                           | Disable PSN negotiation (offline).                                                                                                                                                                                       |
| `-p2pWatchDog`   | `0x82E2DDE` | flag          | —                           | Disable P2P watchdog (offline).                                                                                                                                                                                          |
| `-debugSettings` | `0x81E0C8B` | flag          | —                           | Open debug settings. Next to `-skipIntro`, `whenStarted`.                                                                                                                                                                |
| `-debugHostRead` | `0x8344787` | flag          | —                           | Redirect reads to `/host/%ASOBI_ROOT%/...`, e.g. `target/data/debugRestoreArgs.txt`.                                                                                                                                     |
| `-noResident`    | `0x835C4FB` | flag          | —                           | Skip resident preload. Next to `AppContent.cpp`.                                                                                                                                                                         |
| `-forceBaseMode` | `0x81EF28E` | flag          | —                           | Force base PS5 mode, no Pro path.                                                                                                                                                                                        |
| `ForceLangEn`    | `0x80991B1` | flag, no dash | —                           | Force English. Before `main()`.                                                                                                                                                                                          |
| `/usb0`          | `0x80991BD` | path, no dash | —                           | USB mount. Before `main()`.                                                                                                                                                                                              |

Not startup args (false positives): `-A -B -P -Y -x -f -jk...` (Havok/math), `-Camera- -BASICS- -Chainsaw- -Hammer- -Rocket-` (trailing-dash asset groups), `-Duration -MicInputThreshold -MicInputAverageNum -MicInputMinLevel -IsMuteOrNotEmbeddedMic` (level/object props surrounded by meshes, not CLI).

### Levels (`-lvl`, `-room`, `-intent`, `-title` values)

`File` = folder under `data/prein/levels/`. Full `product_levels.xml` (125):

```text
title_controller_ship  # Title
intro_next  # Intro
worldmap  # World Map
robot_builder_next  # Robot Builder
interactive_credit_00  # Interactive Credits
non_interactive_credit  # Non Interactive Credits
ending_boss_after_credit  # Ending Boss After Credit
ui_pause_next  # Pause Menu (In Game)
ui_pause_hub  # Pause Menu (Hub)
ui_pause_simple  # Pause Menu (Simple)
ui_pause_cinematics  # Pause Menu (Cinematics)
ps_logo  # PS Logo
team_logo  # Team Logo
collectible_viewer  # Collectible Viewer
bot_character_data  # VIP Bots
astro_skin_data  # Astro Skin
controller_skin_data  # Controller Skin
ui_photo_mode  # Photo Mode UI
ui_blueprint  # Blueprint UI
ui_camera_reset  # Camera Reset UI
hub_crashsite  # Crashsite
hub_crashsite_diorama  # Diorama 1
diorama_controller_skin  # Diorama 2
diorama_astro_skin  # Diorama 3
diorama_zoo  # Diorama 4
underwater_aerial_garden  # G1 - Aerial Garden
bumper_enemy_snowy_canyon  # G1 - Snowy Canyon
spring_punch_sky_aztec  # G1 - Sky Aztec
booster_construction  # G1 - Construction
big_hand_pirate_island  # G2 - Pirate Island
mini_astro_clock_tower  # G2 - Clock Tower
path_maker_mana_tree  # G2 - Mana Tree
spring_punch_monster_cave  # G2 - Monster Cave
timestop_casino  # G3 - Casino
sponge_dirty_bath  # G3 - Dirty Bath
gulliver_island  # G3 - Gulliver
rocket_hourglass  # G3 - Hourglass
pot_treasure_cave  # G4 - Treasure Cave
mini_giants_garden  # G4 - Giants Garden
penguin_atlantis  # G4 - Atlantis
time_stopper_ghost_world  # G4 - Horror Time
booster_magic_lamp  # G5 - Big Tornado
rotating_level_day_and_night  # G5 - Day and Night
ice_iceberg  # G5 - Iceberg
rocket_space_station  # G5 - Space Station
small_pot_lava  # G5 - Lava Ship
final_shooting  # G6 - Final Shooting
final_stage  # G6 - Final Stage
spin_drill_natural_cave  # G1 - Natural Cave
jack_in_the_box  # G1 - Weather Station
picup_light  # G2 - Light Pickup
voxel_world  # G2 - Voxel World
volcano_mountain  # G3 - Volcano
light_gadget_graveyard  # G3 - Graveyard
shuriken_ninja_castle  # G4 - Ninja Castle
mini_rocket_chain  # G4 - Rocket Pull Chain
hoover_beach  # G5 - Hoover Beach
bonus_path_maker_mix  # G5 - Path Maker Mix
cymbal_party_land  # FINAL - Party Land
fragile_battle_1, fragile_battle_2, fragile_battle_3, fragile_battle_4, fragile_battle_5
voxel_challenge_1, voxel_challenge_2, voxel_challenge_3, voxel_challenge_4, voxel_challenge_5
armadillo_challenge_1, armadillo_challenge_2
miniboss_challenge_genie  # G5 - Genie
symbol_triangle, symbol_circle, symbol_square, symbol_cross
symbol_challenge_triangle1-4, circle1-4, square1-4, cross1-4
symbol_challenge_all  # Hub Final
enemy_gorilla, enemy_taco, enemy_snake, enemy_chameleon, enemy_bird, enemy_final
hero_ape_escape, hero_kratos, hero_drake, hero_locoroco, hero_aloy
ps5_builder_memory, ps5_builder_ssd, ps5_builder_gpu, ps5_builder_cooling, ps5_builder_plate
speedrun_booster, speedrun_pathmaker_ice, speedrun_springpunch, speedrun_inflator, speedrun_bighand
dlc_christmas  # Christmas
hard_timestop, hard_booster, hard_rocket, hard_cymbals, hard_pot, hard_spring_punch, hard_path_maker, hard_bighand, hard_inflator, hard_mega_mix
```

`demo_levels.xml` (19): `worldmap_demo2`, `underwater_aerial_garden`, `booster_construction`, `enemy_gorilla`, `hero_ape_escape`, `spring_punch_sky_aztec`, `bumper_enemy_snowy_canyon`, `title_controller_ship_demo`, `ps_logo`, `team_logo`, `ui_pause_hub`, `ui_pause_next`, `demo_end`, etc.

Extra pools: `review_levels.xml` (2224 tech/test maps, e.g. `enemy_gorilla_boss_test_03`, `test_title_hub`, `opening_next`), `user_test_levels.xml` (141, e.g. `Booster_Construction`, `Hero_Kratos_02`), `astros_playroom_levels.xml` (45). List them with: `levels/` has 184 dirs on disk.

### Intents (`-intent`)

Takes same level `File`. Engine logs `Set next level by intent: %s`. Examples:

```text
-intent hub_crashsite
-intent worldmap
-intent final_stage
-intent underwater_aerial_garden
-intent enemy_final
```

PSN `GameIntent` path (`NpGameIntent.cpp`, `libSceNpGameIntent`) also emits `GameIntent::Extract`, `Intent has dropped (disabled)`. No fixed enum in strings — the level name is the intent payload.

### Rooms (`-room`)

Default in binary is `speedrun_springpunch`. Try:

```text
-room speedrun_springpunch
-room hub_crashsite
-room worldmap
-room final_stage
```

Room objects seen: `Room0`, `PauseMenuRoom` (`Loading PauseMenuRoom`), `FinalBossRoomFinisher`, `QuitRoom`. These are sub-room names, not boot args, but useful if `-room` accepts them.

### Titles (`-title`, `-test`)

```text
-title
-title title_controller_ship
-title test_title_hub
-title title_controller_ship_demo
-test
```

`test_title_hub`, `title_controller_ship`, `title_only_background` (review), `title_new` (playroom) are valid title maps.

### Other files

- `args copy.txt`: same as `args.txt` but `-perfDisplay false`.
- `debuginfo.txt`: `Change 268610 ... asobi_automation04`, git `5c2a77065d ... Yuki Miyamae: Update engine` — read when `-automation` is used.
- `param.sfx`: `PPSA21559/21564/21567/21568`, savedata transfer from `PPSA01325`.
