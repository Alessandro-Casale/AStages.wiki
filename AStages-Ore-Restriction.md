# AStages Ore Restriction

## Overview
Ore restrictions control the ability to hide and correctly "override" blocks with other specific block based on progression stages. This feature enables tailored resource availability, enhancing challenge and progression in custom gameplay scenarios.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForOre(id, stage, original, replacement)`    | Create and add generic ore restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`original`: block to be replaced.<br>`replacement`: block that replaces. | AOreRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForOre("astages/ore", "stage_ore", Blocks.EMERALD_ORE.defaultBlockState(), Blocks.STONE.defaultBlockState())
```

---

### Properties
> [!CAUTION]
> Those properties only work for AStages versions above 1.3.0!

> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForOre("astages/ore", "stage_ore", Blocks.EMERALD_ORE.defaultBlockState(), Blocks.STONE.defaultBlockState())
    .setStageAllBlockStates(false) // Restrict all block states associated with `original` block
    .setAffectsPlayerActions(false) // Affects the behaviour of item restrictions: if set to true and block is restricted, item restrictions will check the replacement instead of original block
```
