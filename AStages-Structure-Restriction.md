# AStages Structure Restriction

## Overview
> [!CAUTION]
> Everything written in this page can be referred only to versions above 0.7.0!

Structure Restrictions allow you to control access to or interaction with specific structures within the game. This includes limiting entry, preventing interactions with blocks or entities within the structure, or restricting the explosion that can happen. These restrictions are useful for creating progression-based exploration, protecting important areas, or ensuring that specific structures are only accessible under certain conditions.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForStructure(id, stage, structure)`    | Create and add generic structure restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`mob`: restriction to be restricted. | AStructureRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForStructure("astages/structure", "stage_structure", "minecraft:pillager_outpost")
```

### Properties (>= 0.8.0)
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForStructure("astages/structure", "stage_structure", "minecraft:pillager_outpost")
    .set(Attributes.ATTACKING, false) // shortcut: .setCanAttackEntities(false)
    .set(Attributes.ENTERING, false) @NotYetImplemented // shortcut: .setCanEnter(false)
    .set(Attributes.GENERIC_INTERACTIONS, false) // shortcut: .setCanInteract(false)
    .set(Attributes.BLOCK_PLACING, false) // shortcut: .setCanBlockBePlaced(false)
    .set(Attributes.BLOCK_BREAKING, false) // shortcut: .setCanBlockBeBroken(false)
    .set(Attributes.EXPLOSIONS_AFFECT_BLOCKS, false) // shortcut: .setMakeExplosionsAffectBlocks(false)
    .set(Attributes.EXPLOSIONS_AFFECT_ENTITIES, false) // shortcut: .setMakeExplosionsAffectEntities(false)
    .set(StructureAttributes.ATTACK_MESSAGE, structure => Component.literal("Custom message for structure ").append(structure.getHoverName()).withStyle("green"))
    .set(StructureAttributes.INTERACT_MESSAGE, structure => ...)
    .set(StructureAttributes.ENTER_MESSAGE, structure => ...)
    .set(StructureAttributes.PLACING_MESSAGE, structure => ...)
    .set(StructureAttributes.MINING_MESSAGE, structure => ...)
```

### Properties (<= 0.7.0)
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForStructure("astages/structure", "stage_structure", "minecraft:pillager_outpost")
    .setCanAttackEntities(false)
    .setCanEnter(false) @NotYetImplemented
    .setCanInteract(false)
    .setCanBlockBePlaced(false)
    .setCanBlockBeBroken(false)
    .setMakeExplosionsAffectBlocks(false)
    .setMakeExplosionsAffectEntities(false)
    .setAttackMessage(structure => Component.literal("Custom message for structure ").append(structure.getHoverName()).withStyle("green"))
    .setInteractMessage(structure => ...)
    .setEnterMessage(structure => ...)
    .setPlaceMessage(structure => ...)
    .setBreakMessage(structure => ...)
```
