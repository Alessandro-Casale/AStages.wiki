# AStages Effect Restriction

## Overview
Effect Restrictions limits a player’s ability to gain or use specific potion effects or status effects based on their progression stage. This adds an extra layer of control and customization to gameplay mechanics.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForEffect(id, stage, effect)`    | Create and add generic effect restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`effect`: effect to be restricted. | AEffectRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForEffect("astages/effect", "stage_effect", "minecraft:levitation")
```
