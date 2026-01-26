### Event: EvtLoad
- **Patterns**:
   - `[on] load[ing]`
- **ContextValues**:
   - `context-sender`
### Event: Player Chat
- **Description**:
  Event triggered when a player sends a message in chat.  
  This event can be cancelled.  
- **Patterns**:
   - `[on] [player] chat`
- **Examples**:  
```applescript
on player chat:
	if name of context-sender = "bob":
		cancel event
		send "You said: %message% and we cancelled that!!!" to context-sender
```
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-playerref`
   - `context-sender`
### Event: Player Join/Quit
- **Description**:
  Events triggered when a player joins or quits the server.  
- **Patterns**:
   - `[on] player connect`
   - `[on] player ready`
   - `[on] player quit`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-player`
### Event: Command
- **Description**:
  Create a command.  
  **Command Format**:  
  - `<global/player/world> command /command_name (args)`  
    
  **Argument Formats**:  
  - `<type>`  
  - `<name:type>`  
  - `<type:"description">`  
  - `<name:type:"description">`  
  - <> = Makes the argument required.  
  - [<>] = Makes the argument optional.  
  - Type = The type of argument to use (required).  
  - Name = The name of the argument, this will be used to create local variables (optional).  
  - Description = The description of the argument, this is show in the command GUI (optional).  
    
  **Entries**:  
  - `Description` = The description for your command that will show in the commands gui (optional).  
  - `Permission` = The permission required to execute the command (optional).  
  - `Aliases` = A list of aliases for the command (optional).  
- **Patterns**:
   - `[global] command <.+>`
   - `player command <.+>`
   - `world command <.+>`
- **Examples**:  
```applescript
command /kill:
	description: Kill all the players
	trigger:
		kill all players

command /home [<name:string:"Name of home">]:
	trigger:
		if {_name} is set:
			teleport player to {homes::%{_name}%}
		else:
			teleport player to {homes::default}

command /broadcast <message:string:"Message to broadcast">:
	trigger:
		broadcast {_message}

player command /clear:
	permission: my.script.command.clear
	description: Clear your inventory
	trigger:
		clear inventory of player
		send "Your inventory has been cleared" to player

world command /spawn:
	description: Will teleport all players to the world spawn
	trigger:
		teleport all players to spawn location of context-world
```
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-player`
   - `context-sender`
   - `context-world`
   - `context-command`
### Event: EvtAtTime
- **Patterns**:
   - `at %*time%`
### Event: EvtPeriodical
- **Patterns**:
   - `every %*duration%`
### Event: EvtScriptLoad
- **Patterns**:
   - `[on] script load[ing]`
- **ContextValues**:
   - `context-argument[s]`
### Event: EvtWhen
- **Patterns**:
   - `when %=boolean%`
### Event: StructFunction
