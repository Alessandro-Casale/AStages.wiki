# Questions and Answers. (Directly by the Author! 😊)
Here there is a fantastic place where I answer different questions about particular (and common) situations about how handle restriction in the best way!

<details>
<summary>Why Block Placing not work?</summary>

### Block Placing for Item Restriction

Block placing for item restrictions has different behaviour. Let's think about all properties: placing in Minecraft is handled after a player right click so you must set also this property to true.

```js
AStages.addRestrictionForItem(...)
    .setCanItemBeRightClicked(true)
    .setCanBePlaced(true)
```
</details>