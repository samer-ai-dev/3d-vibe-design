---
name: 3d-vibe-design
description: Design or adapt FDM 3D prints for the user's printer and filament. Use for printable CAD, OpenSCAD, STL or 3MF models, fit checks, and slicer preparation. Includes a Flashforge Adventurer 5X profile.
---
# 3D Vibe Design

## Start with the printer and filament

Before modeling a new part, establish the printer make/model and the filament material the user will actually load. If both are missing, ask in one turn, “Which printer and filament are you using? For example, a Flashforge Adventurer 5X with PETG.” If they supplied one, ask only for the other. Offer a saved printer as a shortcut and let the user confirm it for this job. Wait for the answer before choosing geometry that depends on it.

Carry a setup the user already selected for the current job through revisions. When adapting an older model to new hardware or filament, the user's current choice overrides its print-settings header. If the user asks you to choose a material, recommend one based on the part's use and the printer's capabilities. If they delegate the choice, proceed and state it.

Use the [bundled AD5X profile](references/printer.yaml) for a selected Adventurer 5X and Flash Studio Desktop for that printer. For other models, use the matching printer and nozzle preset in the user's slicer or the manufacturer's specifications. The [printer reference](../3d-print-designer/printer-configuration.md) can help identify the relevant specs. Confirm the installed nozzle or usable build area when a stock assumption could change whether a feature prints or a part fits. For an unknown or modified machine, request the missing specs that affect this job before relying on its build or thermal limits. Check special filament requirements, such as a hardened nozzle for an abrasive blend, against the actual spool and hardware. Resolve a mismatch with the user before designing around a different setup.

## Use the setup in the design

Follow the sibling [3D Print Designer modeling workflow](../3d-print-designer/SKILL.md) after intake. Use this skill's intake and delivery rules with the sibling modeling workflow. Use the selected spool and printer profiles over generic material rules and nozzle-width estimates. Apply chamfers or compensation only where they preserve the requested measuring surfaces, wall thicknesses and fit.

- **Nozzle and line width.** Use the selected slicer profile's extrusion width to dimension printable walls, ribs and small details. For example, a two-line wall at a 0.45 mm line width is 0.90 mm. At 0.65 mm it is 1.30 mm. If an essential feature is too fine, explain the trade-off before changing a critical dimension.
- **Build area.** Check each part in print orientation against usable X, Y and Z, with room for the chosen adhesion method and any bed exclusions. Try reorientation first. If a part still exceeds the envelope, offer a split or a size change that preserves its function.
- **Filament and use.** Choose orientation, wall count, fit allowance and support geometry for the load, flexibility, layer adhesion and shrinkage of the selected material. Carry fit, hole and shrinkage corrections forward only when they were measured with a matching printer, nozzle, filament and process. Otherwise keep the target fit, label the clearance provisional and provide a small mating coupon for fit-critical parts. Consult the matching [PLA](../3d-print-designer/material-pla.md), [PETG](../3d-print-designer/material-petg.md) or [ABS](../3d-print-designer/material-abs.md) reference as applicable. For other materials or blends, use the spool maker's guidance or a user-tested compatible preset. If the spool is unidentified, ask for its label or product details and defer material-dependent choices until it is identified. Source temperature and speed settings from the actual profiles.
- **Revisions.** A change of printer, nozzle or filament can affect the model itself. Recheck the affected features, regenerate the exports and validate with the new setup. Preserve requested dimensions, especially straight measuring faces on calibration parts.

## Build, verify and hand off

1. Produce editable, parametric OpenSCAD source in millimeters. Record the selected printer, nozzle, filament, print orientation, and which dimensions or design choices they informed. Identify assumed or uncalibrated values.
2. Render and run the [mesh verification gate](../3d-print-designer/verification.md) with the selected machine's dimensions passed to `verify-model.py --build-volume WxDxH`. Check watertightness, expected connected bodies, build-plate contact, fit and unsupported geometry. For irregular beds or excluded zones, also check placement in the matching slicer.
3. Deliver the user's requested format. By default, export a current 3MF with editable source, preview and brief print/validation notes. Follow the [3MF delivery reference](references/3mf-delivery.md) for model and slicer-project exports. For multicolor jobs, check the selected machine's feed capability, keep bodies aligned, and verify color assignments in its slicer.
4. Give orientation, support and material guidance for the selected setup. Report which checks were performed on the mesh, in the slicer and on a physical print. If the matching slicer or profile is unavailable, report the remaining verification. Use genuine printer presets and leave printer G-code generation to the slicer. Claims about performance under load, heat, or safety-critical use require appropriate testing. Use available reviewers and report any omitted checks.

OpenSCAD can run from `PATH` or its macOS app bundle. For optional Python mesh tools, use the installed environment with trimesh, manifold3d and Pillow. The earlier AD5X environment at `~/.local/share/ad5x-print-designer/venv` also works.
