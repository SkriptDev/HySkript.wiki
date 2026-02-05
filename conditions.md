## Permission
- **Description**:
  Checks if the specified players/playerrefs/uuids have/don't have the specified permissions.  
- **Patterns**:
   - `%players/playerRefs/uuid% (has|have) permission %strings%`
   - `%players/playerRefs/uuid% (don't|do not|doesn't|does not) (has|have) permission %strings%`
- **Examples**:  
```applescript
if player has permission "hytale.admin":
```
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Inventory Can Hold
- **Description**:
  Checks if the inventory can hold the given items.  
- **Patterns**:
   - `%inventory/itemContainer% can hold %itemStacks%`
   - `%inventory/itemContainer% (can't|cannot) hold %itemStacks%`
- **Examples**:  
```applescript
if inventory of player can hold itemstack of ingredient_poop:
if inventory of player can hold {_itemstack}:
```
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Player is Crouching
- **Description**:
  Checks if the player is crouching.  
- **Patterns**:
   - `%players% (is|are) crouching`
   - `%players% (isn't|is not|aren't|are not) crouching`
- **Examples**:  
```applescript
if player is crouching:
	message "You are crouching!"
```
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Chance
- **Description**:
  Checks if a certain chance has been met.  
  You can either use a percent `10%` or a decimal `0.1`.  
- **Pattern**: `chance of %number%[(1:%)]`
- **Examples**:  
```applescript
if chance of 10%:
	kill all players
```
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Compare
- **Description**:
  Compares two expressions/objects.  
- **Patterns**:
   - `[(neither)] %objects% [(each)] ((is|are)((n't [(each)]|[( each)] not|[( each)] neither)| [(each)]) (greater|more|higher|bigger|larger|above) [than] or (equal to|the same as)|>=) %objects% [((each|respectively))]`
   - `[(neither)] %objects% [(each)] ((is|are)((n't [(each)]|[( each)] not|[( each)] neither)| [(each)]) (less|smaller|below) [than] or (equal to|the same as)|<=) %objects% [((each|respectively))]`
   - `[(neither)] %objects% [(each)] ((is|are)((n't [(each)]|[( each)] not|[( each)] neither)| [(each)]) ((greater|more|higher|bigger|larger) than|above)|>) %objects% [((each|respectively))]`
   - `[(neither)] %objects% [(each)] ((is|are)((n't [(each)]|[( each)] not|[( each)] neither)| [(each)]) ((less|smaller) than|below)|<) %objects% [((each|respectively))]`
   - `[(neither)] %objects% [(each)] (is|are)(n't [(each)]|[( each)] not) between %objects% and %objects% [((each|respectively))]`
   - `[(neither)] %objects% [(each)] (is|are) [(each)] between %objects% and %objects% [((each|respectively))]`
   - `[(neither)] %objects% [(each)] ((is|are)((n't [(each)]|[( each)] not|[( each)] neither)) [equal to]|!=) %objects% [((each|respectively))]`
   - `[(neither)] %objects% [(each)] ((is|are) [(each)] [(equal to|the same as)]|=[=]) %objects% [((each|respectively))]`
- **Examples**:  
```applescript
if {_number} is greater than {_number2}:
if {_list::*} is equal to {_list::*}:
if {_string} is not equal to {_string2}:
if 1 = 1:
```
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Contains
- **Description**:
  Checks if a given list of objects contain a given element. You can also check if a string contains another string.  
- **Patterns**:
   - `%string% [(does(n't| not))] contain[s] %string%`
   - `%objects% [(do[es](n't| not))] contain[s] %objects%`
- **Examples**:  
```applescript
if {_string} contains "hello":
if {_list::*} contains player:
```
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Compare Date
- **Description**:
  Checks if a date is a certain duration before or after the current date.  
- **Patterns**:
   - `%dates% (was|were)( more|(n't| not) less) than %duration% [ago]`
   - `%dates% (was|were)((n't| not) more| less) than %duration% [ago]`
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Is Divisible
- **Description**:
  Checks if a number is divisible by another number.  
- **Patterns**:
   - `%numbers% (is|are) divisible by %integer%`
   - `%numbers% (is|are)( not|n't) divisible by %integer%`
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Is Empty
- **Description**:
  Checks if a given string or list is empty.  
- **Patterns**:
   - `%objects% (is|are)[(( not|n't))] empty`
   - `%strings% (is|are)[(( not|n't))] [an] empty string[s]`
- **Examples**:  
```applescript
if {_list::*} is empty:
if {_string} is not empty:
```
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Is Prime
- **Description**:
  Checks if a number is a prime number.  
- **Patterns**:
   - `%numbers% (is|are) [a] prime [number[s]]`
   - `%numbers% (is|are)( not|n't) [a] prime [number[s]]`
- **Examples**:  
```applescript
if 99 is prime:
```
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Is Set
- **Description**:
  Checks if an expression/object is set or not.  
- **Patterns**:
   - `%~objects% (is|are) set`
   - `%~objects% (is|are)( not|n't) set`
- **Examples**:  
```applescript
if {_var} is set:
```
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Match
- **Description**:
  Checks if the given strings match a certain regex expression.  
- **Pattern**: `%strings% [(1:do[es](n't| not))] [(2:part[ial]ly)] match[es] %strings%`
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
## Starts/Ends With
- **Description**:
  Checks if a given string starts or ends with a certain string.  
- **Patterns**:
   - `%strings% (start|end)[s] with %strings%`
   - `%strings% do[es](n't| not) (start|end) with %strings%`
- **Since**: 1.0.0
- **Return Type**: [boolean](https://github.com/SkriptDev/HySkript/wiki/types#boolean)
- **Return Type**: [objects](https://github.com/SkriptDev/HySkript/wiki/types#object)
- **Return Type**: [strings](https://github.com/SkriptDev/HySkript/wiki/types#string)
