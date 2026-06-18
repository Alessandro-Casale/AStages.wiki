# AStages Pet Restriction

## Overview
Pet rRstriction limits the ability to tame, breed, or interact with specific pets based on progression stages. This adds a layer of customization to companion mechanics, enhancing progression-based gameplay.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForPet(id, stage, pet)`    | Create and add generic pet restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`pet`: pet to be restricted. | APetRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForPet("astages/pet", "stage_pet", "minecraft:chicken")
```

### Properties
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `allowTaming()` <br> ~~`setTamable(boolean)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Allows the entity to be tamed by players. | - |
| `allowBreeding()` <br> ~~`setBreedable(boolean)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Allows the entity to breed. | - |
| `allowMounting()` <br> ~~`setMountable(boolean)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Allows the entity to be mounted by players. | - |
| `tameMessage(Function<Entity, Component>)` <br> ~~`setTameMessage(Function<Entity, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when the player attempts to tame the entity. | `message`: function returning a Component based on the entity |
| `breedMessage(Function<Entity, Component>)` <br> ~~`setBreedMessage(Function<Entity, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when the player attempts to breed the entity. | `message`: function returning a Component based on the entity |
| `mountMessage(Function<Entity, Component>)` <br> ~~`setMountMessage(Function<Entity, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Message displayed when the player attempts to mount the entity. | `message`: function returning a Component based on the entity |
