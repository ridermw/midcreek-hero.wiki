**A job is one work order in a level; each has a type that decides its steps.** There are 11 types: five original ones and six that arrived with levels 06 to 15. The steps shown to players are the text in [`game/help_content.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/help_content.gd); the pause menu help shows the same text.

Job types are listed in `TYPES` in [`game/task_system.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/task_system.gd). The rule for what a level may ask for is in [`game/level_validator.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/level_validator.gd). Buttons are on [How it plays](How-it-plays). Planned changes to jobs are in [#90](https://github.com/ridermw/midcreek-hero/issues/90) (close-up panel), [#91](https://github.com/ridermw/midcreek-hero/issues/91) (cable reeling) and [#71](https://github.com/ridermw/midcreek-hero/issues/71); this page describes what is in the game today.

## Original jobs

| Type | What you do |
|---|---|
| `repair` | Stand at a red rack and hold B until it finishes. Letting go cancels progress. |
| `fetch` | Press B at the matching PSU or DIMM to pick it up (one at a time), carry it to its marked rack, hold B to install. |
| `diagnose_repair` | Press B at a marked rack to open the find-the-red-lights panel. The world pauses. A taps to the next rack or blade (hold A to step in or out), B checks the rack or repairs the chosen blade. A wrong blade shakes the panel. Seeded faults, one to three per rack. See `game/mini_games/find_red_lights.gd`. |
| `reseat` | Press B at a cable port three times, each within one second. A wrong or late press resets it. The sequence is fixed by the job id ([`cable_port.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/entities/cable_port.gd)). |
| `reboot` | Press B at numbered switches 1, 2, 3 in order. Wrong order resets the group. |

## Later jobs

Defined in [`game/tasks/work_schema.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/tasks/work_schema.gd), with one class per type in [`game/tasks/`](https://github.com/ridermw/midcreek-hero/tree/main/game/tasks).

| Type | Steps |
|---|---|
| `run_cable` | Press B at the spool source, then at numbered anchors, then the destination. Placed anchors stay. A cable unspools behind the hero while the job is under way ([`cable_trail.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/entities/cable_trail.gd)). On level 08 some points open a close-up panel instead of a single press, set by a `games` list on the job in the level file (one entry per point, empty for a plain press): the upper tray uses clean tip at the first point and match signal at the last, the return route uses find the break at the first and clean tip at the last. Each panel takes presses only, so holding or pressing nothing never finishes it, mistakes never cost health, and panel time does not count toward the level timer. **Find the break** (`find_break.gd`): send a pulse with A, press B when it is over the drop in the line, not a small joint spike; twice, a little faster the second time; a soft cue sounds just before the mark window. **Clean the tip** (`clean_tip.gd`): A wipes wet to turn oil to film, B wipes dry to take off dust and film, until every spot is clear. **Match the signal** (`match_signal.gd`): A changes the height and B the spacing of your wave until it covers the faint one, then hold it for a moment; twice. After 3 mistakes in a row (3 overshoots for match the signal, 3 useless wipes for clean tip) the game eases. |
| `assemble_rack` | Collect chassis, PSU and DIMM one at a time. Install the chassis first. Hold B to test; interrupting keeps installed parts. |
| `extinguish_fire` | Collect the extinguisher, carry it to the fire, press B to open **sweep the flames** (`sweep_flames.gd`): a nozzle sweeps above five flames. Hold B to spray, press A to turn the nozzle. The tank refills only while B is up; flames regrow slowly. Holding B for ever never wins. After 3 empty tanks in a row the spray reaches further. Used in levels 10, 13, 14 and 15; no refill trip. |
| `restore_cooling` | Collect the filter, diagnose the controller, open the valve, then two close-up panels at the controller. **Lock it down** (`lock_down.gd`): three bolts, each with a marker going round it; press B as the marker crosses the notch, A flips its direction, each bolt is a little faster, a miss costs a short moment, and installing the filter happens when the third bolt is tight. **Hold the pressure** (`hold_pressure.gd`): hold A to turn the needle up and B to turn it down, as it drifts by itself, until the bar fills in the green; slipping to either end counts as a slip. This starts the fan and turns off the linked heat vent. |
| `contain_leak` | Collect the seal, close the supply valve, play **lock it down** to install the seal, then play **hold the pressure** at the drain. Draining happens when the bar fills; the floor stays solid. |
| `restore_power` | Collect the fuse, isolate the branch, install the fuse, then balance the load: B sends the next block left, A sends it right. Place 8 blocks and keep the two sides within 3 of each other. A trip clears the blocks and the same blocks come again; after 3 trips they get smaller. Power comes back the moment it finishes ([`balance_load.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/mini_games/balance_load.gd)). |

## Hazards a job can sit next to

Heat vents, spark arcs, patrolling and moving cable piles, drones, fire and electrified liquid. Their timings are in [`game/hazards/`](https://github.com/ridermw/midcreek-hero/tree/main/game/hazards) and [`levels/LEGEND.md`](https://github.com/ridermw/midcreek-hero/blob/main/levels/LEGEND.md). Which level uses which job is on [Levels](Levels).

Lock it down and hold the pressure are used by every cooling and leak job (levels 06, 09, 10, 11, 12, 14, 15). Holding one button or pressing nothing never finishes either. After 3 mistakes in a row (3 slips for the pressure, 3 misses for the bolts) the game eases: a wider green or window and a gentler drift or slower marker. Open follow-up: a sound cue before the notch for players who cannot see the marker.

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc).
