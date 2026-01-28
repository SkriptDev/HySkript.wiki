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
   - `context-victim`
   - `context-death-cause`
   - `context-lost-items`
## Script Loading
- **Description**:
  Triggered when a script is loaded.  
- **Patterns**:
   - `[on] [script] load[ing]`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-sender`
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
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
## Player Join/Quit
- **Description**:
  Events triggered when a player joins or quits the server.  
- **Patterns**:
   - `[on] player connect`
   - `[on] player ready`
   - `[on] player quit`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-player`
## Entity Remove
- **Description**:
  Called when an entity is removed from the world.  
- **Patterns**:
   - `[on] entity remove`
   - `[on] entity removed`
   - `[on] entity removal`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
## Living Entity Inventory Change
- **Description**:
  Called when an living entity's inventory changes.  
- **Patterns**:
   - `[on] living entity inventory change`
   - `[on] living entity inventory changed`
   - `[on] living entity inventory changes`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
## Add Player To World
- **Description**:
  Called when a player joins a world.  
- **Patterns**:
   - `[on] add player to world`
   - `[on] player added to world`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
## Player Mouse Button
- **Description**:
  Called when a player clicks on the mouse.  
- **Patterns**:
   - `[on] player mouse button`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
## Player Mouse Motion
- **Description**:
  Called when a player moves the mouse.  
- **Patterns**:
   - `[on] player mouse motion`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
## Player Setup Connect
- **Description**:
  Called when a player is connecting to the server.  
- **Patterns**:
   - `[on] player setup connect`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
## Player Setup Disconnect
- **Description**:
  Called when a player is disconnecting to the server.  
- **Patterns**:
   - `[on] player setup disconnect`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
## Drain Player From World
- **Description**:
  Really not sure...  
- **Patterns**:
   - `[on] drain player from world`
   - `[on] player drained from world`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
## Boot
- **Description**:
  Called when the server is starting up.  
- **Patterns**:
   - `[on] boot`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
## Shutdown
- **Description**:
  Called when the server is shutting down.  
- **Patterns**:
   - `[on] shutdown`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-message`
   - `context-sender`
   - `context-playerref`
   - `context-entity`
   - `context-world`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-player`
   - `context-item`
   - `context-target-entity`
   - `context-target-block`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-name`
   - `context-uuid`
   - `context-reason`
   - `context-world`
- **ContextValues**:
   - `context-player`
   - `context-sender`
   - `context-world`
   - `context-command`
## EvtAtTime
- **Patterns**:
   - `at %*time%`
## EvtPeriodical
- **Patterns**:
   - `every %*duration%`
## EvtWhen
- **Patterns**:
   - `when %=boolean%`
