# AStages Recipe Restriction

## Overview
Recipe restrictions controls access to specific crafting recipes based on player progression stages. This allows for customizing gameplay where players unlock recipes as they advance through stages, adding depth and challenge to crafting mechanics.

---

## Methods

> [!WARNING]
> Note that methods below only work for vanilla recipe types (crafting shaped/shapeless; smelting like furnace, blasting and smoking; smithing; campfire cooking), for mod recipes see [Recipe Machine Stages](https://www.curseforge.com/minecraft/mc-mods/recipe-machine-stages-zs-js) by @Sixih. 

| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForRecipe(id, stage, recipeType, recipeId)`    | Create and add generic recipe restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`recipeType`: recipe type of the current recipe.<br>`recipeId `: recipe id to be restricted. | ARecipeRestriction |
| `AStages.addRestrictionForModRecipe(id, stage, modId)`    | Create and add recipe restrictions for whole mods. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`modId`: mod identifier. | ARecipeModRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForRecipe("astages/recipe1", "stage_recipe", "minecraft:smelting", "minecraft:charcoal")
AStages.addRestrictionForModRecipe('astages/recipe2', 'stage_recipe', 'minecraft')
```
