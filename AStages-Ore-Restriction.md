# AStages Ore Restriction

## Overview
Ore restrictions control the ability to hide and correctly "override" blocks with other specific block based on progression stages. This feature enables tailored resource availability, enhancing challenge and progression in custom gameplay scenarios.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForOre(id, stage, original, replacement)`    | Create and add generic dimension restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`original`: block to be replaced.<br>`replacement`: block that replaces. | AOreRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForOre("astages/ore", "stage_ore", Blocks.EMERALD_ORE.defaultBlockState(), Blocks.STONE.defaultBlockState())
```
