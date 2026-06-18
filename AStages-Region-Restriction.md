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
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `allowInteractions(boolean)` <br> ~~`setCanInteract(boolean)`~~ | v2.2.0 <br> ~~v1.2.0~~ | Enables or disables all player interactions inside the region. | `value`: true to allow interactions, false to deny |
| `explosionsAffectBlocks(boolean)` <br> ~~`setMakeExplosionsAffectBlocks(boolean)`~~ | v2.2.0 <br> ~~v1.2.0~~ | Controls whether explosions can destroy blocks inside the region. | `value`: true to allow block damage from explosions |
| `explosionsAffectEntities(boolean)` <br> ~~`setMakeExplosionsAffectEntities(boolean)`~~ | v2.2.0 <br> ~~v1.2.0~~ | Controls whether explosions can damage entities inside the region. | `value`: true to allow entity damage from explosions |
| `allowMobSpawning(boolean)` <br> ~~`setEnableMobSpawning(boolean)`~~ | v2.2.0 <br> ~~v1.2.0~~ | Enables or disables mob spawning inside the region. | `value`: true to allow spawning |
| `denyCommands(boolean)` <br> ~~`setPerformCommands(boolean)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Enables or disables command execution inside the region. If disabled, blocked commands defined via `denyCommands(String...)` are ignored. | `value`: true to deny commands |
| `denyCommands(String...)` <br> ~~`addDisabledCommands(String...)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Adds specific commands that are blocked inside the region. The leading “/” is automatically ignored. | `commands`: list of command names (e.g. `home`, `forge tps`) |
| `interactMessage(Supplier<Component>)` <br> ~~`setInteractMessage(Supplier<Component>)`~~ | v2.2.0 <br> ~~v1.2.0~~ | Message displayed when a player attempts an interaction inside the region. | `message`: supplier returning a Component |
| `commandMessage(Function<String, Component>)` <br> ~~`setCommandMessage(Function<String, Component>)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Message displayed when a blocked command is executed inside the region. | `message`: function receiving the command string and returning a Component |