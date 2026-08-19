# Stage Utils

The mod exposes a complete set of methods for managing stages: granting them to a player, revoking them, and checking them to drive conditional gameplay logic based on progression. The same operations are also available on the server itself, and a mirrored subset is exposed on the client for stages that have been synchronised locally.

---
## Methods for Player Scope (Server Side)
| Method                                                               | Introduced               | Description                                         | Parameters                                       | Return Value
|----------------------------------------------------------------------|--------------------------|-----------------------------------------------------|--------------------------------------------------|----------------------|
| `AStages.addStageToPlayer(stage, player)` | v1.0.0 | Add a stage to the player, showing every alert (title, chat message and action bar).  | `player`: player to add it to. <br> `stage`: stage to add. | - |
| `AStages.addStagesToPlayer(player, stages)` | v2.0.0 | Add multiple stages to the player at once, showing every alert. | `player`: player to add it to.<br>`stages`: stages (as a Set) to add. | - |
| `AStages.addStageToPlayer(player, stage, showTitle, displayChatMessage, displayActionBarMessage)` | v2.5.2 | Add a stage to the player, choosing which alerts are shown. | `player`: player to add it to.<br>`stage`: stage to add.<br>`showTitle`: whether to show the title.<br>`displayChatMessage`: whether to display the chat message.<br>`displayActionBarMessage`: whether to display the action bar message. | - |
| `AStages.addStagesToPlayer(player, stages, showTitle, displayChatMessage, displayActionBarMessage)` | v2.5.2 | Same as above, for multiple stages at once. | `player`: player to add it to.<br>`stages`: stages (as a Set) to add.<br>`showTitle`, `displayChatMessage`, `displayActionBarMessage`: which alerts to show. | - |
| `AStages.removeStageFromPlayer(player, stage)` | v2.3.0 | Remove a stage from the player, showing every alert. | `player`: player to remove it from.<br>`stage`: stage to remove. | - |
| `AStages.removeStagesFromPlayer(player, stages)` | v2.3.0 | Remove multiple stages from the player at once, showing every alert. | `player`: player to remove it from.<br>`stages`: stages (as a Set) to remove. | - |
| `AStages.removeStageFromPlayer(player, stage, showTitle, displayChatMessage, displayActionBarMessage)` | v2.5.2 | Remove a stage from the player, choosing which alerts are shown. | `player`: player to remove it from.<br>`stage`: stage to remove.<br>`showTitle`, `displayChatMessage`, `displayActionBarMessage`: which alerts to show. | - |
| `AStages.removeStagesFromPlayer(player, stages, showTitle, displayChatMessage, displayActionBarMessage)` | v2.5.2 | Same as above, for multiple stages at once. | `player`: player to remove it from.<br>`stages`: stages (as a Set) to remove.<br>`showTitle`, `displayChatMessage`, `displayActionBarMessage`: which alerts to show. | - |
| `AStages.removeAllStagesFromPlayer(player)` | v1.0.0 | Remove all stages from the player, showing every alert. | `player`: player to remove it from. | - |
| `AStages.removeAllStagesFromPlayer(player, showTitle, displayChatMessage, displayActionBarMessage)` | v2.5.2 | Remove all stages from the player, choosing which alerts are shown. | `player`: player to remove it from.<br>`showTitle`, `displayChatMessage`, `displayActionBarMessage`: which alerts to show. | - |
| `AStages.playerHasStage(player, stage)` | v2.4.0 | Check if the player has a particular stage. | `player`: player to check.<br>`stage`: stage to check. | `Boolean` |
| `AStages.playerHasAtLeastOneStage(player, stages)` | v2.3.0 | Check if the player has at least one of the stages in the list. | `player`: player to check.<br>`stages`: stages (as a Set) to check. | `Boolean` |
| `AStages.playerHasAllStages(player, stages)` | v2.3.0 | Check if the player has all the stages in the list. | `player`: player to check.<br>`stages`: stages (as a Set) to check. | `Boolean` |
| `AStages.getStagesFromPlayer(player)` | v1.0.0 | Get all stages that the player unlocked. | `player`: player. | `Set<String>` |

## Methods for Server Scope (Server Side)
 
| Method | Introduced | Description | Parameters | Return Value |
|---|---|---|---|---|
| `AStages.addStageToServer(stage)` <br> ~~`AStages.addStageToServer(stage, server)`~~ | v2.3.0 <br> ~~v1.3.0~~ | Add a stage to the server, showing every alert. | `stage`: stage to add. | - |
| `AStages.addStagesToServer(stages)` | v2.3.0 | Add multiple stages to the server at once, showing every alert. | `stages`: stages (as a Set) to add. | - |
| `AStages.addStageToServer(stage, showTitle, displayChatMessage, displayActionBarMessage)` | v2.5.2 | Add a stage to the server, choosing which alerts are shown. | `stage`: stage to add.<br>`showTitle`, `displayChatMessage`, `displayActionBarMessage`: which alerts to show. | - |
| `AStages.addStagesToServer(stages, showTitle, displayChatMessage, displayActionBarMessage)` | v2.5.2 | Same as above, for multiple stages at once. | `stages`: stages (as a Set) to add.<br>`showTitle`, `displayChatMessage`, `displayActionBarMessage`: which alerts to show. | - |
| `AStages.removeStageFromServer(stage)` <br> ~~`AStages.removeStageFromServer(stage, server)`~~ | v2.3.0 <br> ~~v1.3.0~~ | Remove a stage from the server, showing every alert. | `stage`: stage to remove. | - |
| `AStages.removeStagesFromServer(stages)` | v2.3.0 | Remove multiple stages from the server at once, showing every alert. | `stages`: stages (as a Set) to remove. | - |
| `AStages.removeStageFromServer(stage, showTitle, displayChatMessage, displayActionBarMessage)` | v2.5.2 | Remove a stage from the server, choosing which alerts are shown. | `stage`: stage to remove.<br>`showTitle`, `displayChatMessage`, `displayActionBarMessage`: which alerts to show. | - |
| `AStages.removeStagesFromServer(stages, showTitle, displayChatMessage, displayActionBarMessage)` | v2.5.2 | Same as above, for multiple stages at once. | `stages`: stages (as a Set) to remove.<br>`showTitle`, `displayChatMessage`, `displayActionBarMessage`: which alerts to show. | - |
| `AStages.removeAllStagesFromServer()` <br> ~~`AStages.removeAllStagesFromServer(server)`~~ | v2.3.0 <br> ~~v1.3.0~~ | Remove all stages from the server, showing every alert. | - | - |
| `AStages.removeAllStagesFromServer(showTitle, displayChatMessage, displayActionBarMessage)` | v2.5.2 | Remove all stages from the server, choosing which alerts are shown. | `showTitle`, `displayChatMessage`, `displayActionBarMessage`: which alerts to show. | - |
| `AStages.serverHasStage(stage)` <br> ~~`AStages.serverHasStage(stage, server)`~~ | v2.3.0 <br> ~~v1.3.0~~ | Check if the server has a particular stage. | `stage`: stage to check. | `Boolean` |
| `AStages.serverHasAtLeastOneStage(stages)` <br> ~~`AStages.serverHasAtLeastOneStage(stages, server)`~~ | v2.3.0 <br> ~~v1.3.0~~ | Check if the server has at least one of the stages in the list. | `stages`: stages (as a Set) to check. | `Boolean` |
| `AStages.serverHasAllStages(stages)` <br> ~~`AStages.serverHasAllStages(stages, server)`~~ | v2.3.0 <br> ~~v1.3.0~~ | Check if the server has all the stages in the list. | `stages`: stages (as a Set) to check. | `Boolean` |
| `AStages.getStagesFromServer()` | v2.4.0 | Get all stages that the server unlocked. | - | `Set<String>` |
