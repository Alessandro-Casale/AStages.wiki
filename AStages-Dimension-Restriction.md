# AStages Dimension Restriction

## Overview
Dimension Restrictions enable you to control player access to specific dimensions within the game world. These restrictions can be applied to teleportation, allowing for customized progression paths, lore-driven gameplay, or restricted areas for events or challenges.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForDimension(id, stage, dimension)`    | Create and add generic dimension restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`dimension`: dimension to be restricted. | ADimensionRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForDimension("astages/dimension", "stage_dimension", "minecraft:the_nether")
```

### Properties
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `allowBidirectional()` <br> ~~`setBidirectional(boolean)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Enables bidirectional restriction behavior. When enabled, the restriction applies both when entering and leaving the dimension. | - |
| `maxStayTime(ATime)` <br> ~~`setMaxStayTimer(ATime)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Defines the maximum amount of time a player is allowed to stay inside the dimension before being affected by the restriction. If not set, the dimension is fully restricted. | `timer`: maximum allowed stay time |
| `maxAccess(int)` <br> ~~`setMaxAccess(int)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Sets the maximum number of allowed accesses to the dimension per player. | `value`: number of allowed accesses |
| `timerFormatting(ChatFormatting)` <br> ~~`setTimerFormatting(String)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Defines the text formatting used for dimension timer messages. | `value`: chat formatting style |
| `enterMessage(Function<ResourceLocation, Component>)` <br> ~~`setDimensionMessage(Function<ResourceLocation, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when a player enters the dimension. | `message`: function receiving dimension ID |
| `leaveMessage(Function<ResourceLocation, Component>)` <br> ~~`setLeaveDimensionMessage(Function<ResourceLocation, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when a player leaves the dimension. | `message`: function receiving dimension ID |
| `expiredMessage(Function<ResourceLocation, Component>)` <br> ~~`setExpiredDimensionMessage(Function<ResourceLocation, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when a player can no longer access or stay in the dimension due to restriction expiration. | `message`: function receiving dimension ID |

---

## Added Timers!
A brand new way to interact with dimension was added! Now developers, rather than totally restrict a dimension, can now set a timer for exploring that and a maximum number of access to the dimension!

```js
AStages.addRestrictionForDimension("astages/dimension", "stage_dimension", "minecraft:the_nether")
    .maxStayTime(ATime("20s")) // DEFAULT: null -> dimension completely restricted if this value is not set!
    .timerFormatting("green") // DEFAULT: Gold
    .maxAccess(2) // DEFAULT: 1
    .expiredMessage(...) // You can also set a custom message when player CANNOT access this dimension!

// ATime class accepts real-life hours, minutes and seconds, in this format (and so on!): 
ATime("30s")
ATime("1m 50s")
ATime("2m")
ATime("1h 5m")
ATime("1h 10m 20s")
```

There are also new commands for resetting and manipulating data!

```js
'astages timer reset_all <players> <restriction_id>'
'astages timer reset_access <players> <restriction_id>'
'astages timer reset_timer <players> <restriction_id>'
'astages timer set_timer <players> <restriction_id> <value>' // Timers are in TICKS!
'astages timer set_access <players> <restriction_id> <value>'
```
