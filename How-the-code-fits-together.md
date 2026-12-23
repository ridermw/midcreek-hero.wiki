**The game is a Godot project: `game/main.gd` runs the menus and starts a level, and `game/level.gd` loads and runs one level from a text file.** To add a level you add a level file, a recorded route and a time budget, and then run the level tests. The level list is a fixed set of ten (`SHIPPED_IDS`), so a new level also needs a code change (see below).

## How a level is built

`game/level.gd` (`load_level`) reads a level file through these steps:

1. [`level_parser.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/level_parser.gd) splits the JSON header from the tile grid (a line `---` between them; 32 px cells). Symbols are listed in [`levels/LEGEND.md`](https://github.com/ridermw/midcreek-hero/blob/main/levels/LEGEND.md).
2. [`level_validator.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/level_validator.gd) rejects bad levels: 3 to 6 jobs, exactly 3 checkpoints, reachability.
3. [`background_set.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/background_set.gd) loads the background named in the header.
4. [`level_builder.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/level_builder.gd) makes solids and entities; jobs go to [`task_system.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/task_system.gd); the timer starts (not in Explore); checkpoints begin.

On death or time out the restore order is documented in the `_respawn` comment in `level.gd`; checkpoint data is in [`checkpoint_manager.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/checkpoint_manager.gd).

## How do I add a level?

1. Create `levels/NN-name.level` (the two digits are the id; `main.gd` `_scan_levels` finds it; a `00-` file is skipped). Copy the header fields from an existing level: `name`, `sla_seconds`, `par_seconds`, `music`, `background`, jobs and checkpoints.
2. Create `levels/routes/NN-name.route.json` with the same base name. A route is a list of steps such as `hold`, `wait`, `until_x`, `until_hazard`, `max_seconds`.
3. Add `"NN": seconds` to [`tests/route_budgets.json`](https://github.com/ridermw/midcreek-hero/blob/main/tests/route_budgets.json).
4. Check that the background exists in `art/cel-shift/environment/` ([Making art and sound](Making-art-and-sound)).
5. The list of ids the game shows and unlocks is `SHIPPED_IDS` in [`game/save_store.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/save_store.gd) (01 to 10). A level not in it is not scanned, so the file is ignored. Adding an eleventh level means changing that list, the final score screen and the CI loops in `.github/workflows/pages.yml`, which are owner-only; ask on the issue. Changing the save file format is also owner-only.
6. Run `tools/godot_test.sh tests/levels_test.gd LEVELS_TEST`, then `tests/route_test.gd` and, with `EXPANSION_ONLY=NN`, `tests/expansion_route_test.gd` ([Testing and publishing](Testing-and-publishing)).

Levels 01 to 05 and 06 to 15 (files for 11 to 15 stay, unused) were produced by scripts in [`tools/levels/`](https://github.com/ridermw/midcreek-hero/tree/main/tools/levels), and [`tests/test_level_layouts.py`](https://github.com/ridermw/midcreek-hero/blob/main/tests/test_level_layouts.py) requires the scripts to reproduce the shipped files exactly. If you change an existing level, change its script too.

## Where things live

| Area | Files |
|---|---|
| Menus, pause, mobile, `?route=NN` smoke mode | `game/main.gd`, `game/menus/`, `game/mobile_bridge.gd` |
| Hero | `game/player.gd`, `game/player_motor.gd`, `game/input_setup.gd` |
| Jobs | `game/task_system.gd`, `game/tasks/`, `game/entities/` |
| Hazards | `game/hazards/` |
| Rules | `game/health.gd`, `game/sla_timer.gd`, `game/score.gd`, `game/save_store.gd` |
| Look | `game/camera_rig.gd`, `game/feel.gd`, `game/background_set.gd` |
| Phone shell | `web/shell.html`, `web/mobile.js`, `web/mobile.css` |

Rules and numbers are on [How it plays](How-it-plays); do not copy them elsewhere.

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc). I did not add a test level to try the steps.
