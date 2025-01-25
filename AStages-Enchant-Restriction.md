# AStages Enchant Restriction

## Overview
Crop Restrictions controls the ability to grow of specific crops based on progression stages. This feature enables tailored farming mechanics, adding depth to resource management and gameplay progression.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForEnchant(id, stage, enchantment)`    | Create and add generic enchant restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`enchantment `: enchant to be restricted. | AEnchantRestriction |
| `AStages.addRestrictionForEnchant(id, stage, enchantment, compareCondition, level)`    | Create and add more concisely enchant restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`enchantment`: enchant to be restricted.<br>`compareCondition`: condition to be applied for level checking.<br>`level`: level to be checked. | AEnchantRestriction |
---

## Examples

> [!TIP]
> To define in a more precise way some restriction, you can use ACompareCondition enum provided by AStages to lock, for instance, the enchantment will be restricted only if its level is under 4. ACompareCondition could be: "equal", "less", "less_equal", "great", "great_equal".

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForEnchant("astages/crop1", "stage_crop", "minecraft:protection")
AStages.addRestrictionForEnchant("astages/crop2", "stage_crop", "minecraft:protection", "less", 4)
```
