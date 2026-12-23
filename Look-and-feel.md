**The game looks like a bright, clean data center seen from the side, drawn in pixel art.** Backgrounds are sized from the hero's eye level, the camera follows a little ahead of him, and small effects (dust, wipes, stars) add feel without delaying input. Sound is a set of public domain (CC0) music and effect files.

## Background perspective

One vanishing point sits about 62 px above the floor the hero stands on. Layers further away are smaller and move more slowly:

| Layer | Floor line | Scroll speed |
|---|---|---|
| Hero, platforms, objects | his feet | 1.0 |
| Equipment row | 6 px above his feet | 0.6 to 0.85 depending on the level |
| Far wall or outdoor view | 31 px above his feet | 0.5 |

A layer opts in with `floor_row` and `floor_above_feet` in its `manifest.json` ([example](https://github.com/ridermw/midcreek-hero/blob/main/art/cel-shift/environment/cold-aisle/manifest.json)). The rule is checked by [`tests/background_perspective_test.gd`](https://github.com/ridermw/midcreek-hero/blob/main/tests/background_perspective_test.gd). Levels 01 to 10 follow it. Levels 11 to 15 do not, and are not in the game ([#89](https://github.com/ridermw/midcreek-hero/issues/89)).

## Camera and feel

- The camera looks ahead of the hero, ignores small hops and follows falls and climbs quickly. Code: [`game/camera_rig.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/camera_rig.gd); test: `test_rig` in [`tests/polish_test.gd`](https://github.com/ridermw/midcreek-hero/blob/main/tests/polish_test.gd).
- Dust puffs on jump, landing, start, stop and turn; a small squash on landing ([`game/dust.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/dust.gd), [`game/feel.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/feel.gd), test [`tests/feel_test.gd`](https://github.com/ridermw/midcreek-hero/blob/main/tests/feel_test.gd)).
- A stepped screen wipe opens a level and follows a respawn ([`game/screen_wipe.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/screen_wipe.gd)). Finishing lands the stars one at a time.
- Effects never move the collision shape. With the browser's reduced motion setting on, wipes become fades and squash and shake are off.
- Background layers repeat enough to fill a wide phone view ([#107](https://github.com/ridermw/midcreek-hero/issues/107)).
- Pickups are drawn bigger so they read on a phone, and a soft halo marks each pickup and unfinished job you can use now ([`game/halo.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/halo.gd)); halos stay still with reduced motion.
- Level 05 is dark and lit around the hero; other levels are not.

## HUD

Health and the countdown stay at the top center, with Tasks at the top left and Pause at the top right on phones ([#45](https://github.com/ridermw/midcreek-hero/issues/45)). Hints depend on the input chosen in Settings; every input still works.

## Sound

Music and effect volumes are sliders in Settings and are saved. Where the files came from is on [Making art and sound](Making-art-and-sound).

## Heroes

Max and Jo ([#87](https://github.com/ridermw/midcreek-hero/issues/87)) have the same abilities. Their names are in [`game/hero_names.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/hero_names.gd); saved ids stay `man` and `woman`.

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc).
