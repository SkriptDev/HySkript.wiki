### Section: Sub Command
- **Description**:
  Creates a sub command for a top level command or another sub command.  
- **Patterns**:
   - `sub command <.+>`
- **Since**: INSERT VERSION
### Section: Spawn NPC
- **Description**:
  Spawn an npc at a location.  
- **Patterns**:
   - `spawn [(a|an)] %npcrole% at %location%`
- **Examples**:  
```applescript
player command /sheep:
	trigger:
		set {_p} to player
		spawn a sheep at location of player:
			send "ooOOoo a sheep has joined you" to {_p}
```
- **Since**: INSERT VERSION
### Section: SecAsync
- **Patterns**:
   - `async[hronous[ly]]`
### Section: SecCase
- **Patterns**:
   - `(case|when) %*objects%`
   - `([by] default|otherwise)`
### Section: SecChance
- **Patterns**:
   - `chance of %number%[(1:%)]`
### Section: Condition
- **Description**:
  Executes code within its section if a condition is verified to be true.  
- **Patterns**:
   - `if %=boolean%`
   - `else if %=boolean%`
   - `else`
- **Since**: INSERT VERSION
### Section: SecFilter
- **Patterns**:
   - `filter %~objects%`
### Section: SecFlatMap
- **Patterns**:
   - `(flat map %~objects%|map %~objects% flat)`
### Section: Loop
- **Description**:
  Loops over all the values in a list or loop x number of times.  
- **Patterns**:
   - `loop %integer% times`
   - `loop %objects%`
- **Examples**:  
```applescript
loop 10 times:
	send "hello:%loop-number%" to all players
loop all players:
	add {_item} to inventory of loop-player
```
- **Since**: INSERT VERSION
### Section: SecMap
- **Patterns**:
   - `map %~objects%`
### Section: SecSwitch
- **Patterns**:
   - `(switch|given|match) %object%`
### Section: While Loop
- **Description**:
  This section will continue to execute/loop until the condition is no longer met.  
- **Patterns**:
   - `while %=boolean%`
- **Examples**:  
```applescript
while {_var} > 10:
	remove 1 from {_var}
	wait 1 minute
```
- **Since**: INSERT VERSION
