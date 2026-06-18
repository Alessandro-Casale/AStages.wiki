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
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `matchAllBlockStates()` <br> ~~`setStageAllBlockStates(boolean)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Applies the restriction to all block states of the original ore block. If enabled, every variant/state of the block will be affected. | - |
| `affectPlayerActions()` <br> ~~`setAffectsPlayerActions(boolean)`~~ | v2.2.0 <br> ~~v1.3.0~~ | When enabled, item restrictions will check the replacement block instead of the original ore when validating player interactions. | - |
