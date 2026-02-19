> [!IMPORTANT] 
> This page is a work in progress.  


Are you new to HySkript and don't know where to start?  
Well you've come to the right place.

# Setup:
## Creating a Script File:
Scripts are written in a text file with the file extension `.sk`.  
Scripts will go in the `mods/skript_HySkript/scripts/` directory.
Simply create a new text file in your scripts folder, rename it to include the sk extension, such as `test.sk`, and you're ready to start scripting.  
The scripts folder also supports scripts in sub directories.  
**Note**: Scripts/folders starting with `-` will be disabled. Ex: `-my_script.sk` will not load.

## Reloading Scripts:
Scripts can be reloaded during server runtime.  
Simply use the `/sk reload` command.  
You can reload all scripts: `/sk reload scripts`  
And you can reload a single script: `/sk reload my_script`


# Basic Structure:
A script is broken down into pieces, and the top level piece will always be a structure (such as a command or function) or an event.  
From here we can use effects (syntax that will do something), conditions (syntax that will check something) and expressions (syntax that can get/modify something).  
Check out the [**Commands Tutorial**](https://github.com/SkriptDev/HySkript/wiki/Tutorial-Commands) and [**Functions Tutorial**](https://github.com/SkriptDev/HySkript/wiki/Tutorial-Functions) for more detailed descriptions.

## Types:
Types represent different object types in HySkript, such as Number, Player, World.  

## Structures:
Structures are the top level part of a script.  
At this time the current structures we have are Events, Commands, Functions.  

## Events:
Events are a structure that is triggered by something in game, such as block breaking, death, damage, etc.  
When the event is triggered by the game, your code within this structure will be executed.

## Sections:

## Effects:
Effects are lines of code that will do/execute something.  
For example the change effect, it will allow you to modify something such as a variable or an expression.  

## Expressions:
Expressions are bits of code that will return something and often times will let you change something.  
For example, the held item expression `held item of player` will return the ItemStack the player is holding in their hand.  
This has a changer which allows you to change the item in their hand to another item.  

## Conditions:  
Conditions are essentially expressions that return a boolean value.  
They also sometimes have changers.  
The can be used in the condition section which allows you to execute code only if a specific requirement (condition) is met.