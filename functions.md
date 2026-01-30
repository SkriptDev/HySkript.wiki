## ItemStack
- **Description**:
  Creates a new ItemStack with the given parameters.  
- **Pattern**: `itemstack(type:item, quantity:number, durability:number, maxDurability:number)`
- **Examples**:  
```applescript
set {_stack} to itemstack(Food_Fish_Grilled, 1, 50, 100)
```
- **Since**: INSERT VERSION
- **Return Type**: [itemStack](https://github.com/SkriptDev/HySkript/wiki/types#item-stack)
## Location
- **Description**:
  Creates a location in a world.  
- **Pattern**: `location(x:number, y:number, z:number, world:world)`
- **Examples**:  
```applescript
set {_loc} to location(1, 100, 1, world of player)
```
- **Since**: INSERT VERSION
- **Return Type**: [location](https://github.com/SkriptDev/HySkript/wiki/types#location)
## Mod
- **Description**:
  Returns the remainder of the division of the first number by the second one.  
- **Pattern**: `mod(i:number, m:number)`
- **Examples**:  
```applescript
set {_remainder} to mod(10, 3)
if mod({_var}, 2) = 0:
```
- **Since**: INSERT VERSION
- **Return Type**: [number](https://github.com/SkriptDev/HySkript/wiki/types#number)
## Vector3d
- **Description**:
  Creates a vector3d with double coordinates.  
- **Pattern**: `vector3d(x:number, y:number, z:number)`
- **Examples**:  
```applescript
set {_v} to vector3d(1.234, 5.3, 1.999)
```
- **Since**: INSERT VERSION
- **Return Type**: [vector3d](https://github.com/SkriptDev/HySkript/wiki/types#vector3d)
## Vector3f
- **Description**:
  Creates a vector3f with float coordinates.  
- **Pattern**: `vector3f(x:number, y:number, z:number)`
- **Examples**:  
```applescript
set {_v} to vector3f(1.234, 5.3, 1.999)
```
- **Since**: INSERT VERSION
- **Return Type**: [vector3f](https://github.com/SkriptDev/HySkript/wiki/types#vector3f)
## Vector3i
- **Description**:
  Creates a vector3i with integer coordinates.  
- **Pattern**: `vector3i(x:number, y:number, z:number)`
- **Examples**:  
```applescript
set {_v} to vector3i(1, 100, 1)
```
- **Since**: INSERT VERSION
- **Return Type**: [vector3i](https://github.com/SkriptDev/HySkript/wiki/types#vector3i)
## World
- **Description**:
  Returns the world with the given name.  
- **Pattern**: `world(name:string)`
- **Examples**:  
```applescript
set {_world} to world("default")
```
- **Since**: INSERT VERSION
- **Return Type**: [world](https://github.com/SkriptDev/HySkript/wiki/types#world)
