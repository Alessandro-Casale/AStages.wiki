# AStages Screen Restriction

## Overview
Screen Restrictions limits access to specific in-game screens, such as inventories, crafting tables, or GUIs, based on progression stages. This allows for controlled access to features and interfaces, adding depth and customization to gameplay experiences.

---

## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addRestrictionForScreen(id, stage, menuType)`    | Create and add generic dimension restriction. | `id`: arbitrary string used as identifier.<br>`stage`: progression stage.<br>`menuType`: menu to be restricted. | AScreenRestriction |
---

## Examples

### Basic Usage
```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForScreen("astages/screen", "stage_screen", "minecraft:furnace")
```

### Properties
By default, restrictions tend to block everything (or almost everything!): to allow certain behaviors, all the methods that can be used to customize the restrictions are listed below. For beginners: to understand how these methods should be applied, see the [dedicated section](https://github.com/Alessandro-Casale/AStages/wiki/Restriction-System#attributes-properties).

| Method | Introduced | Description | Parameters |
|--------|------------|-------------|------------|
| `openMessage(Function<MenuType<?>, Component>)` <br> ~~`setOpenMessage(Function<MenuType<?>, Component>)`~~ | v2.2.0 <br> ~~v1.0.0~~ | Defines a custom message displayed when the player attempts to open the screen (e.g. container GUI like furnace, chest, etc.). | `message`: function receiving the MenuType and returning a Component |

### Custom Checker
> [!CAUTION]
> All informations below can be referred only to versions above 1.3.0.

> [!NOTE]
> You need to know at least the basics of Java (Minecraft) and JavaScript (KubeJS) to understand how this method works!

`#setChecker` is a fantastic new method introduced in AStages. When using screen restriction, developers encountered a problem to discriminate between generic GUIs used by vanilla minecraft. In fact, a normal restriction like this one `AStages.addRestrictionForScreen('astages/screen', 'stage_screen', 'generic_9x3')` will restrict all inventories that have a 9x3 GUI, like chests, barrels and so on, and here where this new method comes! You can check simultaneously three different classes of the same instance: `blockState` (the block itself), `blockEntity` (attached to the container) and `abstractContainerMenu` (the menu itself), but remember that `blockState` and `blockEntity` parameters CAN be NULL, check before using them!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForScreen('astages/screen', 'stage_screen', 'generic_9x3')
    // some properties here
    .setChecker((blockState, blockEntity, abstractContainerMenu) => {
        if (blockState != null && blockState.is('chest')) {
            return true
        } 

        return false
    })
```