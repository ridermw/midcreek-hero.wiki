**Run the one test that matches your change with `tools/godot_test.sh`, then push; the `build` check runs everything else.** The camera is tested by `test_rig` in `tests/polish_test.gd`. A merge to `main` publishes the game at https://ridermw.github.io/midcreek-hero/.

## Run a test

```sh
tools/install_godot.sh
export PATH="$HOME/.local/bin:$PATH"
godot --headless --editor --path . --import
tools/godot_test.sh tests/polish_test.gd POLISH_TEST
```

The script takes a test file and its name in capitals. A test passes only when the script exits zero and prints `NAME_COMPLETE: N checks, 0 failures` ([`tools/godot_test.sh`](https://github.com/ridermw/midcreek-hero/blob/main/tools/godot_test.sh)). Other test types:

- Web: `node --test tests/*_test.cjs`. `tests/audio_guard_test.cjs` covers web sound: it is silenced while the page is hidden, and only the most recently opened or used copy of the game makes sound (older copies get it back on a tap, click, key or controller button). `tests/audio_guard_browser_test.mjs` checks the same on an exported build in a real browser; it needs Playwright and is not run in CI.
- Python: `python3 -m pip install -r tools/requirements.txt`, then `python3 -m unittest discover -s tests -p 'test_*.py'` (audio tests also need `ffmpeg`)

## Which test covers what

| Area | Test |
|---|---|
| **Camera** (look-ahead, hops, falls) | [`tests/polish_test.gd`](https://github.com/ridermw/midcreek-hero/blob/main/tests/polish_test.gd), `test_rig` |
| Dust, squash, shake | `tests/feel_test.gd` |
| Health, timer, score, saves | `tests/health_test.gd`, `tests/sla_timer_test.gd`, `tests/save_store_test.gd` |
| Checkpoints and respawn | `tests/checkpoint_test.gd` |
| Jobs | `tests/task_system_test.gd`, `tests/rack_work_test.gd`, `tests/cable_work_test.gd`, `tests/fire_work_test.gd`, `tests/service_work_test.gd` |
| Level files | `tests/levels_test.gd`, `tests/level_validator_test.gd` |
| Every level can be finished | `tests/route_test.gd`, `tests/expansion_route_test.gd` (`EXPANSION_ONLY=01,02`) |
| Explore | `tests/explore_test.gd` |
| Final score and halos | `tests/final_score_test.gd`, `tests/halo_test.gd` |
| HUD and menus | `tests/hud_test.gd`, `tests/main_flow_test.gd` |
| Phone controls | `tests/mobile_input_test.gd`, `tests/mobile_web_test.cjs`, `tests/mobile_browser_test.mjs` |
| Backgrounds | `tests/background_perspective_test.gd`, `tests/background_manifest_test.gd` |
| Art files | `tests/test_asset_pipeline.py` |
| Export | `tests/export_test.gd`, `tests/test_export_budget.py` |

Use the same names to find a test for other code: they are in [`tests/`](https://github.com/ridermw/midcreek-hero/tree/main/tests).

## The checks on a pull request

The workflow is [`.github/workflows/pages.yml`](https://github.com/ridermw/midcreek-hero/blob/main/.github/workflows/pages.yml) (owner-only). A pull request runs `assets`, `game-tests`, `routes` and `export`; the single required check is `build`, which needs all of them. `routes` replays the routes of levels 01 to 10 for both heroes and plays each through the main scene; levels 11 to 15 are paused and can be run with `EXPANSION_ONLY`. A change to game or web code must come with a new or edited test that fails on the old code ([`tools/prove_tests.py`](https://github.com/ridermw/midcreek-hero/blob/main/tools/prove_tests.py)); only the owner may skip that with the `no-test-proof` label. Never weaken a test or route budget to pass.

## Publishing

A push to `main` runs only the export and then deploys to GitHub Pages; the other checks already passed on the pull request. The game is exported with Godot 4.7.2 as a single-threaded Web build. To look at a branch in a browser, run `tools/install_godot.sh --web` and export as the README describes. `?route=NN` on the live link plays a recorded route, which is how screenshots of a level are taken.

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc). I ran `polish_test.gd` (32 checks) and `levels_test.gd` (33 checks), both passing; I did not run the full suite.
