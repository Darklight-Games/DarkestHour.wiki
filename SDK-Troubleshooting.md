# Travel/Go/Viewport Position command #

```
#!unrealscript

JUMPTO X, Y, Z
```

Example:
"JUMPTO -10185, 8791, -627"

*NOTE*
You must have spaces after the commas or else it'll take you to some random location

# The static 'myLevel' package is showing many statics that aren't even used in the level. #

This is an issue with naming of textures.  You likely have a terrain layer or a texture named the same as an actor, static, or something else in the level.  For example: I once had the height map layer named the same as the terrain actor, which caused me a huge headache on why the myLevel package was bugging out.  This might also be true for naming of any type of asset, not just textures.

# Cannot move an actor in the editor #

bLockLocation in the actor's Advanced property tab is true, you must set it to false to move it.

# Paste to original location does not paste to the original location #

This is a problem with the editor, you must use a script to adjust for the offset or move the actors by -32 uu in XYZ after pasting in.

