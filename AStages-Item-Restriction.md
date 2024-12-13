# AStages Item Restriction

## Overview
Item Restrictions allow you to control the usage, placing, or possession of specific items within the game. These restrictions can be applied globally or on a per-player basis, enabling fine-tuned gameplay customization. This feature is useful for creating unique progression systems, balancing gameplay, or enforcing server rules.

---

## Methods

| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForItem(id, stage, items...)`    | Create and add generic item restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`items`: variadic parameter of items. | AItemRestriction |
| `AStages.addRestrictionForPredicate(id, stage, predicate)`    | Create and add item restriction based on predicate condition. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`predicate`: predicate tester. | AItemRestriction |
| `AStages.addRestrictionForMod(id, stage, mod)`    | Create and add item restriction for all items owned by the same mod. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`mod`: mod id to be restricted. | AItemRestriction |
| `AStages.addRestrictionForMod(id, stage, mod, ignored...)`    | Create and add item restriction for all items owned by the same mod, with blacklist. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`mod`: mod id to be restricted.<br>`ignored`: variadic parameter to specify all items that must be ignored. | AItemRestriction |
| `AStages.addRestrictionForTag(id, stage, tag)`    | Create and add item restriction for all items that have same tag. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`tag`: tag to be restricted. | AItemRestriction |
| `AStages.addRestrictionForArmor(id, stage, armor)`    | Create and add item restriction for armor (more specific restriction, you can use the generic one and set properties). | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`armor`: item to be restricted. | AItemRestriction |
---

## Examples
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForItem("astages/item1", "stage_item", Items.OAK_LOG, "chest")
AStages.addRestrictionForTag("astages/item2", "stage_item", "forge:ingots/iron")
AStages.addRestrictionForArmor("astages/item3", "stage_item", "diamond_chestplate")
AStages.addRestrictionForPredicate("astages/item4", "stage_item", stack => stack.is("minecraft:oak_planks"))
AStages.addRestrictionForMod("astages/item5", "stage_item", "minecraft")
AStages.addRestrictionForMod("astages/item6", "stage_item", "minecraft", ["oak_log", "oak_planks"]) // Ignored: all items NOT included in the restriction!
```