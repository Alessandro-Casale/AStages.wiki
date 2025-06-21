# AStages Region Restriction

## Overview
> [!CAUTION]
> Everything written in this page can be referred only to versions above 1.2.0!

Region Restrictions allow you to define custom restrictions for specific areas in the game world. With region restrictions, you can prevent block and item interaction, disable mob spawning, and block explosions within defined regions. Perfect for creating safe zones, protected dungeons, or areas with progressive gameplay mechanics, all controlled through the stage system.

---

## Methods
> [!TIP]
> Region restrictions require a type that define the shape of the box: it could be "cube" or "sphere". (Enum: ARegionRestriction.Type)

| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForRegion(id, stage, type, center, deltaX, deltaY, deltaZ)`    | Create and add region restriction with center and lengths. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`type`: type of shape.<br>`center`: block pos that indicates the center of the shape.<br>`deltaX`: length along x-axis.<br>`deltaY`: length along y-axis.<br>`deltaZ`: length along z-axis. | ARegionRestriction |
| `AStages.addRestrictionForRegion(id, stage, type, minX, minY, minZ, maxX, maxY, maxZ)`    | Create and add region restriction with a pair of coordinates. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`type`: type of shape.<br>`minX`: first value for x coordinate.<br>`minY`: first value for y coordinate.<br>`minZ`: first value for z coordinate.<br>`maxX`: second value for x coordinate.<br>`maxY`: second value for y coordinate.<br>`maxZ`: second value for z coordinate. | ARegionRestriction |
| `AStages.addRestrictionForRegion(id, stage, type, center, radius)`    | Create and add region restriction with center and radius. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`type`: type of shape.<br>`center`: block pos that indicates the center of the shape.<br>`radius`: length along x/y/z axis. | ARegionRestriction |
| `AStages.addRestrictionForRegion(id, stage, type, from, to)`    | Create and add region restriction with a pair of coordinates. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`type`: type of shape.<br>`from`: block pos indicates first position.<br>`to`: block pos indicates second position. | ARegionRestriction |
---

## Examples

### Basic Usage
> [!WARNING]
> Cube/sphere types are interchangeable!

```js
// Server Script Folder -> file.js (arbitrary file name).
// Cube/sphere are interchangeable!
AStages.addRestrictionForRegion("astages/region1", "stage_region", "cube", new BlockPos(0, 0, 0), 10, 10, 10)
AStages.addRestrictionForRegion("astages/region2", "stage_region", "sphere", 0, 0, 0, 10, 10, 10)
AStages.addRestrictionForRegion("astages/region3", "stage_region", "cube", new BlockPos(0, 0, 0), 10)
AStages.addRestrictionForRegion("astages/region4", "stage_region", "sphere", new BlockPos(0, 0, 0), new BlockPos(10, 10, 10))
```

### Properties
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

> [!WARNING]
> `#setPerformCommands`, `#addDisabledCommands` and `#setCommandMessage` methods only works for AStages 1.3.0 and above!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForRegion("astages/region1", "stage_region", "cube", new BlockPos(0, 0, 0), 10, 10, 10)
    .setCanInteract(false)
    .setMakeExplosionsAffectBlocks(false)
    .setMakeExplosionsAffectEntities(false)
    .setEnableMobSpawning(false)
    .setInteractMessage(() => Component.literal("Custom message for region!").withStyle("green"))
    .setDimension('minecraft:overworld') // EXAMPLE: enable this restriction only a specific dimension
    .setPerformCommands(false) // If set to false, it disables execution of the commands defined in method 'addDisabledCommands'
    .addDisabledCommands('forge tps', '/home') // '/' is ignored!
    .setCommandMessage(commandExecuted => ...)
```
