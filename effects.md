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
### Effect: EffAsk
- **Patterns**:
   - `(ask [for] [input]|input) %string%`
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
### Effect: EffPrint
- **Patterns**:
   - `print %strings% [to [the] console]`
### Effect: EffReturn
- **Patterns**:
   - `return %objects%`
### Effect: EffShutdown
- **Patterns**:
   - `shut[ ]down [[the] [current] session]`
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
