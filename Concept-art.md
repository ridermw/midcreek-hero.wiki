**This page shows pictures from the repository and says whether the game uses each.** The game itself uses the Midcreek technicians, the tiles, props, hazards, UI and the background layers; the "hybrid" characters below are only ideas.

## Hero sprite sheet

![Man and woman Midcreek and hybrid sprite sheet](images/sprites-preview.png)

File: [`art/cel-shift/sprites/preview.png`](https://github.com/ridermw/midcreek-hero/blob/main/art/cel-shift/sprites/preview.png).
- **Midcreek rows (top two): used.** These are Max and Jo ([`game/animation_library.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/animation_library.gd) only loads `man-midcreek` and `woman-midcreek`).
- **Hybrid rows (bottom two): not used by the game.** These keep sword and shield silhouettes and effects. They appear only in the sprite viewer ([`viewer.gd`](https://github.com/ridermw/midcreek-hero/blob/main/viewer.gd)).

## Title picture

![Title artwork](images/title.png)

File: [`art/cel-shift/ui/frames/title/00.png`](https://github.com/ridermw/midcreek-hero/blob/main/art/cel-shift/ui/frames/title/00.png). Used for the title screen and loading screen.

## Background layers

Far layers are the distant wall or view. Equipment layers sit in front of them.

| Picture | Used by |
|---|---|
| ![Cold aisle far layer](images/far-cold-aisle.png) `environment/cold-aisle/far.png` | Level 01 |
| ![Cooling gallery far layer](images/far-cooling-gallery.png) `environment/cooling-gallery/far.png` | Level 06 |
| ![Fire response hall far layer](images/far-fire-response-hall.png) `environment/fire-response-hall/far.png` | Level 10 |

Each level has its own folder in [`art/cel-shift/environment/`](https://github.com/ridermw/midcreek-hero/tree/main/art/cel-shift/environment). Sizes and scroll speeds are on [Look and feel](Look-and-feel). The folder `environment/layers/` holds an older shared set read by [`game/environment.gd`](https://github.com/ridermw/midcreek-hero/blob/main/game/environment.gd); levels use their own folders.

## Other pictures

- Every level, as the player sees it: [Levels](Levels).
- The prompt that made each picture is kept in the wiki's sources folder, for example [`sources/work/prompts/spool.mock.md`](https://raw.githubusercontent.com/wiki/ridermw/midcreek-hero/sources/work/prompts/spool.mock.md) (kept in the wiki, see [Art sources](Art-sources)); how art is made is on [Making art and sound](Making-art-and-sound).

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc). Whether each far layer is in use was checked in the level manifests; I did not check each of the 197 source sheets.
