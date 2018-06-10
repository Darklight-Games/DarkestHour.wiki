The construction system has been designed to be as easy as possible to extend so that mod authors can add their own constructions with minimal programming effort.

# Placement Rules
There are a number of common settings that determine the placement rules and settings on a per-type basis.

| Name                     | Type    | Description                                                                                   |
|--------------------------|---------|-----------------------------------------------------------------------------------------------|
| `bSnapToTerrain`         | `bool`  | If true, the origin of placement will be aligned to the vertices of the terrain.              |
| `ProxyTraceDepthMeters`  | `float` | The depth of the trace from the player's eye when determining the provisional proxy position. |
| `ProxyTraceHeightMeters` | `float` | The height at which the proxy object will no longer snap to the ground.                       |
| `bShouldAlignToGround`   | `float` | When true, the construction will align to the ground surface during placement.                |
| `bCanPlaceInWater`       | `bool`  | When true, this construction is able to be placed in water volumes.                           | `bCanPlaceIndoors`       | `bool`  | When true, this construction is able to be placed indoors.
| `bCanOnlyPlaceOnTerrain` | `bool`  | When true, this construction can only be placed on terrain.