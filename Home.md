
Welcome to the AStages wiki!

## AStages mod is OUT!

This mod introduces a new system for creating and managing player stages within Minecraft (Concept highly inspired to GameStages mods). It allows server admins and modpack developers to set up custom progression stages, restricting access to certain items, mods, and dimensions based on the player’s current stage.

> [!CAUTION]
> After 0.6.0 update, you can handle reloading with command `/reload` safely. Before that version, restrictions can't be correctly updated! See reloading section down below for an example: [Reloading](https://github.com/Alessandro-Casale/AStages/wiki#practical-examples).

> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

## Addons
Several addons are under development! Already done are:
- KubeJS support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- JEI/REI support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- In Control! support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- Mekanism recipes support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod). // To be moved to an addon
- Botania recipes support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod). // To be moved to an addon
- Create recipes support: [AStagesCreate](https://www.curseforge.com/minecraft/mc-mods/astages-create) (addon).

## Key Features

- **Custom Player Stages**: Define and manage stages that players can unlock through progression.
- **Item Restrictions**: Control which items players can access in each stage.
- **Mob Restrictions**: Limit the spawn of specific mobs (and, also, replace their spawn) based on the player's progression.
- **Dimension Access Control**: Restrict access to certain dimensions until players reach the appropriate stage.
- **Screen Restrictions**: Disable opening block entity menus until players reach the appropriate stage.
- **Ore Restrictions**: Replace block texture with another one based on the player's progression.
- **Flexible Configuration**: Easily configure stages and restrictions to fit any modpack or server setup.
- **KubeJS Integration**: Easily configure all you need via KubeJS scripts (and with json files soon) and default `PlayerEvents` stages methods were updated to be compatible with new system. 

This mod is ideal for modpack creators and server admins looking to create structured, stage-based gameplay experiences.

## Customization
> [!CAUTION]
> Lot of informations about customization only work for versions above 0.5.0!

One of main features of this mod is the possibility to customize almost everything developer wants! Let's take a look at the `lang` file. Those above are all properties that you could override for creating different and fantastic ways to let the player know all his progress!

> [!WARNING]
> Changes below affect every message in the game! If you want to modify titles for a particular stage see the paragraph below or if you want to change a restriction message see the proper restriction type properties.
```json
{
  "chat.astages.add": "Stage %s added successfully!",
  "chat.astages.info.has_stages": "Stages unlocked by %s:",
  "chat.astages.info.list_item": " - %s",
  "chat.astages.info.no_stages": "No stages unlocked for player %s!",
  "chat.astages.not_present": "Stages %s is not present in your stages",
  "chat.astages.remove": "Stage %s removed successfully!",
  "chat.astages.remove_all": "All stages removed successfully!",
  "config.jade.plugin_astages.block_component_provider": "astages", // if you don't know what you're doing, you probably don't want to change this property :)
  "message.astages.attach": "You don't know how to attack with the %s.",
  "message.astages.breed": "You can't breed %s!",
  "message.astages.dimension": "You can't visit this dimension!",
  "message.astages.drop": "You dropped the %s.",
  "message.astages.mine": "You do not know how to mine with the %s.",
  "message.astages.mount": "You can't mount %s!",
  "message.astages.pickup": "You couldn't pick up the %s.",
  "message.astages.place": "You couldn't place the %s.",
  "message.astages.screen": "You can't open this menu!",
  "message.astages.tame": "You can't tame %s!",
  "message.astages.use": "You don't know how to use the %s.",
  "title.astages.add": "%s unlocked!",
  "tooltip.astages.hidden_name": "Unfamiliar Item",
  "tooltip.astages.item_description": "This item has been staged to [%s]",
  "tooltip.astages.jade_integration.block": "Unfamiliar Block",
  "tooltip.astages.jade_integration.item": "Unfamiliar Item"
}
```

With KubeJS you can also create custom looks for stages! If you want to create custom styles, each method accept `Component`s as parameter.

```js
AStages.customizeStage('stage')
    .setAddTitle('Stage unlocked!') // Default
    .setAddSubTitle('with add subtitle') // Example
    .setRemoveTitle('Stage removed!') // Example
    .setRemoveSubTitle('with remove subtitle') // Example
    .setFadeIn(20) // Default
    .setFadeOut(20) // Default
    .setStay(60) // Default
```

There are also some properties that you can set in the `config` file `astages-common.toml`. The file appears like this one:

```toml
#Enable or disable if mod show a title for each stage add to a player
"Enable Titles" = true
#If previous setting is enabled, set the color of the title that appears
#Allowed Values: BLACK, DARK_BLUE, DARK_GREEN, DARK_AQUA, DARK_RED, DARK_PURPLE, GOLD, GRAY, DARK_GRAY, BLUE, GREEN, AQUA, RED, LIGHT_PURPLE, YELLOW, WHITE, OBFUSCATED, BOLD, STRIKETHROUGH, UNDERLINE, ITALIC, RESET
"Title color" = "RED"
```

## Commands
All commands provided utilities for developers to easily check/add/remove stages from player.
```js
// Add stage to player:
'/astages add <player> <stage>'
@Since("0.5.0") '/astages add <player> <stage> <silentChat> <silentTitle>'

// Remove stage to player: 
'/astages remove <player> <stage>'
@Since("0.5.0") '/astages remove <player> <stage> <silentChat> <silentTitle>'

// Remove all stage to player: 
'/astages remove_all <player>'
@Since("0.5.0") '/astages remove_all <player> <silentChat> <silentTitle>'

// Get all stages for player: 
'/astages info <player>'
@Since("0.5.0") '/astages info' // get stages for player who perform the command.
```

## Basic Concepts

The mod loads restrictions during server startup. The main class, `AStages`, provides all the necessary utilities for managing player stages and restrictions.

- **Player Stage Management**: `AStages` includes methods to add and remove player stages, allowing you to control progression easily.
- **Restriction Management**: Each restriction is initialized with an ID, a stage, and the specific item, mob, or dimension to block.
- **Server-Side Scripts**: All scripts run **server-side** to ensure consistency and prevent client-side manipulation.
- **Modifying Restrictions**: To modify any restriction, you simply need to retrieve it using the `AStages#getRestrictionById` method and then adjust its properties.

## Practical Examples

> [!TIP]
> To define in a more precise way some restriction, you can use ACompareCondition enum provided by AStages to lock, for instance, the wheat only if its growth level is under 4. ACompareCondition could be: "equal", "less", "less_equal", "great", "great_equal".

This section provides practical examples for using the methods in the `AStages` class.

<details>
<summary>Reloading section: reload script without restarting the game!</summary>

### `Reloading section`

You can easily add support for reloading with KubeJS server scripts by simply unwrap methods in any event. KubeJS automatically read the file again:

```js
// Without events! Only in a server script file!
AStages.addRestrictionForItem(...)
AStages.addRestrictionForOre(...)
AStages.addRestrictionForArmor(...)
```
</details>

<details>
<summary>AStageEvents#added: triggered when a stage was added</summary>

### `AStageEvents#added`

Fired when a stage was added to a player. Below is an example of its usage:

```js
AStageEvents.added(event => {
    event.player.tell("Added " + event.getStage())
})

// You can specify what stage listen to
AStageEvents.added('stage_name', event => {
    event.player.tell("Added stage_name")
})
```
</details>

<details>
<summary>AStageEvents#removed: triggered when a stage was removed</summary>

### `AStageEvents#removed`

Fired when a stage was removed to a player. Below is an example of its usage:

```js
AStageEvents.removed(event => {
event.player.tell("Added " + event.getStage())
})

// You can specify what stage listen to
AStageEvents.removed('stage_name', event => {
event.player.tell("Added stage_name")
})
```
</details>

<details>
<summary>AStages#getRestrictionById: get restrictions</summary>

### `AStages#getRestrictionById`

To retrieve and modify a restriction, use the `AStages#getRestrictionById` method. Below is an example of how to retrieve a restriction by its ID:

```js
// Generic Function
AStages.getRestrictionById(type, id)

// Example
AStages.getRestrictionById("item", "astages/item")
AStages.getRestrictionById("mob", "astages/mob")
AStages.getRestrictionById("dimension", "astages/dimension")
AStages.getRestrictionById("screen", "astages/screen")
AStages.getRestrictionById("ore", "astages/ore")
AStages.getRestrictionById("pet", "astages/pet")
AStages.getRestrictionById("recipe", "astages/recipe")
```
</details>

<details>
<summary>AStages#addRestrictionFor...: create restrictions</summary>

### `AStages#addRestrictionFor...`

To add a restriction, use the `AStages#addRestrictionFor...` method. Below is an example of how to add a restriction by its ID and modify its properties:

```js
// Generic Function
AStages.addRestrictionForItem(id, stage, item, item, item, ...)
AStages.addRestrictionForTag(id, stage, tag)
AStages.addRestrictionForArmor(id, stage, armor)
AStages.addRestrictionForPredicate(id, stage, predicate)
AStages.addRestrictionForMod(id, stage, modId)
AStages.addRestrictionForMod(id, stage, modId, ignored) // Ignored: all items NOT included in the restriction!
AStages.addRestrictionForDimension(id, stage, dimension)
AStages.addRestrictionForMob(id, stage, mob)
AStages.addRestrictionForScreen(id, stage, menuType)
AStages.addRestrictionForOre(id, stage, original, replacement)
AStages.addRestrictionForRecipe(id, stage, recipeType, recipeId)
AStages.addRestrictionForCrop(id, stage, cropBlock)
AStages.addRestrictionForCrop(id, stage, cropBlock, compareCondition, age)
AStages.addRestrictionForStructure(id, stage, structure)
AStages.addRestrictionForEffect(id, stage, effect)

// Example
AStages.addRestrictionForItem("astages/item1", "stage_item", Items.OAK_LOG, "chest")
AStages.addRestrictionForTag("astages/item2", "stage_item", "forge:ingots/iron")
AStages.addRestrictionForArmor("astages/item3", "stage_item", "diamond_chestplate")
AStages.addRestrictionForPredicate("astages/item4", "stage_item", stack => stack.is("minecraft:oak_planks"))
AStages.addRestrictionForMod("astages/item5", "stage_item", "minecraft")
AStages.addRestrictionForMod("astages/item6", "stage_item", "minecraft", ["oak_log", "oak_planks"]) // Ignored: all items NOT included in the restriction!
AStages.addRestrictionForDimension("astages/dimension", "stage_dimension", "minecraft:the_nether")
AStages.addRestrictionForMob("astages/mob", "stage_mob", "minecraft:slime")
AStages.addRestrictionForScreen("astages/screen", "stage_screen", "minecraft:furnace")
AStages.addRestrictionForOre("astages/ore", "stage_ore", Blocks.EMERALD_ORE.defaultBlockState(), Blocks.STONE.defaultBlockState())
AStages.addRestrictionForRecipe("astages/recipe", "stage_recipe", "minecraft:smelting", "minecraft:charcoal")
AStages.addRestrictionForCrop("astages/crop1", "stage_crop", "minecraft:wheat")
AStages.addRestrictionForCrop("astages/crop2", "stage_crop", "minecraft:wheat", "less", 4)
AStages.addRestrictionForStructure("astages/structure", "stage_structure", "minecraft:pillager_outpost")
AStages.addRestrictionForEffect("astages/effect", "stage_effect", "minecraft:levitation")
```
</details>

<details>
<summary>AItemRestriction Properties: set all properties for items</summary>

### `AItemRestriction Properties`

Summary of all item restriction properties that you can modify, with explanation. Below is an example of default values:

```js
AStages.getRestrictionById("item", "astages/item")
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
    .setCanItemBeUsed(false) // Like lit fire with flint and steel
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
</details>

<details>
<summary>ADimensionRestriction Properties: set all properties for dimensions</summary>

### `ADimensionRestriction Properties`

Summary of all dimension restriction properties that you can modify, with explanation. Below is an example of default values:

```js
AStages.getRestrictionById("dimension", "astages/dimension")
    .setBidirectional(false) // UNDER DEVELOPMENT: restrict go and come from and to dimension restricted
    .setDimensionMessage(dimension => Component.literal("Custom message for dimension ").append(dimension).withStyle("green"))
```
</details>

<details>
<summary>AMobRestriction Properties: set all properties for mobs</summary>

### `AMobRestriction Properties`

Summary of all mob restriction properties that you can modify, with explanation. Below is an example of default values:

```js
AStages.getRestrictionById("mob", "astages/mob")
    .setDisableSpawner(true) // Prevent mob from spawning from spawners
    .setDimension("minecraft:the_nether") // EXAMPLE: Disable spawning only in particular dimension
    .setReplacing("minecraft:slime") // EXAMPLE: replace mob spawning with another
```
</details>

<details>
<summary>AScreenRestriction Properties: set all properties for menus</summary>

### `AScreenRestriction Properties`

Summary of all screen restriction properties that you can modify, with explanation. Below is an example of default values:

```js
AStages.getRestrictionById("screen", "astages/screen")
    .setOpenMessage(menu => Component.literal("Custom message for screen ").append(menu).withStyle("green"))
```
</details>

<details>
<summary>APetRestriction Properties: set all properties for pets/animals</summary>

### `APetRestriction Properties`

Summary of all screen restriction properties that you can modify, with explanation. Below is an example of default values:

```js
AStages.getRestrictionById("pet", "astages/pet")
    .setTamable(false)
    .setBreedable(false)
    .setMountable(false)
    .setTameMessage(entity => Component.literal("Custom message for entity ").append(entity).withStyle("green"))
    .setBreedMessage(entity => ...)
    .setMountMessage(entity => ...)
```
</details>