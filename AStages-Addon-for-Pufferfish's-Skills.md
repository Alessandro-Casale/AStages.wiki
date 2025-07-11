# AStages Addon for Pufferfish's Skills

This addon allows you to **add or remove a stage** from a player as a reward within *Pufferfish's Skills*.

## How to Use

In your skill configuration file (`definitions.json` for 1.20.1), you can define a reward in the `rewards array`. After properties like `title`, `icon` and so on, you are be able to use our brand new reward type as follows:

> [!WARNING]
>`operation` is the field that defines if the stage will be added or removed. For readability is highly recommended to use either `add` or `remove` as parameters: the first one for adding a stage, the second one for removing; anyway, under the hood, the mod does NOT discriminant any other string and checks only the starting letter for remove: simplifying, if the `operation` starts with `r` is considered as `remove` operation, otherwise `add`.

> [!NOTE]
> For instance, as above, `r`, `remove`, `raspberry`, `red` and so on are considered as `remove`. (Because they start with `r`).
> While, `add`, `added`, `top`, `fantastic` and so on are considered as `add`. (Just because they DON'T start with `r`).

```js
{
    // Other reward types.

    "custom_id_reward": {
        "title": "Custom title",
        "icon": {
            // Custom icon definition.
        },
        "rewards": [
            // Other rewards...
            {
                "type": "astages:stage_reward", // New reward type.
                "data": {
                    "stage": "stage_to_add", // Stage that will be added. (Or removed).
                    "operation": "add"
                }
            }
        ]
    }
}
```