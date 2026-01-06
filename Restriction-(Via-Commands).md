# New Command-Based Restrictions System  

I'm excited to introduce a new **Command-Based Restrictions System** to the mod! 🎉  
0.6.0 update allows players and server administrators to set up restrictions directly through in-game commands, making the process more intuitive and accessible compared to script-based configurations.  

### Key Features:  
- **Ease of Use:** No need to write complex scripts; manage restrictions with simple commands.  
- **Flexibility:** Fine-tune item, mod, and dimension access directly in-game.
- **Real-Time Updates:** Changes take effect immediately, without restarting the server.

### Examples (>= 2.0.0):
```js
// I think commands are self-explanatory, don't they?

// In general, this is the command:
'/astages_simple restrict <id> <stage> <type> <arg1> <arg2> ...'

// In more specific cases are:
'/astages_simple restrict <id> <stage> astages:armor <item>'
'/astages_simple restrict <id> <stage> astages:dimension <dimension>'
'/astages_simple restrict <id> <stage> astages:gui <gui>'
'/astages_simple restrict <id> <stage> astages:item <item>'
'/astages_simple restrict <id> <stage> astages:mod <modId>'
'/astages_simple restrict <id> <stage> astages:mount <mob>'
'/astages_simple restrict <id> <stage> astages:ore <block>'
'/astages_simple restrict <id> <stage> astages:recipe <recipeId>'
'/astages_simple restrict <id> <stage> astages:structure <structure>'
'/astages_simple restrict <id> <stage> astages:tame <mob>'
```

```js
// From 2.0.0, type parameter is NOT mandatory if only one restriction is associated to that id.

'/astages_simple remove <id> [<type>]' // type is one of the types used above!
```

### Examples (< 2.0.0):
```js
// All information down below can be done only on versions equals or above 0.6.0
// I think commands are self-explanatory, don't they?

// In general, this is the command:
'/astages restrict <id> <stage> <type> <arg1> <arg2> ...'

// In more specific cases are:
'/astages restrict <id> <stage> armor <item>'
'/astages restrict <id> <stage> biome <biome>' @NotYetImplemented
'/astages restrict <id> <stage> dimension <dimension>'
'/astages restrict <id> <stage> gui <gui>'
'/astages restrict <id> <stage> item <item>'
'/astages restrict <id> <stage> mod <modId>'
'/astages restrict <id> <stage> mount <mob>'
'/astages restrict <id> <stage> ore <block>'
'/astages restrict <id> <stage> recipe <recipeId>'
'/astages restrict <id> <stage> structure <structure>'
'/astages restrict <id> <stage> tame <mob>'
```

```js
// To remove simple restrictions there is a brand new method introduced in AStages 1.3.0!

'/astages remove_restrict <id> <type>' // type is one of the types used above!
```