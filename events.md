## Entity Damage
- **Description**:
  Called when an entity takes damage.  
  **NOTE**: This event is cancellable but doesn't appear to work when trying to cancel.  
- **Patterns**:
   - `[on] entity damage`
   - `[on] entity damaged`
- **Examples**:  
```applescript
on entity damage:
	broadcast "Poor %context-victim%" was damaged by %context-damage-amount%
```
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-victim` returns a single [entity](https://github.com/SkriptDev/HySkript/wiki/types#entity)
   - `context-attacker` returns a single [entity](https://github.com/SkriptDev/HySkript/wiki/types#entity)
   - `context-damage-amount` returns a single [float](https://github.com/SkriptDev/HySkript/wiki/types#float)
   - `context-damage-source` returns a single [damageSource](https://github.com/SkriptDev/HySkript/wiki/types#damage-source)
   - `context-damage-cause` returns a single [damageCause](https://github.com/SkriptDev/HySkript/wiki/types#damage-cause)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Entity Death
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
	set {lost::%uuid of context-victim%} to context-lost-itemstacks
```
- **Since**: 1.0.0
- **Cancellable**: false
- **ContextValues**:
   - `context-victim` returns a single [entity](https://github.com/SkriptDev/HySkript/wiki/types#entity)
   - `context-attacker` returns a single [entity](https://github.com/SkriptDev/HySkript/wiki/types#entity)
   - `context-damage-source` returns a single [damageSource](https://github.com/SkriptDev/HySkript/wiki/types#damage-source)
   - `context-death-cause` returns a single [damageCause](https://github.com/SkriptDev/HySkript/wiki/types#damage-cause)
   - `context-death-info` returns a single [damage](https://github.com/SkriptDev/HySkript/wiki/types#damage)
   - `context-lost-items` returns multiple [items](https://github.com/SkriptDev/HySkript/wiki/types#item)
   - `context-lost-itemstacks` returns multiple [itemStacks](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)
   - `context-show-death-menu` returns a single [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
   - `context-death-message` returns a single [message](https://github.com/SkriptDev/HySkript/wiki/types#message)
   - `context-death-message-string` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Entity Interactively Pickup Item
- **Description**:
  Called when picking up an item after interacting, such as clicking `F` on a block.  
- **Patterns**:
   - `[on] entity interactively pickup item`
   - `[on] entity interactively picked up item`
   - `[on] player interactively pickup item`
   - `[on] player interactively picked up item`
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-entity` returns a single [entity](https://github.com/SkriptDev/HySkript/wiki/types#entity)
   - `context-item-stack` returns a single [itemStack](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Entity Remove
- **Description**:
  Called when an entity is removed from the world.  
- **Patterns**:
   - `[on] entity remove`
   - `[on] entity removed`
   - `[on] entity removal`
- **Since**: 1.0.0
- **Cancellable**: false
- **ContextValues**:
   - `context-entity` returns a single [entity](https://github.com/SkriptDev/HySkript/wiki/types#entity)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Living Entity Inventory Change
- **Description**:
  Called when a living entity's inventory changes.  
- **Patterns**:
   - `[on] living entity inventory change`
   - `[on] living entity inventory changed`
   - `[on] living entity inventory change event`
- **Since**: 1.0.0
- **Cancellable**: false
- **ContextValues**:
   - `context-entity` returns a single [entity](https://github.com/SkriptDev/HySkript/wiki/types#entity)
   - `context-item-container` returns a single [itemContainer](https://github.com/SkriptDev/HySkript/wiki/types#item-container)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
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
- **Since**: 1.0.0
- **Cancellable**: false
- **ContextValues**:
   - `context-should-broadcast` returns a single [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Player Block Break
- **Description**:
  Called when a player breaks a block.  
- **Patterns**:
   - `[on] player block break`
   - `[on] player break block`
   - `[on] player breaks block`
- **Examples**:  
```applescript
on player break block:
	if player doesn't have permission "le.breaky.break":
		cancel event
```
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-block` returns a single [block](https://github.com/SkriptDev/HySkript/wiki/types#block)
   - `context-blocktype` returns a single [blockType](https://github.com/SkriptDev/HySkript/wiki/types#blocktype)
   - `context-item-in-hand` returns a single [item](https://github.com/SkriptDev/HySkript/wiki/types#item)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
   - `context-blocktype` returns a single [blockType](https://github.com/SkriptDev/HySkript/wiki/types#blocktype)
   - `context-item-in-hand` returns a single [item](https://github.com/SkriptDev/HySkript/wiki/types#item)
   - `context-itemstack-in-hand` returns a single [itemStack](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Player Change GameMode
- **Description**:
  Called when a player's game-mode is changed.  
- **Pattern**: `[on] [player(s| )] game[(-| )]mode change[s]`
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-game[(-| )]mode` returns a single [gamemode](https://github.com/SkriptDev/HySkript/wiki/types#gamemode)
   - `context-game[(-| )]mode` returns a single [gamemode](https://github.com/SkriptDev/HySkript/wiki/types#gamemode)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Player Chat
- **Description**:
  Event triggered when a player sends a message in chat.  
  The message can be changed by setting `context-message`.  
  The message format can be changed by setting `context-message-format` (to a Message) or `context-format` (to a String).  
- **Pattern**: `[on] [player] chat`
- **Examples**:  
```applescript
on player chat:
	if name of context-sender = "bob":
		cancel event
		send "You said: %message% and we cancelled that!!!" to context-sender

on player chat:
	set {_message} to formatted message from "[<blue>MyServer<reset>] <red>%name of context-playerref%<reset>: %context-message%"
	set context-message-format to {_message}
```
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-message` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
   - `context-message-format` returns a single [message](https://github.com/SkriptDev/HySkript/wiki/types#message)
   - `context-format` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
   - `context-sender` returns a single [playerRef](https://github.com/SkriptDev/HySkript/wiki/types#player-ref)
   - `context-playerref` returns a single [playerRef](https://github.com/SkriptDev/HySkript/wiki/types#player-ref)
## Player Craft Recipe
> [!WARNING]
> **This is an experimental feature!**  
> These events don't seem to be called right now, server issues?!?!
- **Description**:
  Called when a player crafts a recipe.  
- **Patterns**:
   - `[on] player craft recipe`
   - `[on] pre player craft recipe`
   - `[on] post player craft recipe`
- **Examples**:  
```applescript
on player craft recipe:
	if context-recipe-id = "Salvage_Rock_Lime_Cobble":
		cancel event
```
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-quantity` returns a single [integer](https://github.com/SkriptDev/HySkript/wiki/types#integer)
   - `context-recipe` returns a single [craftingrecipe](https://github.com/SkriptDev/HySkript/wiki/types#crafting-recipe)
   - `context-recipe-id` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
## Block Damage
- **Description**:
  Called when a block is damaged by a player.  
- **Patterns**:
   - `[on] player damage block`
   - `[on] block damaged by player`
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-block` returns a single [block](https://github.com/SkriptDev/HySkript/wiki/types#block)
   - `context-blocktype` returns a single [blockType](https://github.com/SkriptDev/HySkript/wiki/types#blocktype)
   - `context-itemstack-in-hand` returns a single [itemStack](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)
   - `context-damage` returns a single [number](https://github.com/SkriptDev/HySkript/wiki/types#number)
   - `context-current-damage` returns a single [number](https://github.com/SkriptDev/HySkript/wiki/types#number)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Player Discover Zone
> [!WARNING]
> **This is an experimental feature!**  
> This event doesn't seem to be called right now, server issues?!?!
- **Description**:
  Called when a player discovers a zone.  
- **Pattern**: `[on] player discover zone`
- **Since**: 1.0.0
- **Cancellable**: false
- **ContextValues**:
   - `context-zone-name` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
   - `context-region-name` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Player Drain From World
- **Description**:
  Called when a world is unloaded and players are  moved out of it.  
- **Patterns**:
   - `[on] drain player from world`
   - `[on] player drained from world`
   - `[on] player drain from world`
- **Since**: 1.0.0
- **Cancellable**: false
## Player Drop Item
- **Description**:
  Called when a player drops an item.  
  This is called before the item is actually dropped but after the player tries to drop.  
  Cancelling this event will prevent the item from being dropped but the player will lose the item.  
- **Patterns**:
   - `[on] player drop item`
   - `[on] player dropped item`
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-throw-speed` returns a single [float](https://github.com/SkriptDev/HySkript/wiki/types#float)
   - `context-dropped-item` returns a single [item](https://github.com/SkriptDev/HySkript/wiki/types#item)
   - `context-dropped-itemstack` returns a single [itemStack](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Player Drop Item Request
- **Description**:
  Called when a player tries to drops an item.  
  This event is called before the drop happens.  
  Cancelling this event will prevent the item from being dropped and the player will keep the item.  
- **Patterns**:
   - `[on] player drop item request`
   - `[on] player request to drop item`
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-slot-id` returns a single [integer](https://github.com/SkriptDev/HySkript/wiki/types#integer)
   - `context-inventory-section-id` returns a single [integer](https://github.com/SkriptDev/HySkript/wiki/types#integer)
   - `context-item` returns a single [item](https://github.com/SkriptDev/HySkript/wiki/types#item)
   - `context-itemstack` returns a single [itemStack](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Player Join/Quit
- **Description**:
  Events triggered when a player joins or quits the server.  
- **Patterns**:
   - `[on] player connect`
   - `[on] player ready`
   - `[on] player quit`
- **Since**: 1.0.0
- **Cancellable**: false
- **ContextValues**:
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-playerref` returns a single [playerRef](https://github.com/SkriptDev/HySkript/wiki/types#player-ref)
   - `context-player-ref` returns a single [playerRef](https://github.com/SkriptDev/HySkript/wiki/types#player-ref)
## Player Mouse Button
- **Description**:
  Called when a player clicks on their mouse.  
  **NOTE**: This event appears to be broken internally and doesn't seem to call  
- **Patterns**:
   - `[on] player mouse button`
   - `[on] player mouse click`
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-item` returns a single [item](https://github.com/SkriptDev/HySkript/wiki/types#item)
   - `context-target-entity` returns a single [entity](https://github.com/SkriptDev/HySkript/wiki/types#entity)
   - `context-target-block` returns a single [vector3i](https://github.com/SkriptDev/HySkript/wiki/types#vector3i)
   - `context-screen-point` returns a single [vector2f](https://github.com/SkriptDev/HySkript/wiki/types#vector2f)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
## Player Mouse Motion
- **Description**:
  Called when a player moves their mouse.  
  **NOTE**: This event appears to be broken internally and doesn't seem to call  
- **Patterns**:
   - `[on] player mouse motion`
   - `[on] player mouse move`
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-item` returns a single [item](https://github.com/SkriptDev/HySkript/wiki/types#item)
   - `context-target-entity` returns a single [entity](https://github.com/SkriptDev/HySkript/wiki/types#entity)
   - `context-target-block` returns a single [vector3i](https://github.com/SkriptDev/HySkript/wiki/types#vector3i)
   - `context-screen-point` returns a single [vector2f](https://github.com/SkriptDev/HySkript/wiki/types#vector2f)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
## Player Place Block
- **Description**:
  Called when a player places a block.  
- **Patterns**:
   - `[on] player place block`
   - `[on] player places block`
   - `[on] player placed block`
- **Examples**:  
```applescript
on player place block:
	set {_past} to past context-blocktype
	set {_future} to context-blocktype
	broadcast "%context-player% placed %{_future}% over %{_past}%"
```
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-item-in-hand` returns a single [item](https://github.com/SkriptDev/HySkript/wiki/types#item)
   - `context-itemstack-in-hand` returns a single [itemStack](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)
   - `context-blocktype` returns a single [blockType](https://github.com/SkriptDev/HySkript/wiki/types#blocktype)
   - `context-blocktype` returns a single [blockType](https://github.com/SkriptDev/HySkript/wiki/types#blocktype)
   - `context-block` returns a single [block](https://github.com/SkriptDev/HySkript/wiki/types#block)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Player Setup Connect
- **Description**:
  Called when a player is connecting to the server.  
- **Pattern**: `[on] player setup connect`
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-name` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
   - `context-uuid` returns a single [uuid](https://github.com/SkriptDev/HySkript/wiki/types#uuid)
   - `context-reason` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
## Player Setup Disconnect
- **Description**:
  Called when a player is disconnecting from the server.  
- **Pattern**: `[on] player setup disconnect`
- **Since**: 1.0.0
- **Cancellable**: false
- **ContextValues**:
   - `context-name` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
   - `context-uuid` returns a single [uuid](https://github.com/SkriptDev/HySkript/wiki/types#uuid)
   - `context-reason` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
## Player Use Block
- **Description**:
  Called when a player uses a block.  
  Pre is cancellable, post is not.  
- **Patterns**:
   - `[on] player use block`
   - `[on] pre player use block`
   - `[on] before player uses block`
   - `[on] post player use block`
   - `[on] after player uses block`
- **Since**: 1.0.0
- **Cancellable**: true
- **ContextValues**:
   - `context-blocktype` returns a single [blockType](https://github.com/SkriptDev/HySkript/wiki/types#blocktype)
   - `context-blocktype` returns a single [blockType](https://github.com/SkriptDev/HySkript/wiki/types#blocktype)
   - `context-block` returns a single [block](https://github.com/SkriptDev/HySkript/wiki/types#block)
   - `context-block` returns a single [block](https://github.com/SkriptDev/HySkript/wiki/types#block)
   - `context-interaction-type` returns a single [interactiontype](https://github.com/SkriptDev/HySkript/wiki/types#interaction-type)
   - `context-interaction-type` returns a single [interactiontype](https://github.com/SkriptDev/HySkript/wiki/types#interaction-type)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
## Server Boot
- **Description**:
  Called when the server is starting up.  
- **Patterns**:
   - `[on] boot`
   - `[on] server boot`
- **Since**: 1.0.0
- **Cancellable**: false
## Server Shutdown
- **Description**:
  Called when the server is shutting down.  
- **Patterns**:
   - `[on] shutdown`
   - `[on] server shutdown`
- **Since**: 1.0.0
- **Cancellable**: false
## Script Loading
- **Description**:
  Triggered when a script is loaded.  
- **Pattern**: `[on] [script] load[ing]`
- **Since**: 1.0.0
- **Cancellable**: false
- **Cancellable**: false
- **ContextValues**:
   - `context-player` returns a single [player](https://github.com/SkriptDev/HySkript/wiki/types#player)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
   - `context-world` returns a single [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
   - `context-sender` returns a single [commandSender](https://github.com/SkriptDev/HySkript/wiki/types#command-sender)
   - `context-sender` returns a single [commandSender](https://github.com/SkriptDev/HySkript/wiki/types#command-sender)
   - `context-sender` returns a single [commandSender](https://github.com/SkriptDev/HySkript/wiki/types#command-sender)
   - `context-command` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
   - `context-command` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
   - `context-command` returns a single [string](https://github.com/SkriptDev/HySkript/wiki/types#string)
## EvtAtTime
- **Pattern**: `at %*time%`
- **Cancellable**: false
## Periodical
- **Description**:
  Triggered every interval of a certain duration.  
- **Pattern**: `every %*duration%`
- **Since**: 1.0.0
- **Cancellable**: false
## EvtWhen
- **Pattern**: `when %=boolean%`
- **Cancellable**: false
- **Cancellable**: false
