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
> [!NOTE]
> You don't need to set all properties for each restriction: changes should be done only when you want to modify default values!

```js
// Server Script Folder -> file.js (arbitrary file name).
AStages.addRestrictionForScreen("astages/screen", "stage_screen", "minecraft:furnace")
    .setOpenMessage(menu => Component.literal("Custom message for screen ").append(menu).withStyle("green"))
```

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