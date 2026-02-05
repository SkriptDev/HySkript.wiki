## EffBreakBlock
- **Description**:
  Breaks the specified blocks.  
  **Settings**:  
  I don't really know what this does yet, but from testing:  
  - `-1` = Breaks the block without particles and performs update of block above (ie: break if it can't be supported).  
  - `0-3` = Breaks the block with particles.  
  - `4+` = Breaks the block without particles.  
  - `256` = Breaks the block with particles and performs update of block above (default).  
  - Any other number doesn't do anything different than the few stated above.  
- **Pattern**: `break %blocks% [with settings %number%]`
- **Examples**:  
```applescript
break target block of player with settings 0
```
- **Since**: 1.0.0
## Drop Item
- **Description**:
  Drops the specified items.  
- **Patterns**:
   - `drop %items/itemStacks% at %location%`
   - `drop %items/itemStacks% at %location% with pickup delay %duration%`
   - `drop %items/itemStacks% at %location% with velocity %vector3f%`
   - `drop %items/itemStacks% at %location% with velocity %vector3f% [and] [with] pickup delay %duration%`
- **Examples**:  
```applescript
drop ingredient_poop at location of player
drop {_itemstack} at location of player with pickup delay 10 seconds
drop {_i} at location of player with velocity vector3f(0,1,0) and with pickup delay 5 seconds
```
- **Since**: 1.0.0
## Apply Entity Effect
- **Description**:
  Apply an entity effect to an entity for a given duration.  
  You have the option to extend or overwrite any current effect (Default will ignore).  
  You can also apply an infinite effect, which will last forever.  
- **Patterns**:
   - `apply [entity[ ]effect] %entityEffect% to %livingEntities% for %duration% [to (extend|overwrite)]`
   - `apply infinite [entity[ ]effect] %entityEffect% to %livingEntities%`
- **Examples**:  
```applescript
apply freeze to player for 1 minute
apply infinite entity effect freeze to all players
```
- **Since**: INSERT VERSION
## Kill Entity
- **Description**:
  Kills the specified entities with an optional damage cause.  
- **Patterns**:
   - `kill %entities%`
   - `kill %entities% with damage cause %damageCause%`
- **Examples**:  
```applescript
kill all players
kill all players with damage cause slashing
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
		spawn a sheep at location of player
```
- **Since**: 1.0.0
## Teleport
- **Description**:
  Teleport entities to a location.  
- **Pattern**: `teleport %entities% to %location%`
- **Examples**:  
```applescript
teleport all players to {_location}
teleport player to bed location of player
```
- **Since**: 1.0.0
## Broadcast
- **Description**:
  Broadcasts a message to all players in the server or in a specific world.  
- **Pattern**: `broadcast %strings% [(to|in) %worlds%]`
- **Examples**:  
```applescript
broadcast "HELLO EVERYONE!!!"
broadcast "Free Cheese At Spawn" in world named "default"
```
## Cancel Event
- **Description**:
  Cancels/uncancels the current event.  
- **Patterns**:
   - `cancel event`
   - `uncancel event`
- **Examples**:  
```applescript
on chat:
	cancel event
```
- **Since**: 1.0.0
## Delay
- **Description**:
  Delays the execution of the next statements for a specified duration.  
- **Patterns**:
   - `(wait|halt) [for] %duration%`
   - `(wait|halt) (until|while) %=boolean% [for %*duration%]`
- **Since**: 1.0.0
## Send Message
- **Description**:
  Sends a message to a command sender such as a player or the console.  
  See [Message Format](https://github.com/SkriptDev/HySkript/wiki/Tutorial-Message-Format) on the wikifor info about formatting messages.  
- **Pattern**: `send [message[s]] %objects% [to %-messageReceivers%]`
- **Examples**:  
```applescript
send "Welcome to the server" to player
```
- **Since**: 1.0.0
## Ban Player
- **Description**:
  Ban/unban the specified players with an optional reason, duration and by whom.  
  If the sender is not specified, the ban will be issued by the console.  
  If the duration is not specified, the ban will be permanent.  
- **Patterns**:
   - `ban %players/playerRefs/uuids%`
   - `ban %players/playerRefs/uuids% by %commandSender%`
   - `ban %players/playerRefs/uuids% for %duration%`
   - `ban %players/playerRefs/uuids% for %duration% by %commandSender%`
   - `ban %players/playerRefs/uuids% (for reason|due to|because) %string%`
   - `ban %players/playerRefs/uuids% (for reason|due to|because) %string% by %commandSender%`
   - `ban %players/playerRefs/uuids% for %duration% (for reason|due to|because) %string%`
   - `ban %players/playerRefs/uuids% for %duration% (for reason|due to|because) %string% by %commandSender%`
   - `unban %players/playerRefs/uuids%`
- **Examples**:  
```applescript
ban player
ban {_player} by player
ban player for 10 minutes
ban {_player} for 1 week by {_player}
ban player due to "You cheated!"
ban {_someUUID} due to "You cheated!" by player
ban {_p} for 1 hour due to "You cheated!"
ban {_p} for 10 minutes due to "Be nicer in chat" by player
unban player
unban {_uuid}
```
- **Since**: 1.0.0
## Kick Player
- **Description**:
  Kicks the specified players with an optional reason.  
- **Patterns**:
   - `kick %players/playerRefs%`
   - `kick %players/playerRefs% (for reason|due to|because) %string%`
- **Examples**:  
```applescript
kick all players due to "Cheating!"
kick player due to "Bad chat message!"
kick all players
```
- **Since**: 1.0.0
## Chunk Regenerate
- **Description**:
  Regenerates the specified chunks.  
- **Pattern**: `regenerate %chunks%`
- **Examples**:  
```applescript
regenerate chunk at player's location
```
- **Since**: 1.0.0
## EffAsync
- **Pattern**: `async[hronous[ly]] [(do|execute)] <.+>`
## Change
- **Description**:
  Changes the value of an expression.  
- **Patterns**:
   - `set %~objects% to %objects%`
   - `%~objects% = %objects%`
   - `add %objects% to %~objects%`
   - `give %objects% to %~objects%`
   - `%~objects% += %objects%`
   - `remove %objects% from %~objects%`
   - `%~objects% -= %objects%`
   - `remove (all|every) %objects% from %~objects%`
   - `(delete|clear) %~objects%`
   - `reset %~objects%`
- **Examples**:  
```applescript
set {_a} to 10
add 5 to {_a}
remove 3 from {_a}
delete {_a}
reset {_a}
```
- **Since**: 1.0.0
## Continue Loop
- **Description**:
  Skips the current looped value and continues to the next one in the list, if it exists.  
- **Pattern**: `continue [%*integer% loop[s]]`
- **Since**: 1.0.0
## Do If
- **Description**:
  Runs this effect if a given condition succeeds.  
- **Pattern**: `[(do|execute)] <.+?>[,] [only] if %=boolean%`
- **Since**: 1.0.0
## Escape
- **Description**:
  Skips the next given amount of lines and runs the code after.  
  Note that lines that have more indentation than this one are not considered in the amount.  
- **Pattern**: `escape %integer% [(level|line)[s]]`
- **Since**: 1.0.0
## Exit
- **Description**:
  Exits the entire trigger, preventing all upcoming statements to not get triggered. There's also a possibility to only exit certain sections. If more sections are exited than the total amount of nested sections, the trigger will stop. Note that stopping loops also stops while-loops.  
- **Patterns**:
   - `(exit|stop) [[the] trigger]`
   - `(exit|stop) [(a|the [current]|this)] (section|loop|condition[al])`
   - `(exit|stop) %*integer% (section|loop|condition[al])[s]`
   - `(exit|stop) (every|all [[of] the]) (section|loop|condition[al])[s]`
- **Since**: 1.0.0
## Inline Condition
- **Description**:
  Runs the next line of this section if a condition is met.  
- **Pattern**: `continue [only] if %=boolean%`
- **Since**: 1.0.0
## Return
- **Description**:
  Returns one or more values to a corresponding section, such as in a function.  
- **Pattern**: `return %objects%`
- **Since**: 1.0.0
## ExecExprListOperators
- **Patterns**:
   - `extract [the] (last|first|%integer%(st|nd|rd|th)) element out [of] %objects%`
   - `pop %objects%`
   - `(shift|poll) %objects%`
   - `splice %objects% (from %integer% to %integer%|starting (at|from) %integer%|up to %integer%) [[with] step %integer%]`
## ExecExprReplace
- **Patterns**:
   - `replace [(all|every|[the] first|[the] last)] [(regex [pattern[s]])] %strings% in %strings% with %string%`
   - `replace [(all|every|[the] first|[the] last)] [(regex [pattern[s]])] %strings% with %string% in %strings%`
