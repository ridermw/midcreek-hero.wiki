**This page lists the old plans, specs and notes in the repository and says what each one is.** Every document below is an old plan or a one-time record. **Old plan. Does not describe the game today.** For how the game works now, read [How it plays](How-it-plays) and [Levels](Levels); for choices made since, read [Decisions](Decisions).

Planned changes live in issues now, starting with [#71](https://github.com/ridermw/midcreek-hero/issues/71).

## Timeline

| Date | What happened | Where |
|---|---|---|
| 2026-10-03 | A design for a 5 level side scroller in a data center, with the Midcreek technician (the "hybrid" characters were ruled out), health, an SLA timer, tasks and checkpoints, CC0 audio and a Web build on GitHub Pages. Delivered in milestone pull requests (M0 to M7). | #3 to #13 |
| 2026-10-05 | A design for ten more levels (06 to 15) and six new job types. The fifteen level campaign merged the same day. | [#26](https://github.com/ridermw/midcreek-hero/pull/26) |
| 2026-10-04 to 06 | A list of remaining work and how each item was settled: animation smoothness, elevators, background depth, route timing, the role of sliding (kept then; see [Decisions](Decisions) for today). | `TODOS.md` |
| 2026-12-20 to 23 | Heroes named, phone fixes, Explore mode, eye-level backgrounds, first polish pass, an agent guide that requires tests to fail first. | [Decisions](Decisions) |
| 2026-12-23 | Design goal for simple controls and no text hints; the game ends at level 10 with a final score. | [#71](https://github.com/ridermw/midcreek-hero/issues/71), [#89](https://github.com/ridermw/midcreek-hero/issues/89) |

## The old documents

| Document | What it is | Marked as |
|---|---|---|
| [`docs/superpowers/specs/2026-10-03-datacenter-side-scroller-design.md`](https://github.com/ridermw/midcreek-hero/blob/main/docs/superpowers/specs/2026-10-03-datacenter-side-scroller-design.md) | The first design: goal, constraints, player moves, levels | Old plan. Does not describe the game today. Says 5 levels and mentions wall slide and wall jump; this page does not check those. |
| [`docs/superpowers/specs/2026-10-05-campaign-expansion-design.md`](https://github.com/ridermw/midcreek-hero/blob/main/docs/superpowers/specs/2026-10-05-campaign-expansion-design.md) | Ten new environments (06 to 15), six job types and the structure of each level | Old plan. Levels 11 to 15 are no longer in the game; the document says it specifies intended behavior, not finished work. |
| [`docs/superpowers/plans/2026-10-03-datacenter-side-scroller.md`](https://github.com/ridermw/midcreek-hero/blob/main/docs/superpowers/plans/2026-10-03-datacenter-side-scroller.md) | Master plan for the first game | Old plan. Does not describe the game today. Its check boxes do not show what shipped. |
| [`docs/superpowers/plans/2026-10-03-m0-core.md`](https://github.com/ridermw/midcreek-hero/blob/main/docs/superpowers/plans/2026-10-03-m0-core.md) | Plan for the core systems and a gray box level | Old plan. Does not describe the game today. |
| [`docs/superpowers/plans/2026-10-03-m1-art-base.md`](https://github.com/ridermw/midcreek-hero/blob/main/docs/superpowers/plans/2026-10-03-m1-art-base.md) | Plan to replace gray box visuals with generated art | Old plan. Does not describe the game today. The art tools are on [Making art and sound](Making-art-and-sound). |
| [`docs/superpowers/plans/2026-10-05-expansion-task-state.md`](https://github.com/ridermw/midcreek-hero/blob/main/docs/superpowers/plans/2026-10-05-expansion-task-state.md) | Plan for the state rules of the six later jobs | Old plan. Does not describe the game today. Jobs are on [Jobs and mini-games](Jobs-and-mini-games). |
| [`docs/review-skill-validation.md`](https://github.com/ridermw/midcreek-hero/blob/main/docs/review-skill-validation.md) | A 2026-10-05 record of testing the review skill with nine invented cases | A one-time record. It does not describe the game. |
| [`TODOS.md`](https://github.com/ridermw/midcreek-hero/blob/main/TODOS.md) | Remaining work as of October 2026, with its reasoning | Old plan. It says background scale is blocked and Slide is kept; both changed ([#82](https://github.com/ridermw/midcreek-hero/issues/82), [#88](https://github.com/ridermw/midcreek-hero/issues/88)). |

## What was not copied

Evidence pictures in [`docs/evidence/`](https://github.com/ridermw/midcreek-hero/tree/main/docs/evidence) and [`docs/mobile/`](https://github.com/ridermw/midcreek-hero/tree/main/docs/mobile) are old captures; moving them out of the main repository is planned in [#112](https://github.com/ridermw/midcreek-hero/issues/112). The README's table of route times and its stored export size are out of date and were left out of this wiki.

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc). The summaries come from reading each document's opening and structure, not every line of the long plans.
