# AD5X Print Designer

A Codex skill for designing parts for the Flashforge Adventurer 5X. It uses OpenSCAD to build printable geometry, checks meshes against the 220 × 220 × 220 mm build volume, and uses Flash Studio Desktop for final slicing.

## Install

Place the `ad5x-print-designer` and `3d-print-designer` directories side by side in `~/.agents/skills/`. The AD5X skill reads the modeling and validation tools from the sibling directory.

Install OpenSCAD and Flash Studio Desktop on the workstation you use for printing. To set up the Python mesh tools at the path used by the AD5X skill, run the following commands on macOS.

```sh
python3 -m venv ~/.local/share/ad5x-print-designer/venv
~/.local/share/ad5x-print-designer/venv/bin/python -m pip install trimesh manifold3d Pillow numpy
```

## Use

In Codex, try `Use $ad5x-print-designer to design a 20 mm calibration cube for my Adventurer 5X.`

## Attribution

The bundled 3D Print Designer skill is by Wilson Waters. Its source revision and MIT license are included. [Upstream source](3d-print-designer/SOURCE.txt) · [MIT license](3d-print-designer/LICENSE)
