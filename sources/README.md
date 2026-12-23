# Art sources

Source art for Midcreek Hero, moved out of the game repository (issue #112).
The folder names match `art/cel-shift/` in the game repository, so
`sources/animations/generated/man-midcreek/idle.png` used to be
`art/cel-shift/animations/generated/man-midcreek/idle.png`.

Each group folder holds some of: `generated/` (source sheets and their
`.metadata.json`), `prompts/` (`*.mock.md`), `previews/` and `sheets/`.
`animations/preview.html` shows the animation previews.

The art tools in the game repository (`tools/animation_assets.py`,
`tools/sprite_assets.py`, `tools/environment_assets.py`,
`art/cel-shift/sprites/prepare.py`) read and write this folder. See the wiki
page "Making art and sound" for how to point them at it.

`animations/generated/*/run-legs-swap/` holds the full-size images the current
run frames were made from (issue #81).
