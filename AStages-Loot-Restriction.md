# AStages Enchant Restriction

## Overview
Loot Restriction in AStages allow you to control the appearance of specific items in loot tables and mob drops. With this feature, you can prevent certain items from being obtained through chests or defeated entities until the appropriate stage is unlocked.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForLoot(id, stage)`    | Create and add generic loot restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage. | ALootRestriction |
---

## Examples

> [!WARNING]
> Loot restriction work differently from other restriction types!

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForLoot('astages/loot', 'stage_loot') // This line instantiate a loot restriction but DOESN'T do anything itself.
```
