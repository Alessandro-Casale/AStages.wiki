# AStages Addon for Curios API

This addon provides integration between **AStages** and the **Curios API**, allowing you to control whether curios can be equipped and to customize the messages shown to players when they are restricted.

With this addon, you can:
- Lock or unlock the ability to equip curios for specific stages.
- Display a custom message when a player tries to equip a restricted curio.

---

## How to Use

The addon exposes utility methods inside `AStagesCurios`, which can be used in scripts or via the command-based system in AStages.

---

## Methods

| Method | Description | Parameters |
|--------|-------------|------------|
| `AStagesCurios.setCanBeEquippedInCurioSlots(boolean value, String... restrictionIds)` | Enables or disables the ability to equip curios when a restriction is active. | - `value`: boolean to lock equipping<br>- `restrictionIds`: one or more restriction IDs |
| `AStagesCurios.setCurioMessage(Function<ItemStack, Component> value, String... restrictionIds)` | Defines the message shown when a player tries to equip a restricted curio. | - `value`: function returing the message<br>- `restrictionIds`: one or more restriction IDs |

---

## Examples