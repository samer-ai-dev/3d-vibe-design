# 3MF delivery

Use 3MF as the default print file for new designs and revisions. Honor the user's requested formats and primary file, including requests for a single format. Regenerate each requested export after geometry changes so all files reflect the same revision.

## Saving a slicer project

Use the slicer selected for the target printer. For the Flashforge Adventurer 5X (AD5X), use Flash Studio Desktop. Select the actual printer, installed nozzle, chosen filament and intended process preset. Check these selections when opening an imported project, which may carry settings for a different machine.

Save to a dedicated project file and preserve the user's other open projects. Set the intended plate placement and orientation. Preserve separate bodies, assembly coordinates and any color or material assignments. Use the slicer's project-save command when it supports 3MF so the project contains its own settings and generated previews. Reopen the saved project in the same slicer and verify the geometry, dimensions, placement, profiles and assignments.

## Exporting a model 3MF

If a verified slicer project is unavailable and 3MF is part of the delivery, export a standards-based model 3MF. With OpenSCAD, use `openscad -o design.3mf design.scad` with the same part selector and parameter values used for geometry validation. Another mesh exporter may be used. Preserve the intended alignment and separate objects for multipart or multicolor designs.

Identify the file as a **model 3MF** and tell the user which profiles to select when opening it in their slicer. If they requested a saved slicer project, report that requirement as outstanding.

## Verifying and delivering the files

- Check the export exit status, file size and ZIP integrity. Validate package content types, relationships, referenced model parts, build items and transforms.
- Read the model units and compare the physical dimensions in millimeters with the approved design. Verify mesh topology, object count and alignment.
- Report geometry validation, slicer import, reopened project settings, slicing and physical printing separately. Mark a stage complete only when verified, and name any check that remains outstanding.
- Lead with the user's selected primary file, or the 3MF by default. Include the other requested formats and editable source within the agreed delivery. If a requested export fails, identify the affected file and the concrete blocker.
