This guide will step you through the process of importing models as static meshes from Blender into Darkest Hour.

# Prerequisites
* Blender 2.79 or 2.80

# Install `io_export_ase` add-on

The only model format supported for importing into the engine is [ASCII Scene Export (*.ase)](https://forums.autodesk.com/t5/3ds-max-animation-and-rigging/ascii-scene-export-format-explanation/td-p/4107562), a now defunct Autodesk middleware format. Naturally, there's no native support for this format in Blender. Luckily, we maintain an add-on for Blender that allows us to export meshes to ASE format.

## Instructions
1. Download a release of the [io_export_ase](https://github.com/DarklightGames/io_export_ase/releases) plugin for the appropriate Blender version you are using.
2. Open Blender.
3. Navigate to `Edit > Preferences`.
4. Select `Add-ons`
5. Select `Install...`
6. Select the archive (eg. `io_export_ase-2.80.zip`) you downloaded earlier.
7. Select `Install Add-on From File...`
8. Search for "`ASE`" in the Add-on search box.
9. `Import-Export

* Scale `60.352`