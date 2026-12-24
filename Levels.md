**Each level is a hand-built room with three checkpoints and three to six jobs.** The game has levels 01 to 10; 01 to 05 are the original set. Levels 11 to 15 are not in the game ([#89](https://github.com/ridermw/midcreek-hero/issues/89)); their files stay in the repository (see the end of this page). Pictures 01 to 05 are live-game captures (desktop, 1280 x 720); 06 to 10 are native captures from the repository, so they show less of the HUD. Time limit, par and name of each level are in its file in [`levels/`](https://github.com/ridermw/midcreek-hero/tree/main/levels); job names are explained on [Jobs and mini-games](Jobs-and-mini-games).

| Level | What makes it different | Jobs | Hazards |
|---|---|---|---|
| **01 Cold Aisle Onboarding** <img src="images/level-01.png" width="160"> | First level: run, jump, repair. Draws no hint words (#74): a floor gap, a lit machine with the part's shape and colour, and an exit that opens. Screen readers still get the instructions. Not yet tried by a first-time player. | Repair racks (one optional) | Patrolling cable piles |
| **02 Hot Aisle** <img src="images/level-02.png" width="160"> | Carry a part, then diagnose before repairing. | Fetch, diagnose and repair, repair | Heat vents, cable piles |
| **03 Cable Jungle** <img src="images/level-03.png" width="160"> | Cable trays and ladders. | Reseat cables, fetch, repair | Moving cable piles |
| **04 Power Room** <img src="images/level-04.png" width="160"> | Lifts and the ordered switch reboot. | Reboot, diagnose and repair, fetch, repair | Spark arcs |
| **05 Outage Night** <img src="images/level-05.png" width="160"> | Dark level. Mixes every original job. | Reseat, diagnose, fetch, reboot, a row of four racks | Drones, arcs, vents, piles |
| **06 Cooling Gallery** <img src="images/level-06.png" width="160"> | Cooling, leak and cable jobs with electrified liquid. | Cooling, leak, cable | Electrified liquid, heat vent |
| **07 Operations Suite** <img src="images/level-07.png" width="160"> | Rack, cable and power jobs; ladders | Assemble rack, cable, power | None |
| **08 Fiber Exchange** <img src="images/level-08.png" width="160"> | Two cable runs and a rack | Cable (two, with find the break, clean the tip and match the signal panels), assemble rack | None |
| **09 Loading Yard** <img src="images/level-09.png" width="160"> | Rack, leak and power jobs | Assemble rack, leak, power. The seal is across the water: carry the chassis over the catwalk first, or cross empty-handed and walk it all later (about 11 s slower, no restart) | Electrified liquid |
| **10 Fire Response Hall** <img src="images/level-10.png" width="160"> | Two fires and a cooling job | Fire (two), cooling | Fire, heat vent |

Levels 03 to 10 also draw no hint words ([#92](https://github.com/ridermw/midcreek-hero/issues/92)). Switches and work sites show pips for their number plus a symbol and colour per work order (supplies share it), a refill is a circling arrow, a missing filter shows the filter's picture over the controller, and the task list shows a done or open box plus a picture per job ([#154](https://github.com/ridermw/midcreek-hero/issues/154)): a work order wears the same symbol and colour as its station and supplies, other jobs get one shape per kind, optional jobs are dimmed. Screen readers still get every instruction. Not yet tried by a first-time player or on a real phone.

Slide was removed ([#88](https://github.com/ridermw/midcreek-hero/issues/88)); **Training A** ([#76](https://github.com/ridermw/midcreek-hero/issues/76)) is the first row of the work-orders list. It has no clock, stars or score and saves nothing. It teaches, one station at a time and with no instruction text, running and the pit, the ladder, the lift, the five job types behind gates, each hazard, and coolant. A hit returns you to the station start with finished jobs kept. Skip is always on screen (a button, and "Skip training" in the pause menu); reaching the exit or skipping returns to the list. It has not been tried by a first-time player. The plan for training levels and hint changes is under [#71](https://github.com/ridermw/midcreek-hero/issues/71).

**Training B** ([#77](https://github.com/ridermw/midcreek-hero/issues/77)) sits on the list between levels 05 and 06, and the level 05 results screen offers it beside the next work order. It works like Training A (no clock, stars, score or instruction text, nothing saved, Skip always on screen, a hit returns you to the station start with finished jobs kept) and has six gated stations, one for each job and hazard that levels 06 to 10 add: running a cable, restoring cooling past a heat vent, containing a leak behind electrified liquid (it plays the death reaction but costs nothing), assembling a rack with a carried-item swap, restoring power by balancing a load, and putting out a fire. The Training A test also checks that levels 06 to 10 are covered. It has not been tried by a first-time player or on a real phone, and level 08's cable-site mini-games are not taught.

## How hard are they?

Automated routes finish each of the ten levels, and `tests/route_budgets.json` limits how long they take. That does not measure how hard a level is for people; no player observations have been collected yet ([#61](https://github.com/ridermw/midcreek-hero/issues/61)). Time limits and par are authored values, not calculated.

## Levels 11 to 15 (not in the game)

Pump Station, Rooftop Air Handlers, Generator Courtyard, Facility Approach and Expansion Site. Their level files, routes and art remain, and results an old save holds for them are kept but not shown; they are no longer in the level list or Explore, and CI no longer replays them ([#89](https://github.com/ridermw/midcreek-hero/issues/89)). Their routes for 12 and 14 also use Slide.

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc): jobs and hazards counted from the level files.
