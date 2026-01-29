## Entity Remove
- **Description**:
  Called when an entity is removed from the world.  
- **Patterns**:
   - `[on] entity remove`
   - `[on] entity removed`
   - `[on] entity removal`
- **Since**: INSERT VERSION
- **Cancellable**: false
- **ContextValues**:
   - `context-entity` returns a single entity
   - `context-world` returns a single world
## Death Event
- **Description**:
  Called when an entity dies.  
  **Patterns**:  
  - `on death` = Death of all entities (players and NPCs).  
  - `on death of player` = Death of players only.  
  - `on death of npc` = Death of NPCs only.  
- **Patterns**:
   - `[on] death`
   - `[on] death of player`
   - `[on] death of npc`
- **Examples**:  
```applescript
on death of player:
	broadcast "Poor %context-victim%" has died!

on death of player:
	set {lost::%uuid of context-victim%} to context-lost-items
```
- **Since**: INSERT VERSION
- **Cancellable**: false
- **ContextValues**:
   - `context-victim` returns a single entity
   - `context-attacker` returns a single entity
   - `context-damage-source` returns a single damageSource
   - `context-death-cause` returns a single damageCause
   - `context-death-info` returns a single damage
   - `context-lost-items` returns multiple itemstacks
## Living Entity Inventory Change
- **Description**:
  Called when a living entity's inventory changes.  
- **Patterns**:
   - `[on] living entity inventory change`
   - `[on] living entity inventory changed`
   - `[on] living entity inventory change event`
- **Since**: INSERT VERSION
- **Cancellable**: false
- **ContextValues**:
   - `context-entity` returns a single entity
## Player Add To World
- **Description**:
  Called when a player joins a world.  
- **Patterns**:
   - `[on] player added to world`
   - `[on] add player to world`
- **Examples**:  
```applescript
on player added to world:
	send "Welcome to the world!" to context-player
```
- **Since**: INSERT VERSION
- **Cancellable**: false
## Player Chat
- **Description**:
  Event triggered when a player sends a message in chat.  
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
- **Cancellable**: true
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
## Player Drain From World
- **Description**:
  Really not sure...  
- **Patterns**:
   - `[on] drain player from world`
   - `[on] player drained from world`
   - `[on] player drain from world`
- **Since**: INSERT VERSION
- **Cancellable**: false
## Player Join/Quit
- **Description**:
  Events triggered when a player joins or quits the server.  
- **Patterns**:
   - `[on] player connect`
   - `[on] player ready`
   - `[on] player quit`
- **Since**: INSERT VERSION
- **Cancellable**: false
- **ContextValues**:
   - `context-player` returns a single player
## Player Mouse Button
- **Description**:
  Called when a player clicks on their mouse.  
- **Patterns**:
   - `[on] player mouse button`
   - `[on] player mouse click`
- **Since**: INSERT VERSION
- **Cancellable**: true
- **ContextValues**:
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
## Player Mouse Motion
- **Description**:
  Called when a player moves their mouse.  
- **Patterns**:
   - `[on] player mouse motion`
   - `[on] player mouse move`
- **Since**: INSERT VERSION
- **Cancellable**: true
- **ContextValues**:
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
## Player Setup Connect
- **Description**:
  Called when a player is connecting to the server.  
- **Patterns**:
   - `[on] player setup connect`
- **Since**: INSERT VERSION
- **Cancellable**: true
- **ContextValues**:
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
## Player Setup Disconnect
- **Description**:
  Called when a player is disconnecting from the server.  
- **Patterns**:
   - `[on] player setup disconnect`
- **Since**: INSERT VERSION
- **Cancellable**: false
- **ContextValues**:
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
## Server Boot
- **Description**:
  Called when the server is starting up.  
- **Patterns**:
   - `[on] boot`
   - `[on] server boot`
- **Since**: INSERT VERSION
- **Cancellable**: false
## Server Shutdown
- **Description**:
  Called when the server is shutting down.  
- **Patterns**:
   - `[on] shutdown`
   - `[on] server shutdown`
- **Since**: INSERT VERSION
- **Cancellable**: false
## Script Loading
- **Description**:
  Triggered when a script is loaded.  
- **Patterns**:
   - `[on] [script] load[ing]`
- **Since**: INSERT VERSION
- **Cancellable**: false
- **Cancellable**: false
- **ContextValues**:
   - `context-player` returns a single player
   - `context-sender` returns a single commandSender
   - `context-world` returns a single world
   - `context-command` returns a single string
## EvtAtTime
- **Patterns**:
   - `at %*time%`
- **Cancellable**: false
## EvtPeriodical
- **Patterns**:
   - `every %*duration%`
- **Cancellable**: false
## EvtWhen
- **Patterns**:
   - `when %=boolean%`
- **Cancellable**: false
- **Cancellable**: false
