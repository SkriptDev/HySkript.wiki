## Sub Command
- **Description**:
  Creates a sub command for a top level command or another sub command.  
- **Pattern**: `sub command <.+>`
- **Since**: 1.0.0
## Drop Item
- **Description**:
  Drops the specified items.  
- **Patterns**:
   - `drop %item/itemStack% at %location%`
   - `drop %item/itemStack% at %location% with pickup delay %duration%`
   - `drop %item/itemStack% at %location% with velocity %vector3f%`
   - `drop %item/itemStack% at %location% with velocity %vector3f% [and] [with] pickup delay %duration%`
- **Examples**:  
```applescript
drop ingredient_poop at location of player
drop {_itemstack} at location of player with pickup delay 10 seconds
drop {_i} at location of player with velocity vector3f(0,1,0) and with pickup delay 5 seconds
```
- **Since**: 1.0.0
## Execute In World
- **Description**:
  Executes the code inside the section in the specified world.  
- **Pattern**: `execute in [world] %world%`
- **Examples**:  
```applescript
execute in world of player:
	kill player
```
- **Since**: 1.0.0
## Play Sound
> [!WARNING]
> **This is an experimental feature!**  
> This seems a bit messy/buggy and may change in the future.
- **Description**:
  Play a sound at a location or to players.  
  **Entries**:  
   - `to-players` = The players/playerRefs to send the sound to (must use either this or `location`).  
   - `location` = The location to play the sound at (must use either this or `to-players`).  
   - `volume` = The volume of the sound ([optional] default: 1.0).  
   - `pitch` = The pitch of the sound ([optional] default: 1.0).  
   - `3d` = Whether the sound should be 3D ([optional, `location` is required for this] default: false).  
   - `sound-category` = The category of the sound ([optional] default: ambient).  
- **Pattern**: `play sound %soundevent%`
- **Since**: 1.0.0
## Send Notification
- **Description**:
  Send a notification to players, worlds, or the universe.  
  **Entries**:  
  - `secondary-message`: Optional secondary message to display in the notification.  
  - `itemstack`: Optional itemstack to display in the notification.  
  - `icon`: Optional icon to display in the notification.  
  - `style`: Optional style to use for the notification.  
  **NOTE**: Regarding ItemStacks, if you send multiple notifications with the same ItemStack, the client will stack them and just keep adding quantity.  
- **Pattern**: `send notification %string/message% [to %players/playerRefs/worlds%]`
- **Examples**:  
```applescript
send notification "Hello Player!" to player:
	itemstack: itemstack of ingredient_stick
send notification "You better be careful!!!" to world of player:
	itemstack: itemstack of deco_fire
	style: danger
```
- **Since**: 1.0.0
## Spawn NPC
- **Description**:
  Spawn an npc at a location.  
- **Pattern**: `spawn [(a|an)] %npcrole% at %location%`
- **Examples**:  
```applescript
player command /sheep:
	trigger:
		set {_p} to player
		spawn a sheep at location of player:
			send "ooOOoo a sheep has joined you" to {_p}
```
- **Since**: 1.0.0
## SecAsync
- **Pattern**: `async[hronous[ly]]`
## Case
- **Description**:
  This section will only be executed if the expression matches the given expression.  
- **Patterns**:
   - `(case|when) %*objects%`
   - `([by] default|otherwise)`
- **Examples**:  
```applescript
on entity damage:
	switch npc type of context-victim:
		case sheep:
			send "Sheep was damage" to all players
		case cow:
			send "Cow was damaged" to all players
		default:
			send "Something else was damaged" to all players
```
- **Since**: 1.0.0
## Condition
- **Description**:
  Executes code within its section if a condition is verified to be true.  
- **Patterns**:
   - `if %=boolean%`
   - `else if %=boolean%`
   - `else`
- **Since**: 1.0.0
## SecFilter
- **Pattern**: `filter %~objects%`
## SecFlatMap
- **Pattern**: `(flat map %~objects%|map %~objects% flat)`
## Loop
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
- **Since**: 1.0.0
## SecMap
- **Pattern**: `map %~objects%`
## Switch
- **Description**:
  This section will run the code of the first matching case.  
- **Pattern**: `(switch|given|match) %object%`
- **Examples**:  
```applescript
on entity damage:
	switch npc type of context-victim:
		case sheep:
			send "Sheep was damage" to all players
		case cow:
			send "Cow was damaged" to all players
		default:
			send "Something else was damaged" to all players
```
- **Since**: 1.0.0
## While Loop
- **Description**:
  This section will continue to execute/loop until the condition is no longer met.  
- **Pattern**: `while %=boolean%`
- **Examples**:  
```applescript
while {_var} > 10:
	remove 1 from {_var}
	wait 1 minute
```
- **Since**: 1.0.0
