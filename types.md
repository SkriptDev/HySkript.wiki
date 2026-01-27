### Type: Argument Type
- **Description**:
  Represents the types of arguments that can be used in commands.  
- **Usage**:  
`
bool, boolean, double, float, int, integer, npc_role, npcrole, player_ref, playerref, role, rotation, string, text, uuid, vector3f, vector3i, world
`
- **Since**: INSERT VERSION
### Type: Biome
- **Description**:
  Represents the types of biomes in the game.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Biome)
- **Since**: INSERT VERSION
### Type: Block Group
- **Description**:
  Represents the groups of blocks in the game.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Block-Group)
- **Since**: INSERT VERSION
### Type: BlockType
- **Description**:
  Represents the types of blocks in the game.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-BlockType)
- **Examples**:  
```applescript
set {_block} to blocktype of block at player
```
- **Since**: INSERT VERSION
### Type: Chunk
- **Description**:
  Represents a chunk in a world. A chunk is a 32x32x(world height) set of blocks.  
- **Since**: INSERT VERSION
### Type: Command Sender
- **Description**:
  Represents a command sender such as a player or the console.  
- **Since**: INSERT VERSION
### Type: Crafting Recipe
- **Description**:
  Represents the crafting recipes in the game.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Crafting-Recipe)
- **Since**: INSERT VERSION
### Type: Damage Cause
- **Description**:
  Represents the types of damage that can be caused to entities.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
`
bludgeoning, command, drowning, elemental, environment, environmental, fall, fire, ice, outofworld, physical, poison, projectile, slashing, suffocation
`
- **Since**: INSERT VERSION
### Type: Entity
- **Description**:
  Represents any entity in the game, including players and mobs.  
- **Since**: INSERT VERSION
### Type: Entity Effect
- **Description**:
  Represents the types of effects that can be applied to entities.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Entity-Effect)
- **Since**: INSERT VERSION
### Type: Environment
- **Description**:
  Represents the types of environments in the game.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Environment)
- **Since**: INSERT VERSION
### Type: Fluid
- **Description**:
  Represents the types of fluids in the game.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
`
empty, lava, lava_source, poison, poison_source, slime, slime_red, slime_red_source, slime_source, tar, tar_source, unknown, water, water_finite, water_source
`
- **Since**: INSERT VERSION
### Type: Interaction
- **Description**:
  Represents the types of interactions that can be performed by entities.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Interaction)
- **Since**: INSERT VERSION
### Type: Inventory
- **Description**:
  Represents an inventory of an entity or block.  
- **Since**: INSERT VERSION
### Type: Inventory Action Type
- **Description**:
  Represents the types of actions that can be performed in an inventory.  
- **Usage**:  
`
PutAll, QuickStack, Sort, TakeAll
`
- **Since**: INSERT VERSION
### Type: Item
- **Description**:
  Represents the types of items in the game.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Item)
- **Examples**:  
```applescript
set {_i} to itemstack of Food_Fish_Grilled
```
- **Since**: INSERT VERSION
### Type: Item Stack
- **Description**:
  Represents an item in an inventory slot.  
- **Examples**:  
```applescript
set {_i} to itemstack of Food_Fish_Grilled
```
- **Since**: INSERT VERSION
### Type: Living Entity
- **Description**:
  Represents any living entity in the game, including players and mobs.  
- **Since**: INSERT VERSION
### Type: Location
- **Description**:
  Represents a location in a world.  
  A location contains a world, a position (vector3d) and a rotation (vector3f).  
- **Since**: INSERT VERSION
### Type: Message
- **Description**:
  Represents a stylized message sent to a message receiver.  
- **Since**: INSERT VERSION
### Type: Message Receiver
- **Description**:
  Represents a receiver of messages such as a player or the console.  
- **Since**: INSERT VERSION
### Type: NPC Entity
- **Description**:
  Represents an NPC entity in the game.  
- **Since**: INSERT VERSION
### Type: NPC Role
- **Description**:
  Represents the type of NPCs in the game.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-NPC-Role)
- **Examples**:  
```applescript
coming soon
```
- **Since**: INSERT VERSION
### Type: Player
- **Description**:
  Represents a player in the game.  
- **Since**: INSERT VERSION
### Type: Player Ref
- **Description**:
  Represents a reference to a player in the game.  
- **Since**: INSERT VERSION
### Type: Projectile
- **Description**:
  Represents the types of projectiles in the game.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Projectile)
- **Since**: INSERT VERSION
### Type: Resource Type
- **Description**:
  Represents the types of resources in the game, such as woods and stones.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Resource-Type)
- **Since**: INSERT VERSION
### Type: Server
- **Description**:
  Represents the Hytale server.  
- **Since**: INSERT VERSION
### Type: Sound Event
- **Description**:
  Represents the types of sounds in the game.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Sound-Event)
- **Since**: INSERT VERSION
### Type: UUID
- **Description**:
  Represents a UUID.  
- **Examples**:  
```applescript
set {_uuid} to uuid of {_player}
```
- **Since**: INSERT VERSION
### Type: Vector3d
- **Description**:
  Represents a vector in 3D space using doubles.  
  Often used for the position of entities in a world.  
- **Since**: INSERT VERSION
### Type: Vector3f
- **Description**:
  Represents a vector in 3D space using floats.  
  Often used for the rotation of entities in a world.  
- **Since**: INSERT VERSION
### Type: Vector3i
- **Description**:
  Represents a vector in 3D space using integers.  
  Often used for the position of blocks in a world.  
- **Since**: INSERT VERSION
### Type: Weather
- **Description**:
  Represents the types of weather in the game.  
  This type is auto-generated with values from Hytale.  
  Currently generated with Hytale Server version `2026.01.24-6e2d4fc36`.  
- **Usage**:  
[Click Here](https://github.com/SkriptDev/HySkript/wiki/_usage-Weather)
- **Since**: INSERT VERSION
### Type: World
- **Description**:
  Represents a world in the game.  
- **Since**: INSERT VERSION
### Type: Boolean
- **Description**:
  A boolean value, represented as 'true' or 'false'.  
- **Since**: INSERT VERSION
### Type: Color
- **Description**:
  Represents a color.  
- **Since**: INSERT VERSION
### Type: Date
- **Description**:
  A date, represented as a string in the format 'yyyy-MM-dd HH:mm:ss'.  
- **Since**: INSERT VERSION
### Type: Double
- **Description**:
  A double floating-point number.  
- **Since**: INSERT VERSION
### Type: Duration
- **Description**:
  Represents a time-based amount of time, such as '34.5 seconds'.  
- **Usage**:  
`
year, week, day, hour, minute, second, millisecond
`
- **Since**: INSERT VERSION
### Type: Float
- **Description**:
  A floating-point number.  
- **Since**: INSERT VERSION
### Type: Functionparameter
### Type: Integer
- **Description**:
  A whole number.  
- **Since**: INSERT VERSION
### Type: Number
- **Description**:
  A number (can be an integer/float/double/etc).  
- **Since**: INSERT VERSION
### Type: Object
- **Description**:
  Any possible object.  
- **Since**: INSERT VERSION
### Type: String
- **Description**:
  A string of characters.  
- **Examples**:  
```applescript
set {_string} to "Hello World!"
```
- **Since**: INSERT VERSION
### Type: Time
- **Description**:
  A time, represented as a string in the format 'HH:mm:ss'.  
- **Since**: INSERT VERSION
### Type: Type
- **Description**:
  Represents a type/class.  
- **Since**: INSERT VERSION
