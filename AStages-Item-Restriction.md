# AStages Item Restriction

> [!CAUTION]
> All informations below can be referred only to versions above 1.1.0. See [here](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Item-Restriction-(OLD)) for older versions.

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
AStages.addRestrictionForMod("astages/item3", "stage_item", "minecraft")
AStages.addRestrictionForArmor("astages/item4", "stage_item", "diamond_helmet", "diamond_chestplate")

AModels.createPredicateModel("astages:rarity", stack => stack.rarity == $Rarity.EPIC) // ONLY this line MUST be copied in a client script file!
AStages.addRestrictionForPredicate("astages/item5", "stage_item", "astages:rarity")
```

### Properties (For all restriction types!)
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

> [!WARNING]
> `#setHiddenName` and `#setCanBeStoredInContainers` methods only work for AStages 1.3.0 and above!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForItem("astages/item1", "stage_item", Items.OAK_LOG, "chest")
    .setPickUpDelay(60)
    .setCanAttack(false)
    .setCanBeStoredInInventory(false)
    .setCanBeStoredInContainers(false)
    .setCanBeEquipped(false)
    .setCanPickedUp(false)
    .setHideTooltip(true) // Tooltip when mouse is hover an item -> Set custom message with #setHiddenName method
    .setRenderItemName(false) // Item name above hotbar -> Set custom message with #setHiddenName method
    .setHideInJEI(true) // If JEI/REI mod is installed -> Set custom message with #setHiddenName method
    .setCanBePlaced(false)
    .setCanItemBeLeftClicked(false)
    .setCanItemBeRightClicked(false)
    .setCanInteractWithBlock(false)
    .setCanBeDig(true)
    .setHiddenName(stack => Component.literal("Better unfamiliar item display name").append(stack.getHoverName()).withStyle("green"))
    .setDropMessage(stack => Component.literal("Custom message for item").append(stack.getHoverName()).withStyle("green"))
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
AStages.addRestrictionForMod("astages/item1", "stage_mod", "minecraft")
    .ignoreItems("iron_ingot", ...) // Blacklist for items
    .ignoreTags("forge:logs", ...) // Blacklist for tags
```
