# Welcome to the official AStages Wiki
**AStages** is an advanced and lightweight framework for managing in-game progression. Designed for modpack creators, server administrators, and developers, AStages allows you to divide the gameplay experience into logical blocks called **Stages**, offering complete control over what a player can see, interact with, or use based on their path.

## Addons
Several addons are under development! Already done are:
- KubeJS support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- JEI support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- REI support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- EMI support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- In Control! support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- Jade support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- Fast Workbench support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- LootJS support: [AStages](https://www.curseforge.com/minecraft/mc-mods/astages) (base mod).
- Curios API: [AStages Curios](https://www.curseforge.com/minecraft/mc-mods/astages-curios) (first-party addon, consult the [dedicated page](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Addon-for-Curios-API) in the sidebar menu).
- Pufferfish's Skills: [AStages Pufferfish's Skills](https://www.curseforge.com/minecraft/mc-mods/astages-pufferfishs-skills) (first-party addon, consult the [dedicated page](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Addon-for-Pufferfish's-Skills) in the sidebar menu).
- FTB Quests: [AStages FTB Quests](https://www.curseforge.com/minecraft/mc-mods/astages-ftb-quests) (first-party addon, consult the [dedicated page](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Addon-for-FTB-Quests) in the sidebar menu).
- Mod recipes support: [Recipe Machine Stage](https://www.curseforge.com/minecraft/mc-mods/recipe-machine-stages-zs-js) (another mod that is integrated with AStages, by @Sixih).
___

## How does AStages work?
>[!NOTE]
> As of version 2.0.0, stages can be added or removed even if the Player is offline.
- By default, when a player first logs into the world, their Stage "container" is completely empty. In this state, every game element associated with a specific Stage is **restricted and inaccessible**.
- The exact moment a Stage is added to the container, all content, blocks, recipes, or permissions associated with that stage are **instantly unlocked**. This approach gives you absolute control over progression, allowing you to decide exactly *when* and *how* a player can evolve.

## Player Scope & Server Scope
One of the most interesting features of AStages is the logical separation of Stage containers (the **Scope**). You are not limited to managing individual users; you can manage the entire server.

Scopes are divided into two categories:
 * **Player-Scope:** The Stage is assigned to the individual player's container. Progression is strictly personal and follows the user wherever they go.
 * **Server-Scope (Global Scope):** The Stage is assigned directly to the server. When a Stage is active at the Server level, it is considered **globally unlocked for all players**, regardless of the contents of their personal container.

## Permanent & Temporary Stages
Not all unlocks need to last forever. AStages introduces dynamic **Persistence** management, differentiating Stage stability based on the required gameplay.
- Permanent Stages (Persistent - Default Behavior)
    - These are standard Stages. Once added to the container (Player or Server), they remain active indefinitely until a command or script explicitly decides to remove them.
- Temporary Stages (Non-persistent)
    - A true game-changer for dynamic gameplay. **Temporary Stages** allow you to define a validity timer expressed in real time.
    - The countdown of the Stage associated with the player advances **only while the player is actually online**.
    - When the timer expires, the framework automatically and cleanly removes the Stage from its respective container (be it an individual Player or the Server), instantly restoring the restrictions.

___

## The Restriction System
If **Stages** represent the unlock keys in a player's journey, **Restrictions** are the padlocks placed in the game world. A restriction denies access to a specific mechanic (an item, a dimension, an enchantment) until the player (or the server) obtains the corresponding Stage.

## How do Yìyou Register a Restriction?
AStages offers you two complementary paths to apply restrictions, adapting to both advanced modpack creators and server administrators:
 1. **Via KubeJS Scripts (Recommended):** The most powerful method. It allows you to define complex restrictions at server startup and unlocks full customization of every single attribute.
 2. **Via Simple Restrictions (In-Game):** Ideal for quick changes and "on-the-fly" setups. You can add, remove, or manage restrictions directly in-game via commands, without touching a line of code or restarting the server.

## Basic Restriction Parameters 
> [!IMPORTANT]
> Multiple different restrictions (with different IDs) can be linked to the **same** Stage. This way, by unlocking a single Stage, the player will remove multiple restrictions simultaneously.
To be valid, every single restriction must be registered with two fundamental and mandatory parameters:
 * **ID (Unique Identifier):** An arbitrary text string that identifies *that specific restriction*. It must be unique across the entire server to avoid conflicts.
   * *Examples of good IDs:* diamond_sword, lock_nether_phase_1, ban_fly_enchant, modid:utensils.
 * **Stage:** The name of the Stage required to unlock this restriction.

## Attributes
Each type of restriction is not a simple ON/OFF switch. Each possesses a series of specific **Attributes (Properties)** that can be modified individually (an exclusive feature via *KubeJS*). This allows you to vary the behavior of the same restriction based on precise conditions.

___

## The Catalog of Available Restrictions
AStages provides no fewer than **13 categories** of restrictions, virtually covering every aspect of Minecraft gameplay. Below is the complete list with their respective operating logics.

- [Crop Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Crop-Restriction): this restriction freezes the biological growth cycles of plants and crops, blocking their advancement through the various maturation stages (*ages*) predefined by the game.
- [Dimension Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Dimension-Restriction): controls access to game dimensions. It can block entry permanently or manage progression via **stay timers** and **limits on the maximum number of accesses** allowed.
- [Effect Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Effect-Restriction): regulates the application of status effects (buffs or debuffs) on the player. It allows you to completely deactivate a certain effect or to filter it surgically, blocking it only starting from a specific potency level (*amplifier*).
- [Enchant Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Enchant-Restriction): manages the enchantment ecosystem. It can block the generation of books with a specific enchantment, the use of tools that possess it, and inhibits its application both within the *Enchanting Table* and the *Anvil*.
- [Item Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Item-Restriction): manages access to items. In addition to preventing their use or crafting, it features advanced and optimized inventory management. It can even **restrict the capacity of containers** (e.g., chests, backpacks) to hold certain items, allowing you to customize and block specific interaction slots.
- [Loot Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Loot-Restriction): intercepts game Loot Tables. If a player does not have the required stage, forbidden items will be blocked and, if configured, **dynamically replaced** with other items determined by you.
- [Mob Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Mob-Restriction): inhibits entity spawning. You can block mob generation by filtering the process through advanced options such as light level, current biome, or specific dimension.
- [Ore Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Ore-Restriction): allows hiding or modifying interactions with ore blocks (and more) in the world, preventing players from gathering resources they are not yet ready for.
- [Pet Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Pet-Restriction): blocks interaction mechanics with mobs and mounts. It allows you to selectively block **Breeding**, **Taming**, and **Mounting** (the ability to ride the entity).
- [Recipe Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Recipe-Restriction): blocks the creation and transformation of materials. It natively intercepts all vanilla processing mechanics, including *Crafting*, *Smelting*, *Smoking*, *Blasting*, *Smithing*, *Stonecutter*, and *Campfire Cooking*, preventing the execution of the recipe directly server-side.
- [Region Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Region-Restriction): limits player interaction and the effects of explosions within circumscribed areas. The areas can be geometrically defined in two ways: as three-dimensional parallelepipeds (by setting the coordinate vectors ($X_1$, $Y_1$, $Z_1$ $\rightarrow$ $X_2$, $Y_2$, $Z_2$)) or as spheres (by providing the center coordinates and the radius of action).
- [Screen Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Screen-Restriction): controls Graphical User Interfaces (GUIs). It blocks the opening of block or machinery menus, while simultaneously collecting and tracking exact information about the specific block the player attempted to interact with.
- [Structure Restriction](https://github.com/Alessandro-Casale/AStages/wiki/AStages-Structure-Restriction): prevents access to generated structures. It generates an actual **physical collision boundary** around the structure, blocking player entry, interactions, and even explosion damage directed at the structure itself.

## Further Reading
To discover the full list of **Attributes** and practical code examples for each restriction, consult the dedicated pages in the sidebar menu.