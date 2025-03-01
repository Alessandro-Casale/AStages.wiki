# AStages Item Restriction

> [!CAUTION]
> All informations below can be referred only to versions above 1.2.0. See [here](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Item-Restriction-(OLD)) for older versions.

## Overview
Item Restrictions allow you to control the usage, placing, or possession of specific items within the game. These restrictions can be applied globally or on a per-player basis, enabling fine-tuned gameplay customization. This feature is useful for creating unique progression systems, balancing gameplay, or enforcing server rules.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForItem(id, stage, items...)`    | Create and add generic item restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`items`: variadic parameter of items. | AItemRestriction |
| `AStages.addRestrictionForPredicate(id, stage, model)`    | Create and add item restriction based on predicate condition. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`model`: predicate connected to a model (copied in both client and server). | AItemPredicateRestriction |
| `AStages.addRestrictionForMod(id, stage, mod)`    | Create and add item restriction for all items owned by the same mod. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`mod`: mod id to be restricted. | AItemModRestriction |
| `AStages.addRestrictionForTag(id, stage, tag)`    | Create and add item restriction for all items that have same tag. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`tag`: tag to be restricted. | AItemTagRestriction |
| `AStages.addRestrictionForArmor(id, stage, armor...)`    | Create and add item restriction for armor (more specific restriction, you can use the generic one and set properties). | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`armor`: items to be restricted. | AItemRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForItem("astages/item1", "stage_item", Items.OAK_LOG, "chest")
AStages.addRestrictionForTag("astages/item2", "stage_item", "forge:ingots/iron")
AStages.addRestrictionForArmor("astages/item3", "stage_item", "diamond_helmet", "diamond_chestplate")
AStages.addRestrictionForPredicate("astages/item4", "stage_item", stack => stack.is("minecraft:oak_planks"))
AStages.addRestrictionForMod("astages/item5", "stage_item", "minecraft")
AStages.addRestrictionForMod("astages/item6", "stage_item", "minecraft", "oak_log", "oak_planks") // Ignored: all items NOT included in the restriction!
```

### Properties (For all restriction types!)
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForItem("astages/item1", "stage_item", Items.OAK_LOG, "chest")
    .setPickUpDelay(60)
    .setCanAttack(false)
    .setCanBeStoredInInventory(false)
    .setCanBeEquipped(false)
    .setCanPickedUp(false)
    .setHideTooltip(true) // Tooltip when mouse is hover an item
    .setRenderItemName(false) // Item name above hotbar
    .setHideInJEI(true) // If JEI/REI mod is installed
    .setCanBePlaced(false)
    .setCanItemBeLeftClicked(false)
    .setCanItemBeRightClicked(false)
    .setCanInteractWithBlock(false)
    .setCanBeDig(true)
    .setDropMessage(stack => Component.literal("Custom message for item ").append(stack.getHoverName()).withStyle("green"))
    .setAttackMessage(stack => ...)
    .setPickupMessage(stack => ...)
    .setUsageMessage(stack => ...)
    .setMineMessage(stack => ...)
    .setPlaceMessage(stack => ...)
    .setJadeItemMessage(stack => ...)
    .setJadeBlockMessage(stack => ...)
```

### Properties (For TAG restriction only!)
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForTag("astages/item1", "stage_tag", "forge:ingots/iron")
    .ignoreItems("iron_ingot", ...) // Blacklist for items
```

### Properties (For MOD restriction only!)
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForTag("astages/item1", "stage_mod", "minecraft")
    .ignoreItems("iron_ingot", ...) // Blacklist for items
    .ignoreTags("forge:logs", ...) // Blacklist for tags
```
