# AStages Structure Restriction

## Overview
Structure Restrictions allow you to control access to or interaction with specific structures within the game. This includes limiting entry, preventing interactions with blocks or entities within the structure, or restricting the explosion that can happen. These restrictions are useful for creating progression-based exploration, protecting important areas, or ensuring that specific structures are only accessible under certain conditions.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForStructure(id, stage, structure...)`    | Create and add generic structure restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`structure`: all structures to be restricted. | AStructureRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForStructure("astages/structure", "stage_structure", "minecraft:pillager_outpost")
```

### Properties
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `allowAttack()` <br> ~~`setCanAttackEntities(boolean)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Enables player attacks inside the structure. By default, attacks are disabled unless explicitly allowed. | `value`: true to allow attacking |
| `denyEnter()` <br> ~~`setCanEnter(boolean)`~~ | v2.2.0 <br> ~~v2.1.0~~ | Explicitly disables structure entry restriction (players are prevented from entering the structure). When disabled, a solid boundary prevents entry. | `value`: true to allow entering |
| `allowInteractions()` <br> ~~`setCanInteract(boolean)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Enables player interactions (blocks/entities) inside the structure. | `value`: true to allow interactions |
| `allowPlacement()` <br> ~~`setCanBlockBePlaced(boolean)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Allows players to place blocks inside the structure. | `value`: true to allow block placement |
| `allowBreaking()` <br> ~~`setCanBlockBeBroken(boolean)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Allows players to break blocks inside the structure. | `value`: true to allow block breaking |
| `explosionsAffectBlocks()` <br> ~~`setMakeExplosionsAffectBlocks(boolean)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Enables explosions to destroy blocks inside the structure. | `value`: true to enable block damage from explosions |
| `explosionsAffectEntities()` <br> ~~`setMakeExplosionsAffectEntities(boolean)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Enables explosions to damage entities inside the structure. | `value`: true to enable entity damage from explosions |
| `allowBreakableStates(BlockState...)` <br> ~~`addAllowedBreakableStates(BlockState...)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Adds specific block states that are always allowed to be broken inside the structure, overriding general restrictions. | `states`: list of allowed block states |
| `allowPlaceableStates(BlockState...)` <br> ~~`addAllowedPlaceableStates(BlockState...)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Adds specific block states that are always allowed to be placed inside the structure. | `states`: list of allowed block states |
| `allowInteractableStates(BlockState...)` <br> ~~`addAllowedInteractableStates(BlockState...)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Adds specific block states that can always be interacted with inside the structure. | `states`: list of allowed block states |
| `allowBreakableBlocks(Block...)` <br> ~~`addAllowedBreakableBlocks(String...)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Adds specific blocks that are always allowed to be broken inside the structure. | `blocks`: list of block types |
| `allowPlaceableBlocks(Block...)` <br> ~~`addAllowedPlaceableBlocks(String...)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Adds specific blocks that are always allowed to be placed inside the structure. | `blocks`: list of block types |
| `allowInteractableBlocks(Block...)` <br> ~~`addAllowedInteractableBlocks(String...)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Adds specific blocks that can always be interacted with inside the structure. | `blocks`: list of block types |
| `allowTargetableEntities(EntityType<?>...)` <br> ~~`addAllowedTargetableEntities(String...)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Defines which entities can be targeted inside the structure (e.g. attacked or interacted with). | `entities`: list of entity types |
| `attackMessage(Function<ResourceLocation, Component>)` <br> ~~`setAttackMessage(Function<ResourceLocation, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when a player attempts to attack inside the structure. | `message`: function receiving structure ID |
| `interactMessage(Function<ResourceLocation, Component>)` <br> ~~`setInteractMessage(Function<ResourceLocation, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when a player attempts an interaction inside the structure. | `message`: function receiving structure ID |
| `enterMessage(Function<ResourceLocation, Component>)` <br> ~~`setEnterMessage(Function<ResourceLocation, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when a player attempts to enter the structure area. | `message`: function receiving structure ID |
| `placeMessage(Function<ResourceLocation, Component>)` <br> ~~`setPlaceMessage(Function<ResourceLocation, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when a player attempts to place a block inside the structure. | `message`: function receiving structure ID |
| `breakMessage(Function<ResourceLocation, Component>)` <br> ~~`setBreakMessage(Function<ResourceLocation, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when a player attempts to break a block inside the structure. | `message`: function receiving structure ID |
