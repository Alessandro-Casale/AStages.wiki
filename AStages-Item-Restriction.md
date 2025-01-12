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

### Properties (>= 0.8.0 DEPRECATED!)
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForItem("astages/item1", "stage_item", Items.OAK_LOG, "chest")
    .set(Attributes.PICK_UP_DELAY, 60) // shortcut: .setPickUpDelay(60)
    .set(Attributes.ATTACKING, false) // shortcut: .setCanAttack(false)
    .set(Attributes.STORING_IN_INVENTORY, false) // shortcut: .setCanBeStoredInInventory(false)
    .set(Attributes.EQUIPPING, false) // shortcut: .setCanBeEquipped(false)
    .set(Attributes.PICKING_UP, false) // shortcut: .setCanPickedUp(false)
    .set(Attributes.HIDING_TOOLTIP, true) // shortcut: .setHideTooltip(true)
    .set(Attributes.RENDERING_NAME, false) // shortcut: .setRenderItemName(false)
    .set(Attributes.HIDING_JEI, true) // shortcut: .setHideInJEI(true)
    .set(Attributes.BLOCK_PLACING, false) // shortcut: .setCanBePlaced(false)
    .set(Attributes.LEFT_CLICK_INTERACTIONS, false) // shortcut: .setCanItemBeLeftClicked(false)
    .set(Attributes.RIGHT_CLICK_INTERACTIONS, false) // shortcut: .setCanItemBeRightClicked(false)
    .set(Attributes.BLOCK_BREAKING, false) // shortcut: .setCanBeDig(true)
    .set(ItemAttributes.DROP_MESSAGE, stack => Component.literal("Custom message for item ").append(stack.getHoverName()).withStyle("green"))
    .set(ItemAttributes.ATTACK_MESSAGE, stack => ...)
    .set(ItemAttributes.PICKING_UP_MESSAGE, stack => ...)
    .set(ItemAttributes.USING_MESSAGE, stack => ...)
    .set(ItemAttributes.MINING_MESSAGE, stack => ...)
    .set(ItemAttributes.PLACING_MESSAGE, stack => ...)
    .set(ItemAttributes.JADE_ITEM_MESSAGE, stack => ...)
    .set(ItemAttributes.JADE_BLOCK_MESSAGE, stack => ...)
```

### Properties (<= 0.7.0)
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
    @Deprecated("0.2.2") .setCanBlockBeUsed(false) // Like open inventory
    @Deprecated("0.7.0") .setCanItemBeUsed(false) // Like lit fire with flint and steel
    .setCanItemBeLeftClicked(false)
    .setCanItemBeRightClicked(false)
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
