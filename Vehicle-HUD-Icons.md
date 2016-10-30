# Prerequisites
* You must have [[umodel]] installed.
* You must have 3D Studio Max.
* You must have the ActorX importer script.

For the purposes of this guide, we will export the ISU-152 tank.

```
cd %RODIR%
umodel -export DH_ISU152_anm
```

The exported files will now be located at `%RODIR%/DH_ISU152_anm`.

# 3D Studio Max

# In 3DS Max
1. MaxScript > Run Script...
2. Select `ActorXImporter.ms` and hit *Open*.
3. Select **Import PSK**.
4. Select the exported *external body* mesh of the vehicle (eg. `ISU152-body_ext.psk`)
5. It will prompt you to find the textures as well, so select the correct textures.
6. Press `H` and select the `turret_placement` bone. Make note of it's world location (eg. `(82.466, -17.85, 40.784)`)
7. Import the *external turret* mesh.
8. 

# In Photoshop
1. File > Place...
2. Make Can