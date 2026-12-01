---
name: ad5x-print-designer
description: Design and validate printable parametric 3D objects for the Flashforge Adventurer 5X, with required 3MF delivery and final slicing in Flash Studio Desktop. Use for CAD, OpenSCAD, STL, 3MF, multi-color objects, fit checks, and print preparation.
---
# AD5X Print Designer

Read [references/printer.yaml](references/printer.yaml) for the saved printer configuration. The upstream skill is installed at `../3d-print-designer/SKILL.md` relative to this skill directory.

This skill supplements the upstream `wilsonwaters/3d-printing` 3d-print-designer skill. Read and follow that skill for its parametric modeling workflow when installed. When guidance conflicts, the safety and printer-specific rules below take precedence.

## Hardware and software
- Printer: Flashforge Adventurer 5X (AD5X), 220 x 220 x 220 mm nominal build volume.
- Default nozzle: 0.4 mm; verify actual installed nozzle before generating thin features.
- Slicer: Flash Studio Desktop. Never substitute FlashPrint, Bambu Studio, or Orca-Flashforge in user instructions.
- Default material: PLA only if user has not specified; confirm material when functional requirements depend on it.
- Multicolor: AD5X can handle up to four feed colors; design separate color bodies when practical, but verify assembly/import and color assignment in Flash Studio.
- All dimensions in millimeters.

## Required workflow
1. Ask only essential missing dimensions (particularly fit-critical dimensions). Never invent measurements of a photo, frame insert, finger, screw, or existing object.
2. Determine purpose, loading, material, cosmetic surfaces, support tolerance, and likely print orientation.
3. Produce editable parametric OpenSCAD source. Put adjustable parameters at the top.
4. Compute bounding dimensions and check that each part fits within the build volume, with room for skirt/brim and placement.
5. Check wall thickness, holes, interferences, unsupported spans, overhangs, small decorative details, and expected layer-direction strength. Distinguish rules of thumb from tested values.
6. Generate a render and mesh exports using OpenSCAD CLI when available. Every design created or modified must be exported to `.3mf` before handoff, including revisions to imported models. Keep editable source and optional STL intermediates. Verify process exit status and nonempty outputs; see [references/3mf-delivery.md](references/3mf-delivery.md).
7. Check mesh watertightness, dimensions, connected components, and obvious self-intersections using available mesh tools. Report unavailable checks; do not claim they passed.
8. For mating features, provide a small tolerance coupon/test piece and recommend calibrating clearances on the actual printer before a long print.
9. Give Flash Studio import instructions, recommended orientation, supports, and material considerations. Do not create custom printer G-code or fabricated Flash Studio profiles.
10. Explicitly label status: geometry validated / preview reviewed / slicer checked / physically test printed. Never mark a stage completed without evidence.

## Multicolor
- Favor independently exported aligned solids for distinct color regions when appropriate. Preserve their common origin and coordinate system.
- STL does not preserve per-face color. Do not claim that a single STL is precolored.
- Always provide 3MF. Preserve separate bodies, alignment, and color/material assignments when present; verify the package contents and import behavior. Do not call it a native Flash Studio project unless verified in Flash Studio.
- Account for purge waste and increased print time when suggesting multicolor.

## Output contract
- Deliver a `.3mf` for every new or modified design as the primary file to open, plus editable source, preview(s), a concise README, and a validation report where tooling allows. STL may be included as a secondary export; an STL-only or source-only handoff does not satisfy the request. If 3MF export is blocked, report the blocker and label delivery incomplete.
- Always report unverified assumptions, missing software, and any steps requiring Flash Studio or a physical test.
- Preserve editable source so the user can request revisions without redesigning from scratch.

## Safety
- Do not present decorative or hobby FDM parts as suitable for safety-critical, medical, load-bearing, or high-temperature use without appropriate engineering validation.

## Local tools and calibration
- OpenSCAD: use `openscad` on PATH, or `/Applications/OpenSCAD.app/Contents/MacOS/OpenSCAD`.
- Python mesh tools: `~/.local/share/ad5x-print-designer/venv/bin/python` includes trimesh, manifold3d, and Pillow. Use it for the upstream `verify-model.py` gate with `--build-volume 220x220x220`.
- For dimensional calibration cubes, preserve the requested outer dimensions and straight measuring faces. Do not add chamfers, fillets, lettering, or dimensional compensation unless requested; these can obscure baseline measurement.
- Suggested cube slicing starting point: 0.20 mm layers, 3 walls, 4 top/bottom layers, 15–20% infill, no supports, flat face on bed, 100% scale. Use the actual Flash Studio AD5X and filament profiles for temperatures/speeds. These suggestions are not a validated slicer profile.
- Use available reviewer models/tools rather than assuming upstream model names exist. Report any skipped review or unavailable check honestly.
