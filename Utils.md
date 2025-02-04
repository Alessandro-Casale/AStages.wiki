# Utils
The mod includes different essential methods for managing player stages. One method that allows adding a stage to a player, granting them access to specific features or content tied to that stage. Another method enables the removal of a stage, restricting access to any associated features or mechanics. Lastly, other methods check whether a player currently possesses a specific stage, providing a way to implement conditional gameplay logic based on progression.

---
## Methods
| **Method**                  | **Description**                                         | **Parameters**                          | **Returns**             |
|-----------------------------|---------------------------------------------------------|-----------------------------------------|-------------------------|
| `AStages.addStageToPlayer(stage, player)` | Add stage to the player. | `stage`: stage to add.<br>`player`: player to add it to. | Void |
| `AStages.removeStageFromPlayer(stage, player)` | Remove stage from the player. | `stage`: stage to remove.<br>`player`: player to remove it from. | Void |
| `AStages.removeAllStagesFromPlayer(player)` | Remove all stages from the player. | `player`: player to remove it from. | Void |
| `AStages.playerHasStage(stage, player)` | Check if player has a particular stage. | `stage`: stage to check.<br>`player`: player to check. | Boolean |
| `AStages.playerHasAtLeastOneStage(stages, player)` | Check if player has a at least one of the stage in the list. | `stages`: stages (as list) to check.<br>`player`: player to check. | Boolean |
| `AStages.playerHasAllStages(stages, player)` | Check if player has all stages in the list. | `stages`: stages (as list) to check.<br>`player`: player to check. | Boolean |
| `AStages.getStagesFromPlayer(player)` | Get all stages that player unlocked. | `player`: player. | List<String> |
---