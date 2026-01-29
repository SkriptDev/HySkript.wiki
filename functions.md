## Mod
- **Description**:
  Returns the remainder of the division of the first number by the second one.  
- **Pattern**: `mod(i:number, m:number)`
- **Examples**:  
```applescript
set {_remainder} to mod(10, 3)
```
- **Since**: INSERT VERSION
- **Return Type**: [number](https://github.com/SkriptDev/HySkript/wiki/types#number)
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
## Vector3d
- **Description**:
  Creates a vector3d with double coordinates.  
- **Pattern**: `vector3d(x:number, y:number, z:number)`
- **Examples**:  
```applescript
set {_v} to vector3d(1.234, 5.3, 1.999)
```
- **Since**: INSERT VERSION
- **Return Type**: [object](https://github.com/SkriptDev/HySkript/wiki/types#object)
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
