**A job is one work order in a level; each has a type that decides its steps.** There are 11 types: five original ones and six that arrived with levels 06 to 15. The steps shown to players are the text in [`game/help_content.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/help_content.gd); the pause menu help shows the same text.

Job types are listed in `TYPES` in [`game/task_system.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/task_system.gd). The rule for what a level may ask for is in [`game/level_validator.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/level_validator.gd). Buttons are on [How it plays](How-it-plays). Planned changes to jobs are in [#90](https://github.com/ridermw/midcreek-hero/issues/90) (close-up panel), [#91](https://github.com/ridermw/midcreek-hero/issues/91) (cable reeling) and [#71](https://github.com/ridermw/midcreek-hero/issues/71); this page describes what is in the game today.

## Original jobs

| Type | What you do |
|---|---|
| `repair` | Stand at a red rack and hold Repair until it finishes. Letting go cancels progress. |
| `fetch` | Walk over the matching PSU or DIMM to pick it up (one at a time), carry it to its marked rack, hold Repair to install. |
| `diagnose_repair` | Press Diagnose at a marked rack and wait, then hold Repair. |
| `reseat` | Press Repair at a cable port, then press the three buttons shown, each within one second. A wrong or late press resets it. The sequence is fixed by the job id ([`cable_port.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/entities/cable_port.gd)). |
| `reboot` | Press Repair at numbered switches 1, 2, 3 in order. Wrong order resets the group. |

## Later jobs

Defined in [`game/tasks/work_schema.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/tasks/work_schema.gd), with one class per type in [`game/tasks/`](https://github.com/ridermw/midcreek-hero/tree/main/game/tasks).

| Type | Steps |
|---|---|
| `run_cable` | Press Repair at the spool source, then at numbered anchors, then the destination. Placed anchors stay. A cable unspools behind the hero while the job is under way ([`cable_trail.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/entities/cable_trail.gd)). |
| `assemble_rack` | Collect chassis, PSU and DIMM one at a time. Install the chassis first. Hold Diagnose to test; interrupting keeps installed parts. |
| `extinguish_fire` | Collect the extinguisher, hold Repair from the safe position; release keeps progress. Refill at the source when empty. |
| `restore_cooling` | Collect the filter, diagnose the controller, open the valve, install the filter, hold Repair to verify the fan. This turns off the linked heat vent. |
| `contain_leak` | Collect the seal, close the supply valve, install the seal, then hold Repair at the drain. Partial drainage stays and the floor remains solid. |
| `restore_power` | Collect the fuse, isolate the branch, install the fuse, hold Diagnose to test continuity, press Repair to energize. |

## Hazards a job can sit next to

Heat vents, spark arcs, patrolling and moving cable piles, drones, fire and electrified liquid. Their timings are in [`game/hazards/`](https://github.com/ridermw/midcreek-hero/tree/main/game/hazards) and [`levels/LEGEND.md`](https://github.com/ridermw/midcreek-hero/blob/main/levels/LEGEND.md). Which level uses which job is on [Levels](Levels).

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc).
