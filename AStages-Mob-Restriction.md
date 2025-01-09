# AStages Mob Restriction

## Overview
Mob Restrictions allow you to control interactions with specific mobs in the game. This includes restricting spawning and replacing with certain mobs. These restrictions are useful for balancing gameplay, creating themed worlds, or enforcing progression systems tied to specific mobs.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForMob(id, stage, mob)`    | Create and add generic mob restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`mob`: mob to be restricted. | AMobRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForMob("astages/mob", "stage_mob", "minecraft:slime")
```

### Properties (>= 0.8.0)
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForMob("mob", "astages/mob")
    .set(Attributes.SPAWNER, false) // shortcut: .setDisableSpawner(true) Prevent mob from spawning from spawners
    .set(Attributes.DIMENSION, "minecraft:the_nether") // shortcut: .setDimension("minecraft:the_nether") EXAMPLE: Disable spawning only in particular dimension
    .set(Attributes.REPLACE, "minecraft:slime") // .setReplacing("minecraft:slime") EXAMPLE: replace mob spawning with another
```

### Properties (<= 0.8.0)
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForMob("mob", "astages/mob")
    .setDisableSpawner(true) // Prevent mob from spawning from spawners
    .setDimension("minecraft:the_nether") // EXAMPLE: Disable spawning only in particular dimension
    .setReplacing("minecraft:slime") // EXAMPLE: replace mob spawning with another
```
