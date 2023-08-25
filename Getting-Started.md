## Command Creator

To make a command using **ReflectAPI** to your plugin, you have to make a package called `commands`, when you are done making it. Make a new class called `<commandname>Command` (replace the `<commandname>` with the command name you are going to make).

Then, copy the code below:

```Java
package me.yacinehamza111.reflectapi.commands; // replace the package with your package or else you will get an error.

import me.yacinehamza111.reflectapi.utils.CommandCreator;
import me.yacinehamza111.reflectapi.utils.CommandInfo;
import org.bukkit.entity.Player;

@CommandInfo(name = "test", requiresPlayer = true) // the name is for the command name (also, replace the 'test' command name with your command name), and the requiresPlayer just makes it so if the command requires a player to execute it, then keep it to true. Otherwise, make it false to make it so only the console can run the command.
public class TestCommand extends CommandCreator { // replace the TestCommand class to your class (don't rename your class to TestCommand since it's not necessary)

    @Override
    public void execute(Player player, String[] args) {
	player.sendMessage("Hello World!");
	// Replace the hello world message with the code you want to execute when you run the command.
    }
}

```

And that's it! You have made a command using the **ReflectAPI** API Plugin!