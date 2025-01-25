# AStages Pet Restriction

## Overview
Pet rRstriction limits the ability to tame, breed, or interact with specific pets based on progression stages. This adds a layer of customization to companion mechanics, enhancing progression-based gameplay.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForPet(id, stage, pet)`    | Create and add generic pet restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`pet`: pet to be restricted. | APetRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForPet("astages/pet", "stage_pet", "minecraft:chicken")
```

### Properties
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForPet("astages/pet", "stage_pet", "minecraft:chicken")
    .setTamable(false)
    .setBreedable(false)
    .setMountable(false)
    .setTameMessage(entity => Component.literal("Custom message for entity ").append(entity).withStyle("green"))
    .setBreedMessage(entity => ...)
    .setMountMessage(entity => ...)
```
