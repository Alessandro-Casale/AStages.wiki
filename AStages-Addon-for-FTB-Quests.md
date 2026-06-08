# AStages Addon for FTB Quests

This addon bridges *AStages* and *FTB Quests*, allowing you to grant or revoke stages as quest rewards for both individual players and the entire server.

## Reward Types

The mod introduces two new reward types to FTB Quests:

* **AStages Player Reward:** Adds or removes a stage exclusively for the player who claims the reward.
* **AStages Server Reward:** Adds or removes a stage globally at the server level.

![[Placeholder: Image showing the two types of rewards in the FTB selection list]]

---

## How to Use

Setting up these rewards is fully integrated into the FTB Quests in-game editor. 

### 1. Adding the Reward
When creating or editing a quest, add a new reward and select either the **AStages Player** or **AStages Server** reward type from the list.

### 2. Configuring the Stage
Once selected, our custom compact configuration menu will open automatically. Here you can easily define what the reward does:

![[Placeholder: Your compact menu screenshot (quests.png)]]

* **Stage Field:** click the text box and type the exact name of the stage you want to target.
* **Action Toggle:** click the action button to switch between **Add Stage** and **Remove Stage**.
* **Icon Match:** if a custom icon is set using correct method (via KubeJS), the icon will be shown near the stage name.

> [!TIP]
> Make sure the stage name matches your configuration exactly (case-sensitive) to prevent any issues when players claim the reward.

### 3. Editing Existing Rewards
If you need to change the properties of an already created reward later, you can right-click it and select **Edit**. This will open the classic FTB Quests property editor window where you can manually adjust the values.

![[Placeholder: Image with the classic FTB Quests menu for editing an existing reward]]