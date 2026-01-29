HySkript allows you to create custom commands for your Hytale Server.  
If you have ever used Skript before, this will be mostly familiar to you.

# Structure:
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

# Arguments:
You can add arguments to your commands to gather more input from the command executor.  
## Argument setup:
`[<name:type:"description">]`
- **Name**: This is the name of your argument that will show up in the Hytale command GUI [optional].
  - This is optional, if excluded the name will match the type.
  - This is also used to create a local variable from this argument to be used within your trigger.
  - If excluded the variable will be created from the name of the type. If you have more than 1 type you will get extra numbers:
    - `{_string}` and `{_string2}`
- **Type**: This is the type of argument, see [**Argument Types**](https://github.com/SkriptDev/HySkript/wiki/types#argument-type) (required).
- **Description**: This is the description used in the Hytale command GUI [optional].
- `[<>]` = Optional argument
- `<>` = Required argument

## Examples:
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

How it will look in game:    
<img width="425" height="323" alt="Screenshot 2026-01-29 at 8 36 07 AM" src="https://github.com/user-attachments/assets/50c38b4b-857c-4293-8bea-1ba717abe37f" />


# Sub Commands:
HySkript allows you to create sub commands.  
This acts like a command within a command, executing different triggers depending on what is typed in the command.  

## Structure:
`sub command /name (arguments)`  
This is basically the same as creating a command, except we replace the type with `sub`.   
The type will default to patching the parent command.  
For `(arguments)` see [**arguments**](https://github.com/SkriptDev/HySkript/wiki/Tutorial-Commands#arguments) above.

## Examples:
```AppleScript
player command /kill:
    sub command allplayers:
        trigger:
            kill all players
    trigger:
        kill player
```
Execution:  
`/kill` = Will kill the executing player.  
`/kill allplayers` = Will kill all players.  

How it will look in game:    
<img width="340" height="255" alt="Screenshot 2026-01-29 at 8 33 53 AM" src="https://github.com/user-attachments/assets/276a6bc7-c7dd-4267-bef0-a88b4426b4dd" />

# Examples:
A simple home command:  
```AppleScript
player command /home <name:string:"Name of home to teleport to">:
    sub command /set <name:string:"Name of home to teleport to">:
        description: "Set a home to your current location"
        permission: homes.command.home.set
        trigger:
            set {homes::%uuid of player%::%{_name}%} to location of player
            send "Your home '%{_name}%' has been set"
    description: "Teleport to a set home"
    permission: homes.command.home
    trigger:
        if {homes::%uuid of player%::%{_name}%} is set:
            teleport player to {homes::%uuid of player%::%{_name}%} 
        else:
            send "You don't have a home set for %{_name}%"
```

In game visual:  
<img width="570" height="428" alt="Screenshot 2026-01-29 at 8 45 13 AM" src="https://github.com/user-attachments/assets/a0949e73-354f-41f8-9921-074ecc5c9a7f" />
<img width="570" height="428" alt="Screenshot 2026-01-29 at 8 45 21 AM" src="https://github.com/user-attachments/assets/7997a99a-5f09-46fc-86c9-174b62094cd9" />
