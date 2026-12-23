**This page lists choices already made, with the issue or pull request that holds the reason.** Read it before changing something here, and put new decisions in an issue first. When this page and the code disagree, the code and its tests are right.

## Owner direction (2026-12-23, under [#71](https://github.com/ridermw/midcreek-hero/issues/71))

| Decision | Status | Why / where |
|---|---|---|
| Simple controls: move, jump and one action | Planned ([#63](https://github.com/ridermw/midcreek-hero/issues/63)) | Part of the goal "simple controls, no text hints, harder decisions". |
| **Remove Slide** | Planned, **not done yet** ([#88](https://github.com/ridermw/midcreek-hero/issues/88)) | "Slide is an extra button that is rarely needed." Slide is still in the game today. Levels 03 and 05 recorded routes use it, so those obstacles change when it goes. On 2026-10-05 it had been kept ([`TODOS.md`](https://github.com/ridermw/midcreek-hero/blob/main/TODOS.md)); #71 and #88 replace that. |
| End the game at level 10 with an overall score | Done ([#89](https://github.com/ridermw/midcreek-hero/issues/89)) | Levels 11 to 15 stay in the repository but not in the game. |
| Jobs open a close-up panel | Planned ([#90](https://github.com/ridermw/midcreek-hero/issues/90)) | |
| Cable ports become a reeling game | Planned ([#91](https://github.com/ridermw/midcreek-hero/issues/91)) | |
| One level where the challenge is deciding what to do | Planned ([#75](https://github.com/ridermw/midcreek-hero/issues/75)) | |
| Record player observations before changing time limits | Open ([#61](https://github.com/ridermw/midcreek-hero/issues/61)) | Time limits are not tuned from route times alone. |

## Done

| Decision | Reason | Where |
|---|---|---|
| Heroes are Max and Jo; saved ids stay `man` and `woman` | Names players can use; saves keep working | [#87](https://github.com/ridermw/midcreek-hero/issues/87) |
| Background layers sized from one eye-level vanishing point | Rooms read as one space | [#82](https://github.com/ridermw/midcreek-hero/issues/82), [#83](https://github.com/ridermw/midcreek-hero/issues/83) |
| Camera look-ahead, dust and screen wipes, none of which delay input | First polish pass | [#86](https://github.com/ridermw/midcreek-hero/issues/86) |
| Hero stops at the ends of a level instead of respawning | Running off the edge felt like a bug | [#70](https://github.com/ridermw/midcreek-hero/issues/70) |
| Health and countdown at the top center | Visible on phone and desktop | [#45](https://github.com/ridermw/midcreek-hero/issues/45) |
| Explore mode without timer or damage | Let people see every level | [#43](https://github.com/ridermw/midcreek-hero/issues/43) |
| Two thumbs must not zoom the phone view; Pause, Tasks and Full screen work while the stick is held | Phone play | [#54](https://github.com/ridermw/midcreek-hero/issues/54), [#66](https://github.com/ridermw/midcreek-hero/issues/66) |
| Running alternates legs through the full cycle | Same leg forward every step | [#68](https://github.com/ridermw/midcreek-hero/issues/68), [#69](https://github.com/ridermw/midcreek-hero/pull/69) |
| A change to game or web code needs a test that fails on the old code | Keep tests honest | [#53](https://github.com/ridermw/midcreek-hero/pull/53) |
| No export size ceiling; the size is only reported | | [`TODOS.md`](https://github.com/ridermw/midcreek-hero/blob/main/TODOS.md) |
| Fatal electrified liquid sets health to zero, with a 0.5 s reaction | | [`TODOS.md`](https://github.com/ridermw/midcreek-hero/blob/main/TODOS.md) |

## Why was Slide removed?

It has not been removed yet; the owner decided to remove it because it is an extra button that is rarely needed ([#88](https://github.com/ridermw/midcreek-hero/issues/88), [#71](https://github.com/ridermw/midcreek-hero/issues/71)). Until #88 ships, the controls on [How it plays](How-it-plays) are right.

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc). Statuses read from the issues on the day of writing.
