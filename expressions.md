


## Active Entity Effect - Duration
- **Description**:
  Returns the duration of an ActiveEntityEffect.  
  You can get the initial duration or the remaining duration. Will default to remaining if not explicitly specified.  
- **Patterns**:
   - `%activeEntityEffects%'[s] [(remaining|initial)] effect duration`
   - `[the] [(remaining|initial)] effect duration of %activeEntityEffects%`
- **Examples**:  
```applescript
if remaining effect duration of {_effect} is less than 10 seconds:
```
- **Since**: INSERT VERSION
- **Return Type**: [durations](https://github.com/SkriptDev/HySkript/wiki/types#duration)

## Active Entity Effect - Entity Effect
- **Description**:
  Returns the EntityEffect of an ActiveEntityEffect.  
- **Patterns**:
   - `%activeEntityEffects%'[s] entity effect`
   - `[the] entity effect of %activeEntityEffects%`
- **Since**: INSERT VERSION
- **Return Type**: [entityEffects](https://github.com/SkriptDev/HySkript/wiki/types#entity-effect)

## Active Entity Effects
- **Description**:
  Returns all active effects of an entity.  
  You can also remove an EntityEffect from this list or clear all effects at once.  
- **Pattern**: `active entity effects of %livingEntities%`
- **Examples**:  
```applescript
set {_a::*} to active entity effects of player
remove freeze from active entity effects of player
clear active entity effects of all players
```
- **Since**: INSERT VERSION
- **Return Type**: [activeEntityEffects](https://github.com/SkriptDev/HySkript/wiki/types#active-entity-effect)

## Active Slot
- **Description**:
  Get/set the active slot of a living entity.  
  **Note**: This seems extremely borked on the server, so please use with caution.  
- **Patterns**:
   - `active hot[ ]bar slot of %livingEntities%`
   - `active (utility|off[ ]hand) slot of %livingEntities%`
   - `active tool slot of %livingEntities%`
- **Since**: 1.0.0
- **Return Type**: [numbers](https://github.com/SkriptDev/HySkript/wiki/types#number)

## All Players
- **Description**:
  Returns all players in the server or in a specific world.  
- **Pattern**: `all players [in %world%]`
- **Examples**:  
```applescript
broadcast "There are %size of all players% players online!"
loop all players in world of player:
loop all players:
kill all players
```
- **Return Type**: [players](https://github.com/SkriptDev/HySkript/wiki/types#player)

## Block At
- **Description**:
  Returns the block at a location.  
- **Pattern**: `block[s] at %locations%`
- **Examples**:  
```applescript
set {_block} to block at player's location
```
- **Since**: 1.0.0
- **Return Type**: [block](https://github.com/SkriptDev/HySkript/wiki/types#block)

## Block Fluid
- **Description**:
  Get the fluid at a location/block.  
- **Pattern**: `fluid (at|of) %locations/blocks%`
- **Examples**:  
```applescript
set {_fluid} to fluid at player's location
set fluid of block at player's location to slime_red
```
- **Since**: 1.0.0
- **Return Type**: [fluid](https://github.com/SkriptDev/HySkript/wiki/types#fluid)

## Block Fluid Level
- **Description**:
  Get.set the fluid level of a block.  
- **Pattern**: `[block] fluid level of %locations/blocks%`
- **Examples**:  
```applescript
set fluid level of block at player's location to 8
```
- **Since**: 1.0.0
- **Return Type**: [number](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Block Iterator
- **Description**:
  Get all blocks within (cuboid) or between (straight line) two locations.  
- **Patterns**:
   - `blocks within %location% and %location%`
   - `blocks between %location% and %location%`
- **Examples**:  
```applescript
loop blocks within {_loc1} and {_loc2}:
	set blocktype of loop-value to rock_stone
```
- **Since**: 1.0.0
- **Return Type**: [blocks](https://github.com/SkriptDev/HySkript/wiki/types#block)

## Block Sphere
- **Description**:
  Get all blocks within a sphere of a given radius around a location.  
- **Pattern**: `blocks in radius %number% (of|around) %location%`
- **Examples**:  
```applescript
set {_blocks::*} to blocks in radius 5 of player's location
loop blocks in radius 5 of player's location:
	set blocktype of loop-block to empty
```
- **Since**: 1.0.0
- **Return Type**: [blocks](https://github.com/SkriptDev/HySkript/wiki/types#block)

## Block Type at Location
- **Description**:
  Get/set the BlockType at a given location in a world.  
- **Patterns**:
   - `block[ ]type at %vector3i% in %world%`
   - `block[ ]type at %location%`
- **Examples**:  
```applescript
set {_block} to blocktype at location of player
set {_block} to blocktype at vector3i(1, 2, 3) in world of player
set blocktype at location of player to empty # This is how Hytale refers to air
if blocktype at vector3i(1,1,1) = rock_stone_brick:
```
- **Since**: 1.0.0
- **Return Type**: [blockType](https://github.com/SkriptDev/HySkript/wiki/types#blocktype)

## Block Type of Block
- **Description**:
  Get/set the BlockType of a block.  
  **Settings**:  
  I don't really know what this does yet, but from testing:  
  - `0` = Without block update, with particles).  
  - `4` = Without block update, without particles (default)  
  - `256` = With block update, with particles.  
- **Pattern**: `block[ ]type of %blocks% [with settings %number%]`
- **Examples**:  
```applescript
on player block break:
	if context-blocktype = ore_copper_stone:
		cancel event
		set blocktype of context-block to rock_Stone

set blocktype of {_block} to empty # This is how Hytale refers to air
```
- **Since**: 1.0.0
- **Return Type**: [blockTypes](https://github.com/SkriptDev/HySkript/wiki/types#blocktype)

## Cast
- **Description**:
  Casts an object to a specific type.  
- **Pattern**: `<.+> as %*type%`
- **Examples**:  
```applescript
set {_i} to ingredient_poop as Item
set {_bt} to ingredient_poop as BlockType
set {_f} to 1 as Float
```
- **Since**: 1.0.0
- **Return Type**: [object](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Chat Message
- **Description**:
  Returns the message sent in chat, can be changed.  
- **Pattern**: `chat message`
- **Examples**:  
```applescript
on chat:
	loop {badwords::*}:
		if chat message contains loop-value:
			replace loop-value with "****" in chat message
```
- **Since**: 1.0.0
- **Return Type**: [string](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Chunk At Location
- **Description**:
  Get the chunk at a location.  
- **Pattern**: `chunk[s] at %locations%`
- **Examples**:  
```applescript
set {_chunk} to chunk at player's location
regenerate chunk at player's location
```
- **Since**: 1.0.0
- **Return Type**: [chunk](https://github.com/SkriptDev/HySkript/wiki/types#chunk)

## Class Info
- **Description**:
  Returns the name of the class/type of the given object.  
- **Pattern**: `class[ ]info of %objects%`
- **Since**: 1.0.0
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Console
- **Description**:
  Returns the console (as a CommandSender).  
- **Pattern**: `console`
- **Examples**:  
```applescript
send "Hello Mr Console!" to console
```
- **Since**: 1.0.0
- **Return Type**: [commandSenders](https://github.com/SkriptDev/HySkript/wiki/types#command-sender)


## Distance Between Locations
- **Description**:
  Returns the distance between two locations.  
- **Pattern**: `distance between %location% and %location%`
- **Examples**:  
```applescript
set {_distance} to distance between player's location and location of target block
```
- **Since**: 1.0.0
- **Return Type**: [number](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Entities in Radius/Cuboid
- **Description**:
  Get all entities within a radius around a location or within a cuboid.  
  You can optionally include an NPCRole to filter the entities by type.  
- **Patterns**:
   - `[all] entities in radius %number% (around|of) %location%`
   - `[all] entities of type[s] %npcroles% in radius %number% (around|of) %location%`
   - `[all] entities within %location% and %location%`
   - `[all] entities of type[s] %npcroles% within %location% and %location%`
- **Examples**:  
```applescript
loop entities in radius 10 around player:
	if npctype of loop-entity is sheep:
		kill loop-entity
loop entities of type cow in radius 5 around {_loc}:
loop entities within {_loc1} and {_loc2}:
loop entities of type sheep within {_loc1} and {_loc2}
```
- **Since**: INSERT VERSION
- **Return Type**: [entities](https://github.com/SkriptDev/HySkript/wiki/types#entity)

## Entity Health
- **Description**:
  Get/set the health of an entity.  
  Also supports getting the min/max health, these cannot be changed.  
- **Patterns**:
   - `%livingEntities%'[s] [(min|max)] health`
   - `[the] [(min|max)] health of %livingEntities%`
- **Examples**:  
```applescript
set {_health} to health of player
set health of player to 20
if health of player is greater than 0:
```
- **Since**: 1.0.0
- **Return Type**: [numbers](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Entity Stat
- **Description**:
  Get/set the stats of an entity.  
- **Patterns**:
   - `%entityStatType% stat of %livingEntities%`
   - `%livingEntities%'[s] %entityStatType% stat`
- **Examples**:  
```applescript
set {_o} to oxygen stat of player
set health stat of all entities to 10
set ammo stat of player to 5
remove 3 from SignatureEnergy stat of player
reset immunity stat of all players
```
- **Since**: 1.0.0
- **Return Type**: [number](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Entity Velocity
- **Description**:
  Get/set/add to the velocity of an entity.  
- **Pattern**: `velocit(y|ies) of %entities%`
- **Examples**:  
```applescript
set velocity of player to vector3d(1, 2, 3)
add vector3d(1, 2, 3) to velocity of target entity of player
```
- **Since**: 1.0.0
- **Return Type**: [vector3ds](https://github.com/SkriptDev/HySkript/wiki/types#vector3d)

## GameMode of a player
- **Description**:
  Returns the game mode of a player.  
- **Patterns**:
   - `%players%'[s] game[(-| )]mode`
   - `[the] game[(-| )]mode of %players%`
- **Examples**:  
```applescript
set {_gm} to game-mode of context-player
```
- **Since**: INSERT VERSION
- **Return Type**: [gamemodes](https://github.com/SkriptDev/HySkript/wiki/types#gamemode)

## Held Item
- **Description**:
  Get/set the item in the hotbar, utility or tool slot of a living entity.  
  **Slots**:  
  - **Hotbar**: The item in your main hand.  
  - **Utility**: The off-hand slot, used for secondary items like shields or tools.When setting, if you don't actively have your utility slot in use, the first slot will be set and used.  
  - **Tool**: Not really sure what this is.  
- **Patterns**:
   - `(held|hot[ ]bar) item of %livingEntities%`
   - `(utility|off[ ]hand) item of %livingEntities%`
   - `tool [item] of %livingEntities%`
- **Examples**:  
```applescript
set held item of player to itemstack of ingredient_poop
set utility item of player to itemstack of furniture_crude_torch
```
- **Since**: 1.0.0
- **Return Type**: [itemStack](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)

## Inventory
- **Description**:
  Returns the inventory of a living entity.  
  An inventory can also be cleared.  
- **Pattern**: `inventory of %livingEntity%`
- **Examples**:  
```applescript
set {_inv} to inventory of player
clear inventory of player
```
- **Since**: 1.0.0
- **Return Type**: [inventories](https://github.com/SkriptDev/HySkript/wiki/types#inventory)

## Itemstack in Inventory Slot
- **Description**:
  Get/set/delete the itemstack in a slot of an Inventory or ItemContainer.  
  When using Inventory, this will combine all ItemContainers in the inventory and grab from there.  
- **Pattern**: `itemstack in slot %number% of %inventory/itemContainer%`
- **Examples**:  
```applescript
set {_item} to itemstack in slot 3 of inventory of player
delete itemstack in slot 3 of inventory of player
delete itemstack in slot 2 of hotbar item container of inventory of player
set itemstack in slot 1 of hotbar item container of inventory of player to itemstack of ingredient_poop
```
- **Since**: 1.0.0
- **Return Type**: [itemStack](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)

## Inventory Slots
- **Description**:
  Returns all slots in an Inventory or ItemContainer as numbers.  
- **Pattern**: `slots (of|in) %inventory/itemContainer%`
- **Examples**:  
```applescript
loop slots of inventory of player:
loop slots of hotbar item container of inventory of player:
```
- **Since**: 1.0.0
- **Return Type**: [numbers](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Item Container of Inventory
- **Description**:
  Returns different item containers of an inventory.  
- **Patterns**:
   - `storage item container of %inventory%`
   - `armor item container of %inventory%`
   - `hot[ ]bar item container of %inventory%`
   - `utility item container of %inventory%`
   - `tools item container of %inventory%`
   - `backpack item container of %inventory%`
   - `combined everything item container of %inventory%`
- **Since**: 1.0.0
- **Return Type**: [itemContainer](https://github.com/SkriptDev/HySkript/wiki/types#item-container)

## ItemStack
- **Description**:
  Create a new itemstack from an item.  
- **Pattern**: `[new] item[ ]stack of [%-number% of] %item%`
- **Examples**:  
```applescript
set {_stack} to itemstack of Food_Fish_Grilled
add itemstack of 3 of Food_Fish_Grilled to inventory of player
```
- **Since**: 1.0.0
- **Return Type**: [itemStacks](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)

## Item Type
- **Description**:
  Returns the item type of an ItemStack, BlockType or Block.  
  If the Block/BlockType doesn't have an associated item, it returns null.  
- **Patterns**:
   - `%itemStack/blockType/block%'[s] item[[ ]type]`
   - `[the] item[[ ]type] of %itemStack/blockType/block%`
- **Examples**:  
```applescript
set {_item} to itemtype of {_item}
set {_item} to itemtype of block at player's location
```
- **Since**: 1.0.0
- **Return Type**: [items](https://github.com/SkriptDev/HySkript/wiki/types#item)

## Itemstacks in Inventory/ItemContainer
- **Description**:
  Returns all itemstacks in an Inventory or ItemContainer.  
- **Pattern**: `itemstacks in %inventory/itemContainer%`
- **Examples**:  
```applescript
set {_items::*} to itemstacks in inventory of player
loop itemstacks in inventory of player:
```
- **Since**: 1.0.0
- **Return Type**: [itemStacks](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)

## Location Direction
- **Description**:
  Returns a location at the specified direction and location with an optional offset.  
  The parser is broken, and even thought 'of' is optional, you have to put it.  
- **Patterns**:
   - `location %direction% [of] %location%`
   - `location %number% [block[s]] %direction% [of] %location%`
- **Examples**:  
```applescript
set {_loc} to location above {_loc}
set {_loc} to location 3 north of location of player
set {_loc} to location 3 blocks below location of player
```
- **Since**: 1.0.0
- **Return Type**: [location](https://github.com/SkriptDev/HySkript/wiki/types#location)

## Location of Block/Entity
- **Description**:
  Returns the location of a block or entity.  
- **Patterns**:
   - `%blocks/entities%'[s] location`
   - `[the] location of %blocks/entities%`
- **Examples**:  
```applescript
set {_loc} to location of context-player
```
- **Since**: 1.0.0
- **Return Type**: [locations](https://github.com/SkriptDev/HySkript/wiki/types#location)

## Message
- **Description**:
  Create a new message from a string.  
  The translated option will use a translation key from the game's lang file instead of a raw string.  
  The formatted option will parse the string as a TinyMessage string.  
  See [Message Format](https://github.com/SkriptDev/HySkript/wiki/Tutorial-Message-Format) on the wikifor more info.  
- **Patterns**:
   - `[new] [raw] message [from] %string%`
   - `[new] translated message [from] %string%`
   - `[new] message translation [from] %string%`
   - `[new] formatted [message] [from] %string%`
- **Examples**:  
```applescript
on player ready:
	set {_message} to message from "Welcome to the server %context-player%"
	set message color of {_message} to "##0CB1F7"
	send {_message} to player
set {_message} to message translation from "server.chat.playerMessage"
on player ready:
	send formatted message from "<gradient:F5330C:27F5D6>WELCOME TO THE SERVER!!!" to player
```
- **Since**: 1.0.0
- **Return Type**: [message](https://github.com/SkriptDev/HySkript/wiki/types#message)

## Message Color
- **Description**:
  Get/set the color of a message.  
- **Patterns**:
   - `%messages%'[s] message color`
   - `[the] message color of %messages%`
- **Examples**:  
```applescript
set message color of {_msg} to ""
on player ready:
	set {_message} to message from "Welcome to the server %context-player%"
	set message color of {_message} to "##0CB1F7"
	send {_message} to player
```
- **Since**: 1.0.0
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Message Link
- **Description**:
  Get/set the link of a message.  
- **Patterns**:
   - `%message%'[s] message link`
   - `[the] message link of %message%`
- **Examples**:  
```applescript
on player ready:
	set {_message} to message from "Don't forget to check out our discord!"
	set message link of {_message} to "https://discord.com/my_link"
	send {_message} to player
```
- **Since**: 1.0.0
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Message Parameter
- **Description**:
  Get/set a parameters of a message.  
  These are used for filling in placeholders in translated message.  
- **Patterns**:
   - `[message] string param %string% of %message%`
   - `[message] bool[ean] param %string% of %message%`
   - `[message] double param %string% of %message%`
   - `[message] int param %string% of %message%`
   - `[message] long param %string% of %message%`
   - `[message] formatted [message] param %string% of %message%`
- **Examples**:  
```applescript
on player ready:
	set {_m} to translated message from "server.chat.playerMessage"
	set message string param "username" of {_m} to "SomeUserName"
	set message string param "message" of {_m} to "some message I guess"
	send {_m} to player
```
- **Since**: 1.0.0
- **Return Type**: [object](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Message Properties
- **Description**:
  Get/set different properties of a message.  
- **Patterns**:
   - `bold [message] property of %message%`
   - `italic [message] property of %message%`
   - `monospace [message] property of %message%`
   - `underlined [message] property of %message%`
   - `markup enabled [message] property of %message%`
- **Examples**:  
```applescript
set bold property of {_msg} to true
set monospace property of {_msg} to false
```
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)

## NPC Type of Entity
- **Description**:
  Returns the NPC type of an NPC entity.  
- **Patterns**:
   - `%entities%'[s] npc (type|role)`
   - `[the] npc (type|role) of %entities%`
- **Examples**:  
```applescript
set {_type} to npc type of target entity
if npc type of {_entity} = sheep:
```
- **Since**: 1.0.0
- **Return Type**: [npcroles](https://github.com/SkriptDev/HySkript/wiki/types#npc-role)

## Name of Object
- **Description**:
  Returns the name of an object.  
  Currently supports players, entities, and worlds.  
- **Patterns**:
   - `%object%'[s] name[s]`
   - `[the] name[s] of %object%`
- **Examples**:  
```applescript
set {_name} to name of player
set {_w} to name of world of player
```
- **Since**: 1.0.0
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Player Permission Groups
- **Description**:
  Returns the permission groups of a player.  
- **Pattern**: `permission group[s] of %players/playerRefs/uuids%`
- **Examples**:  
```applescript
set {_groups::*} to permission groups of player
add "some.group" to permission groups of player
remove "some.group" from permission groups of player
```
- **Since**: INSERT VERSION
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Player Permissions
- **Description**:
  Get/add/remove all permissions of a Player, PlayerRef, UUID or String (a group).  
- **Patterns**:
   - `[all] permissions of %players/playerRefs/uuids%`
   - `[all] permissions of group[s] %strings%`
- **Examples**:  
```applescript
loop all permissions of player:
remove "some.perm" from permissions of player
add "some.perm" to permissions of player
add "some.perm" to permssions of group "some.group"
```
- **Since**: INSERT VERSION
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Player Respawn Locations
- **Description**:
  Get the respawn locations of a player.  
  If world is not specified, locations in all worlds are returned.  
- **Patterns**:
   - `[player] respawn locations of %player%`
   - `[player] respawn locations of %player% in %worlds%`
- **Examples**:  
```applescript
set {_locs::*} to respawn locations of player
set {_locs::*} to respawn locations of player in world of player
teleport player to random element out of respawn locations of player in world of player
```
- **Since**: 1.0.0
- **Return Type**: [locations](https://github.com/SkriptDev/HySkript/wiki/types#location)

## Resolve Relative Position
- **Description**:
  Resolves a relative position to a location.  
- **Pattern**: `resolve %relativePosition/relativeBlockPosition% for %location%`
- **Examples**:  
```applescript
player command /LeTP <relative:relative_position:"Location to TP to">:
	trigger:
		set {_loc} to resolve {_relative} for location of player
		teleport player to {_loc}
# Typing '/letp ~ ~10 ~' would teleport you 10 blocks above your location
```
- **Since**: INSERT VERSION
- **Return Type**: [location](https://github.com/SkriptDev/HySkript/wiki/types#location)

## Target Block of Player
- **Description**:
  Returns the block the player is looking at.  
- **Pattern**: `target block of %player%`
- **Examples**:  
```applescript
set {_block} to target block of player
```
- **Since**: 1.0.0
- **Return Type**: [block](https://github.com/SkriptDev/HySkript/wiki/types#block)

## Target Entity of Entity
- **Description**:
  Returns the target entity of the given entity.  
- **Pattern**: `target entity of %entity%`
- **Examples**:  
```applescript
set {_target} to target entity of player
```
- **Since**: 1.0.0
- **Return Type**: [entity](https://github.com/SkriptDev/HySkript/wiki/types#entity)

## UUID of Object
- **Description**:
  Get the UUID of a player, player ref, entity, or world.  
- **Patterns**:
   - `%objects%'[s] uuid`
   - `[the] uuid of %objects%`
- **Examples**:  
```applescript
set {_uuid} to uuid of {_player}
```
- **Since**: 1.0.0
- **Return Type**: [uuids](https://github.com/SkriptDev/HySkript/wiki/types#uuid)

## UUID - Random
- **Description**:
  Generates a random UUID.  
- **Pattern**: `random uuid`
- **Examples**:  
```applescript
set {_uuid} to random uuid
```
- **Since**: 1.0.0
- **Return Type**: [uuids](https://github.com/SkriptDev/HySkript/wiki/types#uuid)

## Vector3d
- **Description**:
  Represents a vector in 3D space using doubles.  
  Often used for the position of entities in a world.  
- **Patterns**:
   - `Vector3d from %number%, %number%(, and) %number%`
   - `Vector3d(%number%,[ ]%number%,[ ]%number%)`
- **Examples**:  
```applescript
set {_pos} to Vector3d from 1.1, 2, 3.3
set {_pos} to Vector3d(1.1, 2.5, 3)
```
- **Since**: 1.0.0
- **Return Type**: [vector3d](https://github.com/SkriptDev/HySkript/wiki/types#vector3d)

## Vector3f
- **Description**:
  Represents a vector in 3D space using floats.  
  Often used for the rotation of entities in a world.  
- **Patterns**:
   - `vector3f from %number%, %number%(, and) %number%`
   - `vector3f(%number%,[ ]%number%,[ ]%number%)`
- **Examples**:  
```applescript
set {_pos} to vector3f from 1.1, 2, 3.3
set {_pos} to vector3f(1.1, 2.5, 3)
```
- **Since**: 1.0.0
- **Return Type**: [vector3f](https://github.com/SkriptDev/HySkript/wiki/types#vector3f)

## Vector3i
- **Description**:
  Represents a vector in 3D space using integers.  
  Often used for the position of blocks in a world.  
- **Patterns**:
   - `vector3i from %number%, %number%(, and) %number%`
   - `vector3i(%number%,[ ]%number%,[ ]%number%)`
- **Examples**:  
```applescript
set {_pos} to vector3i from 1, 2, 3
set {_pos} to vector3i(1, 2, 3)
```
- **Since**: 1.0.0
- **Return Type**: [vector3i](https://github.com/SkriptDev/HySkript/wiki/types#vector3i)

## World
- **Description**:
  Get a world by name or UUID.  
- **Pattern**: `world [(named|with uuid|from)] %string/uuid%`
- **Examples**:  
```applescript
set {_world} to world "default"
```
- **Since**: 1.0.0
- **Return Type**: [worlds](https://github.com/SkriptDev/HySkript/wiki/types#world)

## World of
- **Description**:
  Get the world of a location/entity.  
  The world of a location can also be set.  
- **Pattern**: `world of %location/entity%`
- **Examples**:  
```applescript
set {_world} to world of {_location}
set world of {_loc} to world of player
```
- **Since**: 1.0.0
- **Return Type**: [world](https://github.com/SkriptDev/HySkript/wiki/types#world)

## World Spawn Location
- **Description**:
  Get/set the spawn location of a world.  
  When setting you can use a location, vector3i, vector3d, or a vector3f.  
- **Patterns**:
   - `%worlds%'[s] world spawn [location]`
   - `[the] world spawn [location] of %worlds%`
- **Examples**:  
```applescript
teleport all players to world spawn of world of player
set world spawn of world of player to location of player
```
- **Since**: 1.0.0
- **Return Type**: [locations](https://github.com/SkriptDev/HySkript/wiki/types#location)













## Amount
- **Description**:
  Returns the amount of elements in a given list.  
- **Patterns**:
   - `%~objects%'[s] [(recursive)] (amount|number|size)`
   - `[the] [(recursive)] (amount|number|size) of %~objects%`
- **Examples**:  
```applescript
set {_size} to size of {_var::*}
if size of all players > 10:
```
- **Since**: 1.0.0
- **Return Type**: [numbers](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Arithmetic Operators
- **Description**:
  Performs arithmetic operations on two numbers.  
- **Patterns**:
   - `%number%[ ]+[ ]%number%`
   - `%number%[ ]-[ ]%number%`
   - `%number%[ ]*[ ]%number%`
   - `%number%[ ]/[ ]%number%`
   - `%number%[ ]^[ ]%number%`
- **Since**: 1.0.0
- **Return Type**: [number](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Boolean Operators
- **Description**:
  Performs boolean operations on booleans.  
- **Patterns**:
   - `not %=boolean%`
   - `%=boolean% (or|||) %=boolean%`
   - `%=boolean% (and|&&) %=boolean%`
- **Examples**:  
```applescript
if {_boolean} and {_boolean2}:
if {_boolean} or {_boolean2}:
if not {_boolean}:
```
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)

## Color from Hex
- **Description**:
  Creates a color from its hexadecimal value.  
- **Pattern**: `[the] color (from|of) [the] hex[adecimal] [value] %string%`
- **Since**: 1.0.0
- **Return Type**: [color](https://github.com/SkriptDev/HySkript/wiki/types#color)

## Color from RGB
- **Description**:
  Creates a color from its RGB values.  
- **Pattern**: `[the] color (from|of) [the] rgb[a] [value] %integers%`
- **Since**: 1.0.0
- **Return Type**: [color](https://github.com/SkriptDev/HySkript/wiki/types#color)

## Color Value
- **Description**:
  The value of a certain color component.  
- **Patterns**:
   - `%colors%'[s] (hex[adecimal]|red|green|blue|alpha) value`
   - `[the] (hex[adecimal]|red|green|blue|alpha) value of %colors%`
- **Since**: 1.0.0
- **Return Type**: [objects](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Date Ago/Later
- **Description**:
  Returns the date that is a certain duration ago or in the future.  
- **Patterns**:
   - `%duration% (ago|in the past|before [the] [date] %date%)`
   - `%duration% (later|in the future|(from|after) [the] [date] %date%)`
- **Since**: 1.0.0
- **Return Type**: [date](https://github.com/SkriptDev/HySkript/wiki/types#date)

## Formatted Date
- **Description**:
  Formats a date as a string using the given format.  
  See [SimpleDateFormat](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/SimpleDateFormat.html) for available patterns.  
- **Pattern**: `[date] %date% formatted as %string%`
- **Examples**:  
```applescript
set {_time} to now formatted as "hh:mm:ss"
```
- **Since**: 1.0.0
- **Return Type**: [string](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Date from Unix
- **Description**:
  Returns the date corresponding to a given timestamp.  
- **Pattern**: `[the] date (from|of) [the] [(1:unix)] timestamp %integer%`
- **Since**: 1.0.0
- **Return Type**: [date](https://github.com/SkriptDev/HySkript/wiki/types#date)

## Date Information
- **Description**:
  Gets information about a certain date.  
- **Patterns**:
   - `[the] (year[s]|month[s]|day[s] (of|in) year|day[s] (of|in) month|day[s] (of|in) week|hour[s]|minute[s]|second[s]|milli[second][s]) (of|in) %date/time%`
   - `[the] (era|month|(weekday|day [(of|in) week])) [name] (of|in) [date] %date%`
- **Since**: 1.0.0
- **Return Type**: [object](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Current Date
- **Description**:
  The current date, the one from yesterday or the one from tomorrow.  
- **Pattern**: `(0:yesterday|1:now|2:tomorrow)`
- **Since**: 1.0.0
- **Return Type**: [date](https://github.com/SkriptDev/HySkript/wiki/types#date)

## Timestamp of Date
- **Description**:
  The timestamp of a date in milliseconds.  
  The unix timestamp of a date in seconds.  
- **Patterns**:
   - `[date] %date%'[s] [(unix)] timestamp`
   - `[the] [(unix)] timestamp of [date] %date%`
- **Since**: 1.0.0
- **Return Type**: [numbers](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Today At
- **Description**:
  Returns the date of today at a given time. If no time is specified, it will return the date of today at midnight.  
- **Pattern**: `today [at %time%]`
- **Since**: 1.0.0
- **Return Type**: [date](https://github.com/SkriptDev/HySkript/wiki/types#date)

## Difference
- **Description**:
  Returns the difference between two values.  
- **Pattern**: `[the] difference (between|of) %object% and %object%`
- **Since**: 1.0.0
- **Return Type**: [object](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Duration Since/Until
- **Description**:
  Gets the duration between the given date and the current date.  
- **Patterns**:
   - `[the] (duration|time) [passed] since [date] %date%`
   - `[the] (duration|time) (until|till) [date] %date%`
- **Since**: 1.0.0
- **Return Type**: [duration](https://github.com/SkriptDev/HySkript/wiki/types#duration)

## Element
- **Description**:
  Gets a certain element or multiple elements out of a list of objects.  
- **Patterns**:
   - `([the] first|[the] last|[a] random|[the] %integer%(st|nd|rd|th)) element [out] of %objects%`
   - `[the] (first|last) %integer% elements [out] of %objects%`
   - `%integer% random elements [out] of %objects%`
   - `%objects%[%integer%]`
- **Since**: 1.0.0
- **Return Type**: [object](https://github.com/SkriptDev/HySkript/wiki/types#object)


## Length
- **Description**:
  The length of a string.  
- **Patterns**:
   - `%string%'[s] length`
   - `[the] length of %string%`
- **Since**: 1.0.0
- **Return Type**: [numbers](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Loop Value/Index
- **Description**:
  The currently looped value or index.  
  Index will always be represented as a string.  
- **Pattern**: `[the] loop-<.+>`
- **Examples**:  
```applescript
loop all players:
	send "hi" to loop-player

loop {_var::*}
	if loop-index = "bob":
		add loop-value to inventory of player
```
- **Since**: 1.0.0
- **Return Type**: [object](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Mutable List
- **Description**:
  Reverses, shuffles or sorts a list.  
- **Patterns**:
   - `reverse[d] %objects%`
   - `shuffle[d] %objects%`
   - `sort[ed] %objects%`
- **Since**: 1.0.0
- **Return Type**: [objects](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Parse As
- **Description**:
  Parses a string as a given type.  
- **Pattern**: `%string% parsed as %*type% [(using format|formatted as) %string%]`
- **Since**: 1.0.0
- **Return Type**: [object](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Random Number
- **Description**:
  Generates a random number between two numbers.  
- **Patterns**:
   - `[a] random integer (from|between) %integer% (to|and) %integer%`
   - `[a] random number (from|between) %number% (to|and) %number%`
- **Examples**:  
```applescript
set {_random} to random integer between 10 and 20
set {_random} to random number between 10.5 and 20.5
```
- **Since**: 1.0.0
- **Return Type**: [number](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Range
- **Description**:
  Returns a range of values between two endpoints.  
- **Pattern**: `[the] range from %object% to %object%`
- **Since**: 1.0.0
- **Return Type**: [objects](https://github.com/SkriptDev/HySkript/wiki/types#object)

## ExprSingleParameter
- **Pattern**: `[the] (input|parameter)`
- **Return Type**: [object](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Cased String
- **Description**:
  Converts a string to a different case format.  
- **Patterns**:
   - `%strings% in (upper|lower)[ ]case`
   - `(upper|lower)[ ]case %strings%`
   - `capitali(s|z)e[d] %strings%`
   - `%strings% in [(lenient|strict) ](proper|title)[ ]case`
   - `[(lenient|strict) ](proper|title)[ ]case %strings%`
   - `%strings% in [(lenient|strict) ]camel[ ]case`
   - `[(lenient|strict) ]camel[ ]case %strings%`
   - `%strings% in [(lenient|strict) ]pascal[ ]case`
   - `[(lenient|strict) ]pascal[ ]case %strings%`
   - `%strings% in [(upper|lower|capital|screaming)[ ]]snake[ ]case`
   - `[(upper|lower|capital|screaming)[ ]]snake[ ]case %strings%`
   - `%strings% in [(upper|lower|capital)[ ]]kebab[ ]case`
   - `[(upper|lower|capital)[ ]]kebab[ ]case %strings%`
   - `(reverse[d]|mirror[ed]) %string%`
- **Since**: 1.0.0
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Character At
- **Description**:
  Returns the character(s) at a given position(s) in a string.  
- **Pattern**: `[the] char[acter][s] at [(ind(ex[es]|ices)|pos[ition][s])] %integers% (of|in) %string%`
- **Since**: 1.0.0
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Characters
- **Description**:
  Gets all uppercase, lowercase, digit, special or whitespace characters in a string.  
- **Patterns**:
   - `[all [[of] the]] upper[ ]case char[acter]s in %strings%`
   - `[all [[of] the]] lower[ ]case char[acter]s in %strings%`
   - `[all [[of] the]] digit char[acter]s in %strings%`
   - `[all [[of] the]] special char[acter]s in %strings%`
   - `[all [[of] the]] [white[ ]]space char[acter]s in %strings%`
- **Since**: 1.0.0
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Occurrence
- **Description**:
  Returns the index of the first or last occurrence of a given string in a string.  
- **Pattern**: `[the] (0:first|1:last) occurrence of %string% in %string%`
- **Since**: 1.0.0
- **Return Type**: [number](https://github.com/SkriptDev/HySkript/wiki/types#number)

## Join/Split
- **Description**:
  Joins multiple strings together using a delimiter, splits a given string using a delimiter, or splits that string in multiple string of a certain length.  
- **Patterns**:
   - `(concat[enate]|join) %strings% [(with|using|by) [[the] delimiter] %string%]`
   - `(split %string%|%string% split) (at|using|by) [[the] (delimiter|regex [pattern])] %string%`
   - `(split %string%|%string% split) (using|every) %integer% [char[acter][s]]`
- **Since**: 1.0.0
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Substring
- **Description**:
  Extracts a part of a string.  
- **Patterns**:
   - `[the] (part|sub[ ](text|string)) of %string% (between|from) [(ind(ex[es]|ices)|char[acter][s])] %integer% (and|to) [(index|char[acter])] %integer%`
   - `[the] (first|last) [%integer%] char[acter][s] (of|in) %string%`
   - `[the] %integer% (first|last) char[acter]s (of|in) %string%`
- **Since**: 1.0.0
- **Return Type**: [string](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Ternary
- **Description**:
  Returns the first object if the boolean is true, otherwise the second object.  
- **Patterns**:
   - `%objects% if %=boolean%[,] (otherwise|else) %objects%`
   - `%=boolean% ? %objects% : %objects%`
- **Since**: 1.0.0
- **Return Type**: [objects](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Type Values
- **Description**:
  Get all values of a certain type.  
- **Pattern**: `[all] [type] values of %*type%`
- **Examples**:  
```applescript
loop all type values of SomeType:
```
- **Since**: 1.0.0
- **Return Type**: [objects](https://github.com/SkriptDev/HySkript/wiki/types#object)

## Variable Indices
- **Description**:
  Returns all indices of a given list variable.  
- **Pattern**: `[all [[of] the]] ind(exes|ices) of %^objects%`
- **Since**: 1.0.0
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Whether
- **Description**:
  A wrapper that turns a condition into a boolean expression than can be used anywhere.  
- **Pattern**: `whether %~=boolean%`
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)

## LitFunctionParameter
- **Pattern**: `<^[a-zA-Z0-9_]*>: <.+>`
- **Return Type**: [functionparameter](https://github.com/SkriptDev/HySkript/wiki/types#functionparameter)

## Script Name
- **Description**:
  The name of the current executed script, without the extension.  
- **Patterns**:
   - `[the] script[['s] name]`
   - `name of [the] script`
- **Since**: 1.0.0
- **Return Type**: [string](https://github.com/SkriptDev/HySkript/wiki/types#string)

## Time Constants
- **Description**:
  Midnight, noon, and midday time constants, as well as the ability to use expressions like '12 o' clock' for literal usage.  
- **Patterns**:
   - `(noon|midday|midnight)`
   - `%*integer% o'[ ]clock`
- **Since**: ALPHA
- **Return Type**: [time](https://github.com/SkriptDev/HySkript/wiki/types#time)

