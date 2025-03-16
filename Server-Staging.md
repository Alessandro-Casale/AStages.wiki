# Server Staging
> [!CAUTION]
> Information below only for versions above 1.1.0!

Here's a new functionality introduced in **1.1.0** update: server staging! This extension in the stage management arises from some issues with the mob restrictions: these, in fact, control the nearest player and activate/deactivate accordingly. Now, with the new update, even the server (in the sense of the created world) has stages associated with it: now everything will be much simpler, add/remove stages to the complete world (instead of doing it manually for all players) and that's it! **No further configuration is needed**: only new commands and settings are introduced to prevent something "violated".

For now server staging is implemented in:
- Mob Restrictions.
- Region Restrictions. (Above 1.2.0)
- Structure Restrictions. (Coming Soon!)

---
## Commands
Below all commands: no description needed, I mean self-explanatory, no?!
```js
'/astages server add <stage>'
'/astages server remove <stage>'
'/astages server remove_all'
'/astages server info'
```

---
## Preventing unexpected behaviours
If you're sure that a stage can be only added to the server, `AStages#customizeStage(...)` comes with a new method! There is also the player-only counterpart!
```js
AStages.customizeStage(...)
    .setServerOnly(true/false) // If this is property is set to true, perform action like adding this stage to the player throws an error!
    .setPlayerOnly(true/false) // On the other hand, actions like adding this stage to the server throws an error!
```