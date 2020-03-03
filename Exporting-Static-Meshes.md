To import Static Meshes into the Darkest Hour SDK, the models must be in a now defunct format known as `ASE` (ASCII Scene Export). This guide will walk you through how to export your models to this format using Blender.

# Prerequisites
* Blender 2.80+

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