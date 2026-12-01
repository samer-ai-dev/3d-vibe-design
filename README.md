# 3D Vibe Design

3D Vibe Design is a Codex skill for designing FDM-printed parts in OpenSCAD. It produces editable models and defaults to 3MF. You can request STL or another supported format.

## Install

Place the `3d-vibe-design` and `3d-print-designer` directories side by side in `~/.agents/skills/`. The second directory contains the modeling and validation tools. If you previously installed AD5X Print Designer, move its old `ad5x-print-designer` skill folder out of the skills directory after installing the replacement. You can keep its Python environment.

Install OpenSCAD and a slicer that supports your printer. For the Flashforge Adventurer 5X (AD5X), use Flash Studio Desktop.

For mesh checks, you can reuse an existing Python environment with the packages below, including one from a previous installation. To create the preferred environment on macOS or Linux, run

```sh
python3 -m venv ~/.local/share/3d-vibe-design/venv
~/.local/share/3d-vibe-design/venv/bin/python -m pip install trimesh manifold3d Pillow numpy
```

## Use

In Codex, try `Use $3d-vibe-design to design a cable clip for a 5 mm cable. I’m printing PETG on a Prusa MK4S with a 0.4 mm nozzle.`

If the printer model and filament are both missing, the skill asks for them together. If you supply one, it asks for the other. It sizes walls and fine details for the nozzle, checks each part against the usable build volume with room for a brim when needed, and uses the filament’s properties to choose geometry, orientation, and slicer settings.

## Attribution

The bundled 3D Print Designer skill is by Wilson Waters. Its source revision and MIT license are included. [Upstream source](3d-print-designer/SOURCE.txt) · [MIT license](3d-print-designer/LICENSE)
