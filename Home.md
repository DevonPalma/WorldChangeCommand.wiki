# Config

Basic Syntax
```
[worldname]:
    [WorldEventType]:
        [CommandSender]:
        - example command A
        - example command B
```


Enter a world name
- needs to be the exact world name being interacted with

Enter a World Event Type (onJoin or onLeave)
- When a player enters a world onJoin commands will be run
- When a player leaves a world onLeave commands will be run

Enter a Command sender (consolePre, player, consolePost)
- The commands are executed in the order of consolePre -> player -> consolePost
- consolePre and consolePost are run via the console
- player is ran as the player sending the command

Enter a list of commands
- Supports papi
- Do not include '/' in command


# Permissions

worldchangecommand.admin
- allows access to all commands provided by the plugin

# Commands

**/wcc reload**
- Reloads the config file

**/wcc debug**
- Turns on debug mode, if a world switch case isn't found in the config file,
  It will be logged to the console as a warning when debug mode is on
