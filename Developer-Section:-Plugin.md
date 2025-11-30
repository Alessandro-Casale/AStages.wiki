# AStages Developer Section: Plugin

[`AStagesPlugin`](https://github.com/Alessandro-Casale/AStages/blob/1.20.X/src/main/java/com/alessandro/astages/plugin/AStagesPlugin.java) is an interface used to extend the functionality of **AStages**. It allows plugin developers to:

- Register new managers for custom logic.  
- Modify existing restriction attributes.  
- Create new paths and folders for both internal use within AStages and for the plugin itself.  
- Handle restriction updates, including removing or resetting them when necessary during reloads.

This interface provides hooks for synchronizing data with clients, executing code before and after scripts are reloaded, and managing plugin-specific resources, while ensuring proper integration with the core AStages system.


## Methods

<details>
<summary>AStagesPlugin#reloadBeforeScripts: clear restriction caches.</summary>

### `AStagesPlugin#reloadBeforeScripts`

Called before JS scripts are reloaded. Useful for preparing or clearing data before scripts are processed, managers highly use this method. AStages will call this method when necessary, no additional logic is required unless you want custom reloading.

```java
public class YourPlugin implements AStagesPlugin {
    public static final CustomManager CUSTOM_INSTANCE = ...;

    @Override
    public void reloadBeforeScripts() {
        CUSTOM_INSTANCE.reloadBeforeScripts();
    }
}
```
</details>

<details>
<summary>AStagesPlugin#clientSynchronization: synchronize restrictions to client.</summary>

### `AStagesPlugin#clientSynchronization`

Called to synchronize plugin data with a player's client. This is useful when restrictions need to be updated on the client side, for example to hide item names in tooltips or above the hotbar. AStages will call this method when necessary, no additional logic is required unless you want custom synchronization.

```java
public class YourPlugin implements AStagesPlugin {
    public static final CustomManager CUSTOM_INSTANCE = ...;

    @Override
    public void clientSynchronization(@Nullable ServerPlayer player) {
        CUSTOM_INSTANCE.clientSynchronization(player);
    }
} 
```
</details>

<details>
<summary>AStagesPlugin#reloadAfterScripts: build caches and support client-side command autocompletion.</summary>

### `AStagesPlugin#reloadAfterScripts`

Called after JS scripts and restrictions have been reloaded.  
This method is commonly used to **build or rebuild caches** based on the restriction values previously added or modified.  
AStages automatically invokes this method when reload operations complete.

```java
public class YourPlugin implements AStagesPlugin {
    public static final CustomManager CUSTOM_INSTANCE = ...;

    @Override
    public void reloadAfterScripts() {
        CUSTOM_INSTANCE.reloadAfterScripts();
    }
}
```

### `AStagesPlugin#reloadAfterScripts(MinecraftServer server)`

This overload is called when the server instance is available.
AStages uses it specifically to **update networking-dependent features**, such as:
- Client-side **command autocompletion** for stage IDs
- Autocompletion for simple restriction IDs
- Any feature requiring server data to be sent to the client

The server is required because without a valid server reference the plugin cannot safely send packets—doing so would cause a networking error.

```java
public class YourPlugin implements AStagesPlugin {
    public static final CustomManager CUSTOM_INSTANCE = ...;

    @Override
    public void reloadAfterScripts(MinecraftServer server) {
        // Build server-dependent caches and send updated autocomplete data
        CUSTOM_INSTANCE.someSynchronization(server);
    }
}
```
</details>

<details>
<summary>AStagesPlugin#clearClientOnLogin: clear leftover client-side synchronized data.</summary>

### `AStagesPlugin#clearClientOnLogin`

Called when a player logs into a server.  
This method is used to **clear any client-side leftover data** from previous synchronizations, such as restriction states or attribute values that were cached while connected to a different server.  
Without cleaning these values, the client might display outdated or incorrect information after switching servers.

AStages will call this method automatically when needed; plugins only need to implement the cleanup logic.

```java
public class YourPlugin implements AStagesPlugin {
    @Override
    public void clearClientOnLogin() {
       // Some clearing operations
    }
}
```
</details>

<details>
<summary>AStagesPlugin#registerManagers: register custom managers for specific restriction types.</summary>

### `AStagesPlugin#registerManagers`

Called during plugin initialization to allow the mod to **register new managers** and associate them with their corresponding restriction types or handling logic.

Managers are responsible for processing, validating, updating, or caching restrictions of a specific category.  
Registering a manager here ensures that AStages recognizes it.

```java
public class YourPlugin implements AStagesPlugin {
    // This line is required because restriction types are registries
    // Remember to register it in your mod main class, under mod event bus
    public static final DeferredRegister<ARestrictionType> RESTRICTION_TYPES = ARestrictionType.setCurrentDeferredRegister(DeferredRegister.create(AStagesRegistries.Keys.RESTRICTION_TYPES, YourMod.MODID));
    public static final ARestrictionType YOUR_TYPE = ARestrictionType.create("your_type");
    public static final CustomManager CUSTOM_INSTANCE = ...;

    @Override
    public void registerManagers(ManagerContainer container) {
        container.register(YOUR_TYPE, CUSTOM_INSTANCE);
    }
}
```
</details>
