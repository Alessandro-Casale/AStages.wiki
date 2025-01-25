# AStages Crop Restriction

## Overview
Crop Restrictions controls the ability to grow of specific crops based on progression stages. This feature enables tailored farming mechanics, adding depth to resource management and gameplay progression.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForCrop(id, stage, cropBlock)`    | Create and add generic crop restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`cropBlock`: block to be restricted. | ACropRestriction |
| `AStages.addRestrictionForCrop(id, stage, cropBlock, compareCondition, age)`    | Create and add more concisely crop restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`cropBlock`: block to be restricted.<br>`compareCondition`: condition to be applied for age checking.<br>`age`: age to be checked. | ACropRestriction |
---

## Examples

> [!TIP]
> To define in a more precise way some restriction, you can use ACompareCondition enum provided by AStages to lock, for instance, the wheat only if its growth level is under 4. ACompareCondition could be: "equal", "less", "less_equal", "great", "great_equal".

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForCrop("astages/crop1", "stage_crop", "minecraft:wheat")
AStages.addRestrictionForCrop("astages/crop2", "stage_crop", "minecraft:wheat", "less", 4)
```
