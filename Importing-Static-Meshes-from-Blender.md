To import Static Meshes into the Darkest Hour SDK, the models must be in a now defunct format known as `ASE` (ASCII Scene Export). This guide will walk you through how to export your models to this format using Blender 2.8.

# Installing the Addon
We maintain a Blender addon named `io_export_ase` that can export your models to the ASE format.

1. Download and save the latest `io_export_ase` release from [here](https://github.com/DarklightGames/io_export_ase/releases/latest)
2. Open Blender
3. Navigate to `Edit > Preferences`
4. Navigate to `Addons`
5. Click `Install...`
6. Select the zip file you downloaded (eg. `io_export_ase-master-2.81.zip`) and click `Install Add-on`
7. Check the box next to `Import-Export: ASCII Scene Exporter` to enable to the addon

To verify that the installation worked correctly, navigate to `File > Export`. There should be a new item, `ASCII Scene Exporter (.ase)`

# Mesh Prerequisites
To successfully export a mesh to the ASE format, it must meet a few requirements.
* The mesh must be UV unwrapped.
* The mesh must have at least one material applied.

### Smoothing Groups
Smoothing groups are defined by linked faces separated by sharp edges.

As a general rule, create the low-poly export mesh with an [Edge Split](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/edge_split.html) modifier with only `Sharp Edges` checked. Do *not* apply the modifier before exporting.

# Exporting Models
1. Select your completed model.
2. Navigate to `File > Export > ASCII Scene Exporter (.ase)`
3. Adjust the settings on the export dialog as needed
4. Click `Export`.

You can now import the ASE file into the SDK.

> NOTE: It is recommended to *not* have `Remove Doubles` checked since this can result in incorrectly exported surface normals.


# Collision Meshes
Click [here](https://docs.unrealengine.com/udk/Two/CollisionTutorial.html) for a guide on how to create karma and player collision meshes for exported models.

# Important Notes
The export script itself was made by another group of people; we simply upgraded it to work for modern Blender versions. It really should be rewritten from scratch because the code is a total mess and there are a number of quirks that can make exporting the meshes a hassle, namely:

* The model is flipped along the X-axis upon being imported into the SDK
* The Blender mesh is modified upon export, requiring you to undo the changes if you want to make further modifications
* Model scaling doesn't appear to work as intended
* The default settings are wack