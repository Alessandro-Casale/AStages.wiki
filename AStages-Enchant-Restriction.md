# AStages Enchant Restriction

## Overview
Enchant Restrictions automatically remove forbidden enchantments from items that enter the player's inventory, hide them from the enchanting table, and prevent the use of restricted enchanted books in the anvil.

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

### Properties
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `allowAnvil()` <br> ~~`setCanBeUsedInAnvil(boolean value)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Allows the enchantment to be used in an anvil. | - |
| `allowEnchantingTable()` <br> ~~`setCanBeUsedInEnchantingTable(boolean value)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Allows the enchantment to be used in the enchanting table. | - |
| `allowInventoryStorage()` <br> ~~`setCanBeStoredInInventory(boolean value)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Allows the enchantment item to be stored in the player inventory. | - |