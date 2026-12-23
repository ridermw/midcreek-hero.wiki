**Art is generated from written prompts, then cut down to small pixel frames the game loads; audio is CC0 files with a recorded source.** Every runtime picture has a prompt, a generated source sheet and a normalized frame. As an example, the spool used by the cable job has its source art in `art/cel-shift/work/generated/spool.png`.

## Where the spool is

| Step | File |
|---|---|
| Prompt | [`art/cel-shift/work/prompts/spool.mock.md`](https://github.com/ridermw/midcreek-hero/blob/main/art/cel-shift/work/prompts/spool.mock.md) |
| **Source art** | [`art/cel-shift/work/generated/spool.png`](https://github.com/ridermw/midcreek-hero/blob/main/art/cel-shift/work/generated/spool.png) (with `.metadata.json`) |
| Frame the game loads | [`art/cel-shift/work/frames/spool/`](https://github.com/ridermw/midcreek-hero/tree/main/art/cel-shift/work/frames/spool) |

Other groups follow the same layout: `prompts/`, `generated/` and `frames/` inside the group folder (`animations`, `environment`, `hazards`, `props`, `tiles`, `ui`, `work`). The list of assets is in [`art/cel-shift/catalog.json`](https://github.com/ridermw/midcreek-hero/blob/main/art/cel-shift/catalog.json); there are 97 prompt files today. The source sheets in `generated/` folders are large, and moving them out of the main repository is planned in [#112](https://github.com/ridermw/midcreek-hero/issues/112); links on this page may change when that is done. Source sheets are left out of the web export.

## Making or changing art

1. Edit or add the prompt (`*.mock.md`) next to the asset. Art is generated with MockUI.
2. Run the tool for the group: [`tools/animation_assets.py`](https://github.com/ridermw/midcreek-hero/blob/main/tools/animation_assets.py) (technicians), [`tools/sprite_assets.py`](https://github.com/ridermw/midcreek-hero/blob/main/tools/sprite_assets.py) (tiles, hazards, props, UI, work items) or [`tools/environment_assets.py`](https://github.com/ridermw/midcreek-hero/blob/main/tools/environment_assets.py) (backgrounds). They need `python3 -m pip install -r tools/requirements.txt`. Use `--help` for the operations (render, normalize, manifest and so on).
3. Normalizing shrinks the sheet to binary alpha pixel frames and rebuilds the group's `manifest.json`. Each group shares one palette of at most 96 colors.
4. Run `python3 -m unittest discover -s tests -p 'test_*.py'`, for example [`tests/test_asset_pipeline.py`](https://github.com/ridermw/midcreek-hero/blob/main/tests/test_asset_pipeline.py). It rejects blank frames and checks equipment heights; known exceptions are in `HEIGHT_KNOWN_GAPS` and must be removed when new art fixes them.

Agents do not generate new art unless an issue asks for it. Background sizes follow [Look and feel](Look-and-feel). Which pictures are used is on [Concept art](Concept-art).

## Audio

There are 25 CC0 files by Juhani Junkala (published on OpenGameArt as SubspaceAudio). [`audio/sources.json`](https://github.com/ridermw/midcreek-hero/blob/main/audio/sources.json) records each download URL, archive member, hash and conversion; [`audio/PROVENANCE.md`](https://github.com/ridermw/midcreek-hero/blob/main/audio/PROVENANCE.md) records the license evidence; [`audio/LICENSES.md`](https://github.com/ridermw/midcreek-hero/blob/main/audio/LICENSES.md) is the generated list. Check with `python3 tools/audio_assets.py check` (it needs `ffmpeg`). Do not add licensed audio unless an issue asks for it.

Checked against commit [`9907306`](https://github.com/ridermw/midcreek-hero/commit/9907306e02f37a0d3c1d95f9971d421cb21864cc). I did not run the art tools (they need MockUI access).
