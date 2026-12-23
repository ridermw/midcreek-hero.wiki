**Art is generated from written prompts, then cut down to small pixel frames the game loads; audio is CC0 files with a recorded source.** Every runtime picture has a prompt, a generated source sheet and a normalized frame. The prompts, sheets and previews are kept in this wiki's `sources/` folder (see [Art sources](Art-sources)), not in the game repository; the frames and manifests the game loads stay in `art/cel-shift/`.

## Where the spool is

| Step | File |
|---|---|
| Prompt | [`sources/work/prompts/spool.mock.md`](https://raw.githubusercontent.com/wiki/ridermw/midcreek-hero/sources/work/prompts/spool.mock.md) |
| **Source art** | [`sources/work/generated/spool.png`](https://raw.githubusercontent.com/wiki/ridermw/midcreek-hero/sources/work/generated/spool.png) (with [`.metadata.json`](https://raw.githubusercontent.com/wiki/ridermw/midcreek-hero/sources/work/generated/spool.png.metadata.json)) |
| Frame the game loads | [`art/cel-shift/work/frames/spool/`](https://github.com/ridermw/midcreek-hero/tree/main/art/cel-shift/work/frames/spool) |

Other groups follow the same layout: `prompts/`, `generated/` (and sometimes `previews/` or `sheets/`) inside the group folder of `sources/` (`animations`, `environment`, `hazards`, `props`, `sprites`, `tiles`, `ui`, `work`), and `frames/` in the game repository. The list of assets is in [`art/cel-shift/catalog.json`](https://github.com/ridermw/midcreek-hero/blob/main/art/cel-shift/catalog.json). Source sheets are left out of the web export. [Art sources](Art-sources) links every file.

## Pointing the art tools at the sources

The tools in `tools/` need the sources folder to render or normalize art. They stop with a message if it is missing.

1. Clone this wiki next to the game: `git clone https://github.com/ridermw/midcreek-hero.wiki.git` (the sources are about 150 MB).
2. Either pass the folder to each tool, for example `python3 tools/animation_assets.py --sources ../midcreek-hero.wiki/sources normalize --variant man-midcreek --clip walk`, or set it once: `export MIDCREEK_SOURCES=../midcreek-hero.wiki/sources`. The wiki clone folder itself is accepted too.
3. Tools that write sources (previews, new sheets, `art/cel-shift/sprites/prepare.py`) write into that folder. Commit and push those files in the wiki clone, and the frames and manifests in the game repository.
4. To check that the shipped art still matches its sources, run `python3 tools/check_art_sources.py --sources ../midcreek-hero.wiki/sources`. It remakes the environment layers and sets, the tiles and UI sprites, the walk frames and the walk and idle prompts, and compares them pixel for pixel. It is not part of the pull request checks because those checks do not have the sources. Run it when shipped art or the art tools change.

## Making or changing art

1. Edit or add the prompt (`*.mock.md`) next to the source art in the wiki's `sources/` folder. Art is generated with MockUI.
2. Run the tool for the group: [`tools/animation_assets.py`](https://github.com/ridermw/midcreek-hero/blob/main/tools/animation_assets.py) (technicians), [`tools/sprite_assets.py`](https://github.com/ridermw/midcreek-hero/blob/main/tools/sprite_assets.py) (tiles, hazards, props, UI, work items) or [`tools/environment_assets.py`](https://github.com/ridermw/midcreek-hero/blob/main/tools/environment_assets.py) (backgrounds), with `--sources` as above. They need `python3 -m pip install -r tools/requirements.txt`. Use `--help` for the operations (render, normalize, manifest and so on).
3. Normalizing shrinks the sheet to binary alpha pixel frames and rebuilds the group's `manifest.json`. Each group shares one palette of at most 96 colors.
4. Run `python3 -m unittest discover -s tests -p 'test_*.py'`, for example [`tests/test_asset_pipeline.py`](https://github.com/ridermw/midcreek-hero/blob/main/tests/test_asset_pipeline.py). It builds small images inside the test, rejects blank frames and checks equipment heights; known exceptions are in `HEIGHT_KNOWN_GAPS` and must be removed when new art fixes them.

Not every shipped picture can be remade from its sheet: only walk, the tiles and UI sprites, and the backgrounds are checked. The other clips and groups were touched up by hand after their sheets were made, and `art/cel-shift/sprites/prepare.py` does not give the same sheets twice.

Agents do not generate new art unless an issue asks for it. Background sizes follow [Look and feel](Look-and-feel). Which pictures are used is on [Concept art](Concept-art).

## Run animation

The run is 8 frames at 14 frames per second for both technicians. The legs take turns: in frames 1 to 3 the near leg lands, takes the weight and pushes off while the far leg drives forward; frames 5 to 7 are the mirror with the legs exchanged. The arms swing opposite the legs, and the near arm crosses the vest in frames 3 to 6. Near limbs are drawn lighter and far limbs darker. The frames were drawn from the earlier frames and matched by hand, so the art tools cannot remake them. The full-size images they came from are in `sources/animations/generated/<technician>/run-legs-swap/` ([list](Art-sources)); the old `run.png` sheets next to them are out of date.

## Audio

There are 25 CC0 files by Juhani Junkala (published on OpenGameArt as SubspaceAudio). [`audio/sources.json`](https://github.com/ridermw/midcreek-hero/blob/main/audio/sources.json) records each download URL, archive member, hash and conversion; [`audio/PROVENANCE.md`](https://github.com/ridermw/midcreek-hero/blob/main/audio/PROVENANCE.md) records the license evidence; [`audio/LICENSES.md`](https://github.com/ridermw/midcreek-hero/blob/main/audio/LICENSES.md) is the generated list. Check with `python3 tools/audio_assets.py check` (it needs `ffmpeg`). Do not add licensed audio unless an issue asks for it.

Checked against the game repository after issue #112 moved the sources. The art tools were run from the checkout; `tools/check_art_sources.py` reported no differences against these sources.
