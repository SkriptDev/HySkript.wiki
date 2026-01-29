HySkript allows you to create custom commands for your Hytale Server.  
If you have ever used Skript before, this will be mostly familiar to you.

## Structure:
You can define commands along with a description, permission, trigger and sub commands.
```AppleScript
[type] command /name (arguments):
    description: "A description for your command"
    permission: some.perm.for.your.command
    trigger:
        do some stuff
```
Let's break that down:
- **Type**: You can leaves this blank (to make a global command) or use `global`, `player` or `world`.
- **Name**: This is the name of your command.
- **Arguments**: See [**arguments**](https://github.com/SkriptDev/HySkript/wiki/Tutorial-Commands#arguments) below.
- **Description**: This is the description that will show up in the Hytale command GUI.
- **Permission**: This is the permission a player is required to have to use this command.
- **Trigger**: This is the section of code that will run when your command is executed.

## Arguments:
You can add arguments to your commands to gather more input from the command executor.  
Argument setup:
`[<name:type:"description">]`
- **Name**: This is the name of your argument that will show up in the Hytale command GUI [optional].
  - This is optional, if excluded the name will match the type.
  - This is also used to create a local variable from this argument to be used within your trigger.
  - If excluded the variable will be created from the name of the type. If you have more than 1 type you will get extra numbers:
    - `{_string}` and `{_string2}`
- **Type**: This is the type of argument (required). (TODO wiki link for arg types)
- **Description**: This is the description used in the Hytale command GUI [optional].
- `[<>]` = Optional argument
- `<>` = Required argument

### Examples:
```AppleScript
player command /nickname <name:string:"New nickname to use">:
    trigger:
        set {nicknames::%uuid of context-player%} to {_name}
```
This would be typed in game as `/nickname MrBean`

```AppleScript
player command /nickname [<name:string:"New nickname to use">]:
    trigger:
        if {_name} is set:
            set {nicknames::%uuid of context-player%} to {_name}
        else:
            delete {nicknames::%uuid of context-player%}
```
Now having an optional arg, we have two options:  
`/nickname` = Will reset/remove the player's nickname   
`/nickname --name MrBean` = Will set the player's nickname to "MrBean"  