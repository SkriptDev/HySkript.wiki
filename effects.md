### Effect: Ban Player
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
- **Since**: INSERT VERSION
### Effect: Broadcast
- **Description**:
  Broadcasts a message to all players in the server or in a specific world.  
- **Patterns**:
   - `broadcast %strings% [(to|in) %worlds%]`
- **Examples**:  
```applescript
broadcast "HELLO EVERYONE!!!"
broadcast "Free Cheese At Spawn" in world named "default"
```
### Effect: Cancel Event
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
- **Since**: INSERT VERSION
### Effect: Kick Player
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
- **Since**: INSERT VERSION
### Effect: Kill Entity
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
- **Since**: INSERT VERSION
### Effect: Send Message
- **Description**:
  Sends a message to a command sender such as a player or the console.  
- **Patterns**:
   - `send [message[s]] %strings/messages% [to %-messageReceivers%]`
- **Examples**:  
```applescript
send "Welcome to the server" to player
```
- **Since**: INSERT VERSION
### Effect: Teleport
- **Description**:
  Teleport entities to a location.  
- **Patterns**:
   - `teleport %entities% to %location%`
- **Examples**:  
```applescript
teleport all players to {_location}
teleport player to bed location of player
```
- **Since**: INSERT VERSION
### Effect: EffAsync
- **Patterns**:
   - `async[hronous[ly]] [(do|execute)] <.+>`
### Effect: EffChange
- **Patterns**:
   - `set %~objects% to %objects%`
   - `%~objects% = %objects%`
   - `add %objects% to %~objects%`
   - `%~objects% += %objects%`
   - `remove %objects% from %~objects%`
   - `%~objects% -= %objects%`
   - `remove (all|every) %objects% from %~objects%`
   - `(delete|clear) %~objects%`
   - `reset %~objects%`
### Effect: EffContinue
- **Patterns**:
   - `continue [%*integer% loop[s]]`
### Effect: EffDoIf
- **Patterns**:
   - `[(do|execute)] <.+?>[,] [only] if %=boolean%`
### Effect: EffEscape
- **Patterns**:
   - `escape %integer% [(level|line)[s]]`
### Effect: EffExit
- **Patterns**:
   - `(exit|stop) [[the] trigger]`
   - `(exit|stop) [(a|the [current]|this)] (0:section|1:loop|2:condition[al])`
   - `(exit|stop) %*integer% (0:section|1:loop|2:condition[al])[s]`
   - `(exit|stop) (every|all [[of] the]) (0:section|1:loop|2:condition[al])[s]`
### Effect: EffInlineCondition
- **Patterns**:
   - `continue [only] if %=boolean%`
### Effect: EffReturn
- **Patterns**:
   - `return %objects%`
### Effect: EffWait
- **Patterns**:
   - `(wait|halt) [for] %duration%`
   - `(wait|halt) (0:until|1:while) %=boolean% [for %*duration%]`
### Effect: ExecExprListOperators
- **Patterns**:
   - `extract [the] (0:last|1:first|2:%integer%(st|nd|rd|th)) element out [of] %objects%`
   - `pop %objects%`
   - `(shift|poll) %objects%`
   - `splice %objects% (0:from %integer% to %integer%|1:starting (at|from) %integer%|2:up to %integer%) [[with] step %integer%]`
### Effect: ExecExprReplace
- **Patterns**:
   - `replace [(0:all|0:every|1:[the] first|2:[the] last)] [(regex:regex [pattern[s]])] %strings% in %strings% with %string%`
   - `replace [(0:all|0:every|1:[the] first|2:[the] last)] [(regex:regex [pattern[s]])] %strings% with %string% in %strings%`
### Effect: EffFunctionCall
- **Patterns**:
   - `<(^[a-zA-Z0-9_]*)\((.*)\)>`
