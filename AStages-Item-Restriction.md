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
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method                                                               | Introduced               | Description                                         | Parameters                                       |
|----------------------------------------------------------------------|--------------------------|-----------------------------------------------------|--------------------------------------------------|
| `allowAttack()`  <br> ~~`setCanAttack(boolean)`~~                        | v2.2.0 <br> ~~v1.1.0~~   | Allows attacking with the item.                     | -                                                |
| `allowInventoryStorage()` <br> ~~`setCanBeStoredInInventory(boolean)`~~  | v2.2.0 <br> ~~v1.1.0~~ | Allows storing the item in player inventory.        | -                                                |
| `allowEquip()` <br> ~~`setCanBeEquipped(boolean)`~~                      | v2.2.0 <br> ~~v1.1.0~~ | Allows equipping the item.                          | -                                                |
| `allowPickup()` <br> ~~`setCanPickedUp(boolean)`~~                       | v2.2.0 <br> ~~v1.1.0~~ | Allows picking up the item.                         | -                                                |
| `allowPlacement()` <br> ~~`setCanBePlaced(boolean)`~~                    | v2.2.0 <br> ~~v1.1.0~~ | Allows placing the item as a block.                 | -                                                |
| `allowMining()` <br> ~~`setCanBeDig(boolean)`~~                          | v2.2.0 <br> ~~v1.1.0~~ | Allows mining the block.                            | -                                                |
| `allowLeftClick()` <br> ~~`setCanItemBeLeftClicked(boolean)`~~           | v2.2.0 <br> ~~v1.1.0~~ | Enables left-click interactions.                    | -                                                |
| `allowRightClick()` <br> ~~`setCanItemBeRightClicked(boolean)`~~         | v2.2.0 <br> ~~v1.1.0~~ | Enables right-click interactions.                   | -                                                |
| `allowContainerStorage()` <br> ~~`setCanBeStoredInContainers(boolean)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Allows storing the item inside containers.          | -                                                |
| `disableBlockInteraction()` <br> ~~`setCanInteractWithBlock(boolean)`~~  | v2.2.0 <br> ~~v1.1.0~~ | Disables all block interactions involving the item. | -                                                |
| `pickupDelay(int value)`  <br> ~~`setPickUpDelay(int)`~~                 | v2.2.0 <br> ~~v1.1.0~~ | Sets the pickup delay (in ticks).                   | `value`: delay before the item can be picked up. (Default: `60`) |
| `showInRecipeViewer()` <br> ~~`showInJEI()`~~ <br> ~~`setHideInJEI(boolean)`~~ | v2.5.0 <br> ~~v2.2.0~~ <br> ~~v1.1.0~~ | Makes the item visible in recipe viewer mods (e.g. JEI, REI, EMI). | - |
| `globalShowName()` | v2.5.0 | Convenience method that shows the item name in every context at once. Equivalent to calling `showActionBarName()`, `showTooltipName()`, `showRecipeViewerName()`, `showJadeItemName()` and `showJadeBlockName()` together. | - |
| `showActionBarName()` | v2.5.0 | Ensures the item name is rendered above the hotbar (this is what `showName()` used to control). | - |
| `showTooltipName()` | v2.5.0 | Shows the item name inside its tooltip. | - |
| `showRecipeViewerName()` | v2.5.0 | Shows the item name inside recipe viewer mods (JEI/REI/EMI). | - |
| `showJadeItemName()` | v2.5.0 | Shows the item name inside the Jade item tooltip. | - |
| `showJadeBlockName()` | v2.5.0 | Shows the item name inside the Jade block tooltip. | - |
| `dropMessage(Function<ItemStack, Component>)` <br> ~~`setDropMessage(Function<ItemStack, Component>)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Triggered when the item is dropped from inventory. | `message`: function returning the drop message. |
| `attackMessage(Function<ItemStack, Component>)` <br> ~~`setAttackMessage(Function<ItemStack, Component>)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Triggered when the item is used to attack an entity. | `message`: function returning the attack message. |
| `pickupMessage(Function<ItemStack, Component>)` <br> ~~`setPickupMessage(Function<ItemStack, Component>)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Triggered when the item is picked up. | `message`: function returning the pickup message. |
| `useMessage(Function<ItemStack, Component>)` <br> ~~`setUsageMessage(Function<ItemStack, Component>)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Triggered when the item is used (right-click interaction). | `message`: function returning the use message. |
| `breakMessage(Function<ItemStack, Component>)` <br> ~~`mineMessage(Function<ItemStack, Component>)`~~ <br> ~~`setMineMessage(Function<ItemStack, Component>)`~~ | v2.5.0 <br> ~~v2.2.0~~ <br> ~~v1.1.0~~ | Triggered when the block is mined. `mineMessage()` still works but is deprecated — use `breakMessage()` instead. | `message`: function returning the mining message. |
| `placeMessage(Function<ItemStack, Component>)` <br> ~~`setPlaceMessage(Function<ItemStack, Component>)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Triggered when the item is used to place a block. | `message`: function returning the placement message. |
| `globalHiddenMessage(Function<ItemStack, Component>)` | v2.5.0 | Convenience method that sets the same replacement message for every context at once. Equivalent to calling `actionBarMessage()`, `tooltipMessage()`, `recipeViewerMessage()`, `jadeItemMessage()` and `jadeBlockMessage()` with the same function. | `message`: function returning the message to use everywhere. |
| `actionBarMessage(Function<ItemStack, Component>)` | v2.5.0 | Defines a custom message shown above the hotbar when the item name is hidden. | `message`: function returning the action bar message. |
| `tooltipMessage(Function<ItemStack, Component>)` | v2.5.0 | Defines a custom message shown in the item's tooltip when the name is hidden. | `message`: function returning the tooltip message. |
| `recipeViewerMessage(Function<ItemStack, Component>)` | v2.5.0 | Defines a custom message shown in recipe viewer mods (JEI/REI/EMI) when the name is hidden. | `message`: function returning the recipe viewer message. |
| `jadeItemMessage(Function<ItemStack, Component>)` <br> ~~`setJadeItemMessage(Function<ItemStack, Component>)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Defines a custom message shown in Jade item tooltips. | `message`: function returning the Jade item tooltip text. |
| `jadeBlockMessage(Function<ItemStack, Component>)` <br> ~~`setJadeBlockMessage(Function<ItemStack, Component>)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Defines a custom message shown in Jade block tooltips. | `message`: function returning the Jade block tooltip text. |
| ~~`showTooltip()`~~ <br> ~~`setHideTooltip(boolean)`~~ | ~~v2.2.0~~ <br> ~~v1.1.0~~ | **Deprecated, no longer functional, no replacement.** Used to hide the item's whole tooltip. Use the `show*Name()` / `*Message()` methods below to control what is displayed in each individual context instead. | - |
| ~~`showName()`~~ <br> ~~`setRenderItemName(boolean)`~~ | ~~v2.2.0~~ <br> ~~v1.1.0~~ | **Deprecated, no longer functional.** Used to render the item name above the hotbar. Replaced by the granular `show*Name()` methods below. | - |
| ~~`hiddenName(Function<ItemStack, Component>)`~~ <br> ~~`setHiddenName(Function<ItemStack, Component>)`~~ | ~~v2.2.0~~ <br> ~~v1.1.0~~ | **Deprecated, no longer functional.** Used to define a single custom hidden item name shown everywhere. Replaced by the context-specific `*Message()` methods below. | - |

### Properties (For TAG restriction only!)
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `ignoreItems(String... items)` | v1.1.0 | Excludes specific items from the tag-based restriction blacklist system. These items will not be affected even if they belong to the tag. | `items`: list of item IDs to ignore (e.g. `minecraft:iron_ingot`) |

### Properties (For MOD restriction only!)
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `ignoreItems(String... items)` | v1.1.0 | Excludes specific items from the mod-based restriction blacklist system. These items will not be affected even if they belong to the mod. | `items`: list of item IDs to ignore (e.g. `minecraft:iron_ingot`) |
| `ignoreTags(String... tags)` | v1.1.0 | Excludes specific tags from the mod-based restriction system. Items belonging to these tags will not be affected by the restriction. | `tags`: list of item tags to ignore (e.g. `forge:logs`) |
