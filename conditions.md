### Condition: Permission
- **Description**:
  Checks if the specified player(s) have the specified permission.  
- **Patterns**:
   - `%players/playerRefs% (has|have) permission %strings%`
- **Examples**:  
```applescript
if player has permission "hytale.admin":
```
- **Since**: INSERT VERSION
- **Return Type**: boolean
### Condition: Compare
- **Description**:
  Compares two expressions/objects.  
- **Patterns**:
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) (greater|more|higher|bigger|larger|above) [than] or (equal to|the same as)|>=) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) (less|smaller|below) [than] or (equal to|the same as)|<=) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) ((greater|more|higher|bigger|larger) than|above)|>) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) ((less|smaller) than|below)|<) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] (is|are)(2:n't [(8:each)]|2:[(8: each)] not) between %objects% and %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] (is|are) [(8:each)] between %objects% and %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)) [equal to]|2:!=) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are) [(8:each)] [(equal to|the same as)]|=[=]) %objects% [(0x10:(each|0x18:respectively))]`
- **Examples**:  
```applescript
if {_number} is greater than {_number2}:
if {_list::*} is equal to {_list::*}:
if {_string} is not equal to {_string2}:
if 1 = 1:
```
- **Since**: INSERT VERSION
- **Return Type**: boolean
### Condition: Contains
- **Description**:
  Checks if a given list of objects contain a given element. You can also check if a string contains another string.  
- **Patterns**:
   - `%string% [(1:does(n't| not))] contain[s] %string%`
   - `%objects% [(1:do[es](n't| not))] contain[s] %objects%`
- **Examples**:  
```applescript
if {_string} contains "hello":
if {_list::*} contains player:
```
- **Since**: INSERT VERSION
- **Return Type**: boolean
### Condition: CondExprDateCompare
- **Patterns**:
   - `%dates% (was|were)( more|(n't| not) less) than %duration% [ago]`
   - `%dates% (was|were)((n't| not) more| less) than %duration% [ago]`
- **Return Type**: boolean
### Condition: CondExprIsDivisible
- **Patterns**:
   - `%numbers% (is|are) divisible by %integer%`
   - `%numbers% (is|are)( not|n't) divisible by %integer%`
- **Return Type**: boolean
### Condition: Is Empty
- **Description**:
  Checks if a given string or list is empty.  
- **Patterns**:
   - `%objects% (is|are)[(1:( not|n't))] empty`
   - `%strings% (is|are)[(1:( not|n't))] [an] empty string[s]`
- **Examples**:  
```applescript
if {_list::*} is empty:
if {_string} is not empty:
```
- **Since**: INSERT VERSION
- **Return Type**: boolean
### Condition: CondExprIsPrime
- **Patterns**:
   - `%numbers% (is|are) [a] prime [number[s]]`
   - `%numbers% (is|are)( not|n't) [a] prime [number[s]]`
- **Return Type**: boolean
### Condition: Is Set
- **Description**:
  Checks if an expression/object is set or not.  
- **Patterns**:
   - `%~objects% (is|are) set`
   - `%~objects% (is|are)( not|n't) set`
- **Examples**:  
```applescript
if {_var} is set:
```
- **Since**: INSERT VERSION
- **Return Type**: boolean
### Condition: CondExprMatch
- **Patterns**:
   - `%strings% [(1:do[es](n't| not))] [(2:part[ial]ly)] match[es] %strings%`
- **Return Type**: boolean
### Condition: CondExprStartsEnds
- **Patterns**:
   - `%strings% (0:start|1:end)[s] with %strings%`
   - `%strings% do[es](n't| not) (0:start|1:end) with %strings%`
- **Return Type**: boolean
