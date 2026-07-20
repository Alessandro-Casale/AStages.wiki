# AStages Loot Restriction

## Overview
Loot Restriction in AStages allow you to control the appearance of specific items in loot tables and mob drops. With this feature, you can prevent certain items from being obtained through chests or defeated entities until the appropriate stage is unlocked.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForLoot(id, stage)`    | Create and add generic loot restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage. | ALootRestriction |
---

## Examples

> [!WARNING]
> Loot restriction work differently from other restriction types!

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForLoot('astages/loot', 'stage_loot') // This line instantiate a loot restriction but DOESN'T do anything itself.
```

### Properties
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `applyEverywhere()` <br> ~~`applyForEveryLootTableAndDrop(boolean)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Applies this loot restriction to all loot tables and mob drops globally. When enabled, specific entity or loot table filters are ignored. | - |
| `entityFilter(AFilter filter)` <br> ~~`setEntityFilter('partial' \| 'all')`~~ | v2.2.0 <br> ~~v1.3.0~~ | Defines how entity drops are filtered. `all` removes all mob drops ignoring other rules, `partial` applies normal restrictions. | `filter`: entity filtering mode (`partial` or `all`) |
| `damageTypeFilter(AFilter filter)` | v2.3.0 | Defines how damage types are filtered. `all` removes all entries depending on restricted damage types ignoring other rules, `partial` applies normal restrictions. | `filter`: entity filtering mode (`partial` or `all`) |
| `lootTableFilter(AFilter filter)` <br> ~~`setLootTableFilter('partial' \| 'all')`~~ | v2.2.0 <br> ~~v1.3.0~~ | Defines how loot table items are filtered. `all` removes all loot table drops ignoring other rules, `partial` applies normal restrictions. | `filter`: loot table filtering mode (`partial` or `all`) |
| `replacer(Function<ItemStack, ItemStack>)` <br> ~~`setReplacer(Function<ItemStack, ItemStack>)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Replaces loot items dynamically during generation using a transformation function. Take a look at the section [below](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Loot-Restriction#custom-replacer). | `replacer`: function that transforms the original ItemStack into a new ItemStack |
| `restrictForEntities(EntityType<?>...)` | v1.3.0 | Applies this restriction only to the specified entities. Ignored if global application is enabled via `applyEverywhere`. | `entities`: list of entity IDs (e.g. `zombie`, `skeleton`, `blaze`) |
| `restrictForDamageTypes(DamageType...)` | v2.3.0 | Applies this restriction only to the loot tables coming from the specified damage type. Ignored if global application is enabled via `applyEverywhere`. | `damageTypes`: list of damage types (e.g. `mob_attack`, `on_fire`, `cactus`, `campfire`) |
| `restrictForLootTables(String...)` | v1.3.0 | Applies this restriction only to the specified loot tables. Ignored if global application is enabled via `applyEverywhere`. | `lootTables`: list of loot table IDs (e.g. `minecraft:chests/simple_dungeon`) |
| `restrictItems(String...)` | v1.3.0 | Restricts specific item drops from loot generation. | `items`: list of item IDs |
| `restrictTags(String...)` | v1.3.0 | Restricts items matching the specified tags from loot generation. | `tags`: list of item tags |
| `restrictMods(String...)` | v1.3.0 | Restricts all items belonging to the specified mods from loot generation. | `mods`: list of mod IDs |
| `ignoredItems(String...)` | v1.3.0 | Excludes specific items from being affected by loot restrictions. | `items`: list of item IDs to ignore |
| `ignoredTags(String...)` | v1.3.0 | Excludes specific tags from loot restrictions. | `tags`: list of item tags to ignore |
| `restrictBlocks(Block...)` | v2.3.0 | Restricts all entries dropped by the specified blocks. | `blocks`: list of blocks |
| `restrictBlockStates(BlockState...)` | v2.3.0 | Restricts all entries dropped by the specified block state. | `blockStates`: list of block states |
| `ignoredBlockStates(Block...)` | v2.3.0 | Excludes specific block state from being affected by loot restrictions. | `blockStates`: list of block states to ignore |

### Custom Replacer
> [!NOTE]
> You need to know at least the basics of Java (Minecraft) and JavaScript (KubeJS) to understand how this method works!

The method `setReplacer` is used to add another layer of customisation to loot restrictions! When an item is removed from a loot table or mob drop, it is replaced with an empty stack (`Item.empty`), but with this method you can choose whatever you want!

The example below shows how to replace all rotten flashes with 10 blocks of emerald, managing anything else with normal behaviour.

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForLoot('astages/loot', 'stage_loot')
    // some properties here
    .replacer(stack => { // This is the original stack.
        if (stack.is('rotten_flesh')) { // Replace ONLY this type of stack, so you MUST check it!
            return Item.of('emerald_block', 10) // Replace the original stack with a brand new one!
        }

        return stack // Return the same stack if no actions are performed: AStages will remove it for you!
    })
```

### Association
> [!CAUTION]
> AItemPredicateRestriction item restriction type is NOT supported!

> [!WARNING]
> It's highly recommended to use this methods before setting any property!

A fantastic way to integrate loot restrictions with item and mob restrictions is through association. It's not a complex concept: simply it adds two new methods to item and mob restrictions, `associateLootRestriction()` and `associateLootRestriction(custom_id)`, to instantiate a new loot restriction from the properties already set up in the current item or mob restriction. 

You MUST use only one of the two methods described above!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForItem('astages/item', 'stage_item', 'oak_log')
    .associateLootRestriction('custom_id_for_loot_restriction')
    .associateLootRestriction() // astages/item/loot -> /loot will be added at the end of the current item restriction id
```

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForMob('astages/mob', 'stage_mob', 'slime')
    .associateLootRestriction('custom_id_for_loot_restriction')
    .associateLootRestriction() // astages/mob/loot -> /loot will be added at the end of the current mob restriction id
```

The methods create a brand new loot restriction with custom id (or default one) and the same stage of the item or mob restriction. Going forward, for mob restrictions simply sets the `restrictForEntities(...)` method to the same entity types locked in the original restriction, and `setEntityFilter(...)` is set to `AFilter.ALL` to remove all drops. While, for item restrictions, it depends on the type of restriction: for AItemRestriction it restricts all items; for AItemTagRestriction it restricts all tags and add all ignored items; for AItemModRestriction it restricts all mods, while ignoring items and tags; in particular, for ALL item restrictions association, the method `applyForEveryLootTableAndDrop(...)` is set to true, meaning that the item will be removed from all loot tables and mob drops. 