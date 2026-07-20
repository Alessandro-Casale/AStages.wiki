# AStages Mob Restriction

## Overview
Mob Restrictions allow you to control interactions with specific mobs in the game. This includes restricting spawning and replacing with certain mobs. These restrictions are useful for balancing gameplay, creating themed worlds, or enforcing progression systems tied to specific mobs.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForMob(id, stage, mob)`    | Create and add generic mob restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`mob`: mob to be restricted. | AMobRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForMob("astages/mob", "stage_mob", "minecraft:slime")
```

### Properties
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `restrictSpawnType(MobSpawnType...)` | v2.2.0 | Restricts allowed spawn types for the mob. | `types`: list of spawn types |
| `minLightLevel(int)` <br> ~~`setMinLightLevel(int)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Sets the minimum light level required for spawning. | `value`: minimum light level |
| `maxLightLevel(int)` <br> ~~`setMaxLightLevel(int)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Sets the maximum light level allowed for spawning. | `value`: maximum light level |
| `restrictBiomeSpawn(ResourceLocation...)` | v2.2.0 | Applies the restriction only when the mob spawns in specific biomes. If the current biome is not listed, the restriction is ignored. | `biomes`: biome identifiers |
| `restrictDimensionSpawn(ResourceLocation...)` <br> ~~`setDimension(ResourceLocation)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Applies the restriction only when the mob spawns in a specific dimension. If the dimension does not match, the restriction is ignored. | `dimensions`: dimension identifiers |
| `ignoredBiomes(ResourceLocation...)` | v2.4.0 | Excludes specific biomes from being affected by mob restrictions. | `biomes`: biome identifiers to ignore |
| `disableOverallSpawning()` <br> ~~`disableSpawning()`~~ <br> ~~`setEnableMobSpawning(boolean)`~~ | v2.3.0 <br> ~~v2.2.0~~ <br> ~~v1.1.0~~ | Disables mob spawning entirely (every condition, all methods above will be ignored) for this restriction. | - |
| `disableAttack()` <br> ~~`setCanBeAttacked(boolean)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Disables player attacks against the mob. | - |
| `disableRightClick()` <br> ~~`setCanBeRightClicked(boolean)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Disables right-click interactions with the mob. | - |
| `replaceWith(EntityType<?>)` <br> ~~`setReplacing(EntityType<?>)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Replaces spawned mob with another entity type. | `value`: replacement entity |
| `spawnWithEquipment()` <br> ~~`spawnReplacementWithEquipment(boolean)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Enables custom equipment handling when replacing a mob spawn. | - |
| `equipment(EquipmentSlot, ItemStack)` <br> ~~`setEquipment(EquipmentSlot, ItemStack)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Adds custom equipment to a replaced mob. | `slot`: equipment slot<br>`stack`: item stack |
| `jadeMessage(Supplier<Component>)` <br> ~~`setJadeMobMessage(Supplier<Component>)`~~ | v2.2.0 <br> ~~v1.1.0~~ | Sets a custom Jade tooltip message for the mob. | `message`: supplier returning a Component |
| `attackMessage(Supplier<Component>)` <br> ~~`setAttackMessage(Supplier<Component>)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Message shown when the mob is attacked. | `message`: supplier returning a Component |
| `interactionMessage(Supplier<Component>)` <br> ~~`setInteractionMessage(Supplier<Component>)`~~ | v2.2.0 <br> ~~v1.3.0~~ | Message shown when interacting with the mob. | `message`: supplier returning a Component |