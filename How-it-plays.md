**Finish every required job in a level, then reach the exit before the time limit.** There are 10 levels; after the last one a final score screen adds up your stars. You run, jump and climb, repair equipment, dodge hazards and earn up to three stars. Optional jobs improve your result but are not needed to leave.

## Controls today

| Action | Keyboard | Gamepad |
|---|---|---|
| Run | A and D, or arrows | Left stick or D pad |
| Climb a ladder | W or Up, S or Down | Left stick or D pad |
| Jump (hold for higher) | Space | A |
| B: do the thing in front of you (press or hold, shown by its picture) | E or Q | B, X or Y |
| Pause | Escape or P | Start |

Key bindings are set in [`game/input_setup.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/input_setup.gd). The hero has one speed. There are two buttons: A jumps and B does the one thing nearest you. B shows a hand (pick up), wrench (repair), magnifier (diagnose), switch, plug or door, or a gray dot when there is nothing to do; a ring around it means hold. Diagnose is B, which opens a panel next to the rack and pauses the world. The panel sits above, beside or below the rack, whichever is nearest and clear of the timer and the Full screen, Pause and Tasks buttons, and its pointer shows which rack it is for (hidden if it cannot reach it); A and B then pick a rack and blade.

**Phones** (touch screens with a short edge up to 600 CSS px and a long edge up to 1000; detection is in [`web/mobile.js`](https://github.com/ridermw/midcreek-hero/blob/main/web/mobile.js)): touch the left half and drag to run or climb. Two round buttons sit at the lower right: green A (jump) higher and orange B lower, to A's left. B changes picture to match what it does. Screen readers keep direction buttons without a visible Move button. Timer and health are at the top center; Tasks is top left and Pause top right.

## Rules

| Thing | What happens | Decided in |
|---|---|---|
| Health | 5 segments; a hit costs one, then 1 second of protection. Coolant restores one. | [`health.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/health.gd) |
| Time | A countdown set by each level (`sla_seconds`). At 30 seconds left the countdown shows TIME LOW. | [`sla_timer.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/sla_timer.gd) |
| Stars | Finish under par with at most 1 hit: 3. Under par with more hits: 2. Over par: 1. | [`score.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/score.gd) |
| Checkpoints | Three per level, reached in order. Dying or running out of time returns you to the last one with its job progress; the clock is restored to what it was there, but never below 30 seconds. | [`checkpoint_manager.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/checkpoint_manager.gd) |
| Level ends | The left and right ends stop the hero instead of respawning ([#70](https://github.com/ridermw/midcreek-hero/issues/70)). | [`level.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/level.gd) |
| Electrified liquid | Touching it ends your health at once; you return to the checkpoint after a short reaction. | [`health.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/health.gd) |

## Final score

Finishing level 10 shows its results, then a final screen: total stars out of 30, the total of your best times, optional jobs done, and one grade from S (every star) to D. If a level is unfinished the screen lists it and gives no grade. **Final score** on the level list reopens it once level 10 is finished. It is computed from saved results only ([`game/final_score.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/final_score.gd)).

## Explore

On the title screen choose **Explore** to wander levels 01 to 10 with no timer and an open exit. Reaching the exit returns you to the level list. Explore never records results or unlocks levels.

## Saves

Stars, best times, optional counts, unlocked levels, the chosen hero and volume settings are saved in the browser, in a file with `"version": 1` ([`save_store.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/save_store.gd)). Finishing a level unlocks the next. Old results for levels 11 to 15 are kept but not shown. Do not change this format without an issue that asks for it.

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc).
