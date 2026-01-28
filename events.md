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
- **ContextValues**:
   - `context-victim` returns a single entity
   - `context-attacker` returns a single entity
   - `context-damage-source` returns a single damageSource
   - `context-death-cause` returns a single damageCause
   - `context-death-info` returns a single damage
   - `context-lost-items` returns multiple itemstacks
## Script Loading
- **Description**:
  Triggered when a script is loaded.  
- **Patterns**:
   - `[on] [script] load[ing]`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-sender` returns a single commandSender
## Player Chat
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
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
## Player Join/Quit
- **Description**:
  Events triggered when a player joins or quits the server.  
- **Patterns**:
   - `[on] player connect`
   - `[on] player ready`
   - `[on] player quit`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-player` returns a single player
## Entity Remove
- **Description**:
  Called when an entity is removed from the world.  
- **Patterns**:
   - `[on] entity remove`
   - `[on] entity removed`
   - `[on] entity removal`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
## Living Entity Inventory Change
- **Description**:
  Called when an living entity's inventory changes.  
- **Patterns**:
   - `[on] living entity inventory change`
   - `[on] living entity inventory changed`
   - `[on] living entity inventory changes`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
## Add Player To World
- **Description**:
  Called when a player joins a world.  
- **Patterns**:
   - `[on] add player to world`
   - `[on] player added to world`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
## Player Mouse Button
- **Description**:
  Called when a player clicks on the mouse.  
- **Patterns**:
   - `[on] player mouse button`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
## Player Mouse Motion
- **Description**:
  Called when a player moves the mouse.  
- **Patterns**:
   - `[on] player mouse motion`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
## Player Setup Connect
- **Description**:
  Called when a player is connecting to the server.  
- **Patterns**:
   - `[on] player setup connect`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
## Player Setup Disconnect
- **Description**:
  Called when a player is disconnecting to the server.  
- **Patterns**:
   - `[on] player setup disconnect`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
## Drain Player From World
- **Description**:
  Really not sure...  
- **Patterns**:
   - `[on] drain player from world`
   - `[on] player drained from world`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
## Boot
- **Description**:
  Called when the server is starting up.  
- **Patterns**:
   - `[on] boot`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
## Shutdown
- **Description**:
  Called when the server is shutting down.  
- **Patterns**:
   - `[on] shutdown`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message` returns a single string
   - `context-sender` returns a single playerRef
   - `context-playerref` returns a single playerRef
   - `context-entity` returns a single entity
   - `context-world` returns a single world
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-player` returns a single player
   - `context-item` returns a single item
   - `context-target-entity` returns a single entity
   - `context-target-block` returns a single vector3i
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-name` returns a single string
   - `context-uuid` returns a single uuid
   - `context-reason` returns a single string
   - `context-world` returns a single world
- **ContextValues**:
   - `context-player` returns a single player
   - `context-sender` returns a single commandSender
   - `context-world` returns a single world
   - `context-command` returns a single string
## EvtAtTime
- **Patterns**:
   - `at %*time%`
## EvtPeriodical
- **Patterns**:
   - `every %*duration%`
## EvtWhen
- **Patterns**:
   - `when %=boolean%`
