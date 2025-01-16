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
