# AStages Dimension Restriction

## Overview
Dimension Restrictions enable you to control player access to specific dimensions within the game world. These restrictions can be applied to teleportation, allowing for customized progression paths, lore-driven gameplay, or restricted areas for events or challenges.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForDimension(id, stage, dimension)`    | Create and add generic dimension restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`dimension`: dimension to be restricted. | ADimensionRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForDimension("astages/dimension", "stage_dimension", "minecraft:the_nether")
```

### Properties
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForDimension("astages/dimension", "stage_dimension", "minecraft:the_nether")
    .setBidirectional(false) // restrict go and come from and to dimension restricted
    .setDimensionMessage(dimension => Component.literal("Custom message for dimension ").append(dimension).withStyle("green"))
    .setLeaveDimensionMessage(dimension => ...)
```
