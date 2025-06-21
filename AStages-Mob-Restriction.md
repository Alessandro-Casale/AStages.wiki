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

### Properties
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

> [!WARNING]
> `#setCanBeAttacked`, `#setCanBeRightClicked`, `#setAttackMessage` and `#setInteractionMessage` methods only works for AStages 1.3.0 and above!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForMob("mob", "astages/mob", "minecraft:slime")
    .setEnableMobSpawning(false) // Prevent mob from spawning (any condition)
    .setReplacing("skeleton") // EXAMPLE: replace mob spawning with another
    .spawnReplacementWithEquipment(false)
    .setEquipment("chest", Item.of("diamond_chestplate").enchant("protection", 4)) // EXAMPLE: give replacement an armour (property above must be set to true!)
    .restrictSpawnType("breeding", "spawner") // EXAMPLE: restrict only particular types of spawning
    .setMinLightLevel(0) // EXAMPLE: restrict spawn above specific light level
    .setMaxLightLevel(7) // EXAMPLE: restrict spawn below specific light level
    .restrictBiomeSpawn("minecraft:plains") // EXAMPLE: restrict spawn only for MORE biomes here
    .setDimension("minecraft:overworld") // EXAMPLE: restrict spawn only for ONE dimension here
    .setCanBeAttacked(true)
    .setCanBeRightClicked(true)
    .setJadeMobMessage(() => Component.literal("New mob message!").withStyle("green")) // If entity spawns, this message will be shown by Jade
    .setAttackMessage(() => ...)
    .setInteractionMessage(() => ...)
```

You can restrict the following mob spawn types (Enum: MobSpawnType - Minecraft base game): natural, chunk_generation, spawner, structure, breeding, mob_summoned, jockey, event, conversion, reinforcement, triggered, bucket, spawn_egg, command, dispenser, patrol.

---

### Properties
> [!CAUTION]
> Those properties only work for AStages versions before 1.1.0!

> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForMob("mob", "astages/mob", "minecraft:slime")
    .setEnableMobSpawning(false) // Prevent mob from spawning (any condition)
    .setDisableSpawner(true) // Prevent mob from spawning from spawners
    .setDimension("minecraft:the_nether") // EXAMPLE: Disable spawning only in particular dimension
    .setReplacing("minecraft:slime") // EXAMPLE: replace mob spawning with another
    .setJadeMobMessage(() => Component.literal("New mob message!"))
```
