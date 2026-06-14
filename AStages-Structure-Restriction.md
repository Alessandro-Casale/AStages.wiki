# AStages Structure Restriction

## Overview
> [!CAUTION]
> Everything written in this page can be referred only to versions above 0.7.0!

Structure Restrictions allow you to control access to or interaction with specific structures within the game. This includes limiting entry, preventing interactions with blocks or entities within the structure, or restricting the explosion that can happen. These restrictions are useful for creating progression-based exploration, protecting important areas, or ensuring that specific structures are only accessible under certain conditions.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForStructure(id, stage, structure...)`    | Create and add generic structure restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`structure`: all structures to be restricted. | AStructureRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForStructure("astages/structure", "stage_structure", "minecraft:pillager_outpost")
```

### Properties
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

> [!WARNING]
> `#setCanEnter` method show a solid border that block player outside the structure and it only works for AStages 2.1.0 and above!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForStructure("astages/structure", "stage_structure", "minecraft:pillager_outpost")
    .setCanAttackEntities(false)
    .setCanEnter(false)
    .setCanInteract(false)
    .setCanBlockBePlaced(false)
    .setCanBlockBeBroken(false)
    .setMakeExplosionsAffectBlocks(false)
    .setMakeExplosionsAffectEntities(false)
    .addAllowedBreakableBlocks('iron_bars') // EXAMPLE: for demonstration purposes only!
    .addAllowedPlaceableBlocks('cobblestone', 'stone_bricks') // EXAMPLE: for demonstration purposes only!
    .addAllowedInteractableBlocks('chest') // EXAMPLE: for demonstration purposes only!
    .addAllowedBreakableStates(Blocks.COBBLESTONE.defaultBlockState()) // EXAMPLE: for demonstration purposes only!
    .addAllowedPlaceableStates(Blocks.COBBLESTONE.defaultBlockState()) // EXAMPLE: for demonstration purposes only!
    .addAllowedInteractableStates(Blocks.CHEST.defaultBlockState()) // EXAMPLE: for demonstration purposes only!
    .addAllowedTargetableEntities('minecraft:pillager') // EXAMPLE: for demonstration purposes only!
    .setAttackMessage(structure => Component.literal("Custom message for structure ").append(structure.getHoverName()).withStyle("green"))
    .setInteractMessage(structure => ...)
    .setEnterMessage(structure => ...)
    .setPlaceMessage(structure => ...)
    .setBreakMessage(structure => ...)
```
