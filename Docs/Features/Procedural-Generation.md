# Procedural Level Generation

NULL-SIGNAL uses procedural room layouts to generate levels. The generation system ensures each layout is playable and fair.

## Layout System

The game uses procedural room layouts with four layout types. Before finalizing a layout, the system checks that the spawn cell is walkable and that the key and exit remain reachable from the spawn point.

Later waves can include side rooms, adding variety and complexity to the generated layouts.

## Validation Results

Project testing produced the following validation results:

- **600 layouts** were checked for connected start/key/exit paths and loops.
- **480 layouts** included side rooms on later waves.

These figures reflect the testing performed during development and confirm that the generation pipeline produces structurally valid layouts.
