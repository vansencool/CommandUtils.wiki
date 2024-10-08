Welcome to the CommandUtils wiki!

Here you'll know on how to use CommandUtils!

To start off, go to your main class, and type "CommandAPI.set(this)"

# Example
```java
package com.example.myplugin;

import dev.vansen.commandutils.api.CommandAPI;
import org.bukkit.plugin.java.JavaPlugin;

public final class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        CommandAPI.set(this);
    }
}
```