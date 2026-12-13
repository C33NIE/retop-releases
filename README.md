# RETOP

Retopology add-on for Blender 4.2 and newer. Pick a polycount, press **Retopologize**, and get a clean low-poly copy
that keeps your rig, shape keys, animation, UVs and materials. Your original is not modified.

## Download

Get the zip from the [latest release](../../releases/latest):

- Blender 4.2 to 5.0: the `blender4.2-5.0` zip
- Blender 5.1 and newer: the `blender5.1` zip

## Install

Edit > Preferences > Get Extensions > drop-down (top right) > **Install from Disk** > pick the zip.
The panel is in the 3D View sidebar (press **N**) under the **RETOP** tab.

## Use

1. Select one or more meshes in Object Mode.
2. Set **Target** (faces or triangles) and press **Retopologize**.
3. A new object `<name>_RETOP` appears next to the original, which is hidden.

## Compatibility

Tested on Windows with Blender 4.2. Built for Linux and Apple Silicon too; Intel Macs use QuadriFlow only.
Reports from other systems and Blender versions are welcome in [Issues](../../issues).

## Known limits

Very thin parts and dense CAD lose detail at very low counts. Edge loops around eyes and mouth are not hand-placed quality.

## License

GPL-3.0-or-later. The zips contain the full Python source. Bundled Instant Meshes and pyinstantmeshes are BSD-3-Clause;
their notices are in `THIRD_PARTY.txt` inside each zip.
