### Expression: Location of Entity
- **Description**:
  Returns the location of an entity.
- **Patterns**:
   - `%entities%'[s] location`
   - `[the] location of %entities%`
- **Examples**:  
```applescript
set {_loc} to location of context-player
```
- **Since**: INSERT VERSION
- **Return Type**: locations

### Expression: World of Entity
- **Description**:
  Returns the world of an entity.
- **Patterns**:
   - `%entities%'[s] world`
   - `[the] world of %entities%`
- **Examples**:  
```applescript
set {_world} to world of context-player
```
- **Since**: INSERT VERSION
- **Return Type**: worlds

### Expression: ExprClassInfoOf
- **Patterns**:
   - `class[ ]info of %objects%`
- **Return Type**: string

### Expression: Name of Object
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
- **Since**: INSERT VERSION
- **Return Type**: strings

### Expression: Vector3f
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
- **Since**: INSERT VERSION
- **Return Type**: vector3f

### Expression: Inventory
- **Description**:
  Returns the inventory of a living entity.
- **Patterns**:
   - `inventory of %livingEntity%`
- **Examples**:  
```applescript
set {_inv} to inventory of player
```
- **Since**: INSERT VERSION
- **Return Type**: inventories

### Expression: Item Type
- **Description**:
  Returns the item type of an itemstack.
- **Patterns**:
   - `%itemstack%'[s] item[[ ]type]`
   - `[the] item[[ ]type] of %itemstack%`
- **Examples**:  
```applescript
set {_item} to itemtype of {_item}
```
- **Since**: INSERT VERSION
- **Return Type**: items

### Expression: World
- **Description**:
  Get a world by name or UUID.
- **Patterns**:
   - `world [(named|with uuid|from)] %string/uuid%`
- **Examples**:  
```applescript
set {_world} to world "default"
```
- **Since**: INSERT VERSION
- **Return Type**: worlds

### Expression: Block Type
- **Description**:
  Returns the BlockType at a given location in a world.
- **Patterns**:
   - `block[ ]type at %vector3i% in %world%`
   - `block[ ]type at %location%`
- **Examples**:  
```applescript
set {_block} to blocktype at location of player
set {_block} to blocktype at vector3i(1, 2, 3) in world of player
if blocktype at vector3i(1,1,1) = rock_stone_brick:
```
- **Since**: INSERT VERSION
- **Return Type**: blockType

### Expression: ItemStack
- **Description**:
  Create a new itemstack from an item.
- **Patterns**:
   - `[new] item[ ]stack of [%-number% of] %item%`
- **Examples**:  
```applescript
set {_stack} to itemstack of Food_Fish_Grilled
add itemstack of 3 of Food_Fish_Grilled to inventory of player
```
- **Since**: INSERT VERSION
- **Return Type**: itemstacks

### Expression: UUID - Random
- **Description**:
  Generates a random UUID.
- **Patterns**:
   - `random uuid`
- **Examples**:  
```applescript
set {_uuid} to random uuid
```
- **Since**: INSERT VERSION
- **Return Type**: uuids

### Expression: Vector3i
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
- **Since**: INSERT VERSION
- **Return Type**: vector3i

### Expression: World of Location
- **Description**:
  Returns the world of a location.
  The world of a location can also be set.
- **Patterns**:
   - `%locations%'[s] world`
   - `[the] world of %locations%`
- **Examples**:  
```applescript
set {_world} to world of {_location}
set world of {_loc} to world of player
```
- **Since**: INSERT VERSION
- **Return Type**: worlds

### Expression: Vector3d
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
- **Since**: INSERT VERSION
- **Return Type**: vector3d

### Expression: All Players
- **Description**:
  Returns all players in the server or in a specific world.
- **Patterns**:
   - `all players [in %world%]`
- **Examples**:  
```applescript
broadcast "There are %size of all players% players online!"
loop all players in world of player:
loop all players:
kill all players
```
- **Return Type**: players

### Expression: UUID of Object
- **Description**:
  Get the UUID of a player, player ref, entity, or world.
- **Patterns**:
   - `%objects%'[s] uuid`
   - `[the] uuid of %objects%`
- **Examples**:  
```applescript
set {_uuid} to uuid of {_player}
```
- **Since**: INSERT VERSION
- **Return Type**: uuids

### Expression: ExprRange
- **Patterns**:
   - `[the] range from %object% to %object%`
- **Return Type**: objects

### Expression: ExprDateNow
- **Patterns**:
   - `(0:yesterday|1:now|2:tomorrow)`
- **Return Type**: date

### Expression: ExprBinaryMathFunctions
- **Patterns**:
   - `log[arithm] [base] %number% of %number%`
   - `root %number% of %number%`
- **Return Type**: number

### Expression: ExprLoopValue
- **Patterns**:
   - `[the] loop-<.+>`
- **Return Type**: object

### Expression: Random Number
- **Description**:
  Generates a random number between two numbers.
- **Patterns**:
   - `[a] random integer [(1:strictly)] (from|between) %integer% (to|and) %integer%`
   - `[a] random number [(1:strictly)] (from|between) %number% (to|and) %number%`
- **Examples**:  
```applescript
set {_random} to random integer between 10 and 20
set {_random} to random number between 10.5 and 20.5
```
- **Since**: INSERT VERSION
- **Return Type**: number

### Expression: LitScriptName
- **Patterns**:
   - `[the] script[['s] name]`
   - `name of [the] script`
- **Return Type**: string

### Expression: CondExprCompare
- **Patterns**:
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) (greater|more|higher|bigger|larger|above) [than] or (equal to|the same as)|>=) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) (less|smaller|below) [than] or (equal to|the same as)|<=) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) ((greater|more|higher|bigger|larger) than|above)|>) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) ((less|smaller) than|below)|<) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] (is|are)(2:n't [(8:each)]|2:[(8: each)] not) between %objects% and %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] (is|are) [(8:each)] between %objects% and %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)) [equal to]|2:!=) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are) [(8:each)] [(equal to|the same as)]|=[=]) %objects% [(0x10:(each|0x18:respectively))]`
- **Return Type**: boolean

### Expression: ExprNumberConvertBase
- **Patterns**:
   - `%integers% [converted] to (2:binary|8:octal|16:hex[adecimal]|64:base[ ]64|custom:base %integer%)`
   - `(2:binary|8:octal|10:decimal|16:hex[adecimal]|64:base[ ]64) %strings% [converted] to (2:binary|8:octal|10:decimal|16:hex[adecimal]|64:base[ ]64|custom:base %integer%)`
- **Return Type**: strings

### Expression: ExprTernary
- **Patterns**:
   - `%objects% if %=boolean%[,] (otherwise|else) %objects%`
   - `%=boolean% ? %objects% : %objects%`
- **Return Type**: objects

### Expression: ExprColorValues
- **Patterns**:
   - `%colors%'[s] (0:hex[adecimal]|1:red|2:green|3:blue|4:alpha) value`
   - `[the] (0:hex[adecimal]|1:red|2:green|3:blue|4:alpha) value of %colors%`
- **Return Type**: objects

### Expression: ExprAnswer
- **Patterns**:
   - `[the] [last] (answer|response)`
- **Return Type**: string

### Expression: LitMathConstants
- **Patterns**:
   - `(0:pi|1:e|2:phi)`
- **Return Type**: number

### Expression: ExprBooleanOperators
- **Patterns**:
   - `not %=boolean%`
   - `%=boolean% (or|||) %=boolean%`
   - `%=boolean% (and|&&) %=boolean%`
- **Return Type**: boolean

### Expression: ExprDefaultValue
- **Patterns**:
   - `%objects% (otherwise|?) %objects%`
- **Return Type**: objects

### Expression: ExprElement
- **Patterns**:
   - `(0:[the] first|1:[the] last|2:[a] random|3:[the] %integer%(st|nd|rd|th)) element out [of] %objects%`
   - `[the] (0:first|1:last) %integer% elements out [of] %objects%`
   - `%integer% random elements out [of] %objects%`
   - `%objects%[%integer%]`
- **Return Type**: object

### Expression: ExprStringSplitJoin
- **Patterns**:
   - `(concat[enate]|join) %strings% [(with|using|by) [[the] delimiter] %string%]`
   - `(split %string%|%string% split) (at|using|by) [[the] (delimiter|1:regex [pattern])] %string%`
   - `(split %string%|%string% split) (using|every) %integer% [char[acter][s]]`
- **Return Type**: strings

### Expression: ExprParseAs
- **Patterns**:
   - `%string% parsed as %*type% [(using format|formatted as) %string%]`
- **Return Type**: object

### Expression: ExprDifference
- **Patterns**:
   - `[the] difference (between|of) %object% and %object%`
- **Return Type**: object

### Expression: CondExprStartsEnds
- **Patterns**:
   - `%strings% (0:start|1:end)[s] with %strings%`
   - `%strings% do[es](n't| not) (0:start|1:end) with %strings%`
- **Return Type**: boolean

### Expression: ExprDateAgoLater
- **Patterns**:
   - `%duration% (ago|in the past|before [the] [date] %date%)`
   - `%duration% (later|in the future|(from|after) [the] [date] %date%)`
- **Return Type**: date

### Expression: LitTimeConstants
- **Patterns**:
   - `(0:noon|0:midday|1:midnight)`
   - `%*integer% o'[ ]clock`
- **Return Type**: time

### Expression: ExprStringCharAt
- **Patterns**:
   - `[the] char[acter][s] at [(ind(ex[es]|ices)|pos[ition][s])] %integers% (of|in) %string%`
- **Return Type**: strings

### Expression: ExprStringChars
- **Patterns**:
   - `[all [[of] the]] upper[ ]case char[acter]s in %strings%`
   - `[all [[of] the]] lower[ ]case char[acter]s in %strings%`
   - `[all [[of] the]] digit char[acter]s in %strings%`
   - `[all [[of] the]] special char[acter]s in %strings%`
   - `[all [[of] the]] [white[ ]]space char[acter]s in %strings%`
- **Return Type**: strings

### Expression: ExprDateFormatted
- **Patterns**:
   - `[date] %date% formatted as %string%`
- **Return Type**: string

### Expression: ExprArithmeticOperators
- **Patterns**:
   - `%number%[ ]+[ ]%number%`
   - `%number%[ ]-[ ]%number%`
   - `%number%[ ]*[ ]%number%`
   - `%number%[ ]/[ ]%number%`
   - `%number%[ ]^[ ]%number%`
- **Return Type**: number

### Expression: CondExprIsEmpty
- **Patterns**:
   - `%objects% (is|are)[(1:( not|n't))] empty`
   - `%strings% (is|are)[(1:( not|n't))] [an] empty string[s]`
- **Return Type**: boolean

### Expression: CondExprIsPrime
- **Patterns**:
   - `%numbers% (is|are) [a] prime [number[s]]`
   - `%numbers% (is|are)( not|n't) [a] prime [number[s]]`
- **Return Type**: boolean

### Expression: ExprVariableIndices
- **Patterns**:
   - `[all [[of] the]] ind(exes|ices) of %^objects%`
- **Return Type**: strings

### Expression: ExprMutableList
- **Patterns**:
   - `reverse[d] %objects%`
   - `shuffle[d] %objects%`
   - `sort[ed] %objects%`
- **Return Type**: objects

### Expression: ExecExprReplace
- **Patterns**:
   - `replace [(0:all|0:every|1:[the] first|2:[the] last)] [(regex:regex [pattern[s]])] %strings% in %strings% with %string%`
   - `replace [(0:all|0:every|1:[the] first|2:[the] last)] [(regex:regex [pattern[s]])] %strings% with %string% in %strings%`
- **Return Type**: strings

### Expression: ExprStringCase
- **Patterns**:
   - `%strings% in (1:upper|2:lower)[ ]case`
   - `(1:upper|2:lower)[ ]case %strings%`
   - `capitali(s|z)e[d] %strings%`
   - `%strings% in [(0:lenient|3:strict) ](proper|title)[ ]case`
   - `[(0:lenient|3:strict) ](proper|title)[ ]case %strings%`
   - `%strings% in [(0:lenient|3:strict) ]camel[ ]case`
   - `[(0:lenient|3:strict) ]camel[ ]case %strings%`
   - `%strings% in [(0:lenient|3:strict) ]pascal[ ]case`
   - `[(0:lenient|3:strict) ]pascal[ ]case %strings%`
   - `%strings% in [(1:upper|2:lower|1:capital|1:screaming)[ ]]snake[ ]case`
   - `[(1:upper|2:lower|1:capital|1:screaming)[ ]]snake[ ]case %strings%`
   - `%strings% in [(1:upper|2:lower|1:capital)[ ]]kebab[ ]case`
   - `[(1:upper|2:lower|1:capital)[ ]]kebab[ ]case %strings%`
   - `(reverse[d]|mirror[ed]) %string%`
- **Return Type**: strings

### Expression: ExprWhether
- **Patterns**:
   - `whether %~=boolean%`
- **Return Type**: boolean

### Expression: Amount
- **Description**:
  Returns the amount of elements in a given list.
- **Patterns**:
   - `%~objects%'[s] [(1:recursive)] (amount|number|size)`
   - `[the] [(1:recursive)] (amount|number|size) of %~objects%`
- **Examples**:  
```applescript
set {_size} to size of {_var::*}
if size of all players > 10:
```
- **Since**: INSERT VERSION
- **Return Type**: numbers

### Expression: ExprDateInformation
- **Patterns**:
   - `[the] (0:year[s]|1:month[s]|2:day[s] (of|in) year|3:day[s] (of|in) month|4:day[s] (of|in) week|5:hour[s]|6:minute[s]|7:second[s]|8:milli[second][s]) (of|in) %date/time%`
   - `[the] (0:era|1:month|2:(weekday|day [(of|in) week])) [name] (of|in) [date] %date%`
- **Return Type**: object

### Expression: CondExprIsDivisible
- **Patterns**:
   - `%numbers% (is|are) divisible by %integer%`
   - `%numbers% (is|are)( not|n't) divisible by %integer%`
- **Return Type**: boolean

### Expression: ExprDurationSinceUntil
- **Patterns**:
   - `[the] (duration|time) [passed] since [date] %date%`
   - `[the] (duration|time) (until|till) [date] %date%`
- **Return Type**: duration

### Expression: ExprUnaryMathFunctions
- **Patterns**:
   - `(abs %number%||%number%|)`
   - `%number%!`
   - `factorial of %number%`
   - `(sqrt|square root of) %number%`
   - `floor[ed] %number%`
   - `ceil[(ing|ed)] %number%`
   - `round[ed] %number%`
   - `sin %number%`
   - `cos %number%`
   - `tan %number%`
   - `asin %number%`
   - `acos %number%`
   - `atan %number%`
   - `sinh %number%`
   - `cosh %number%`
   - `tanh %number%`
   - `ln %number%`
- **Return Type**: number

### Expression: ExecExprListOperators
- **Patterns**:
   - `extract [the] (0:last|1:first|2:%integer%(st|nd|rd|th)) element out [of] %objects%`
   - `pop %objects%`
   - `(shift|poll) %objects%`
   - `splice %objects% (0:from %integer% to %integer%|1:starting (at|from) %integer%|2:up to %integer%) [[with] step %integer%]`
- **Return Type**: objects

### Expression: ExprSingleParameter
- **Patterns**:
   - `[the] (input|parameter)`
- **Return Type**: object

### Expression: ExprDateFromUnix
- **Patterns**:
   - `[the] date (from|of) [the] [(1:unix)] timestamp %integer%`
- **Return Type**: date

### Expression: CondExprMatch
- **Patterns**:
   - `%strings% [(1:do[es](n't| not))] [(2:part[ial]ly)] match[es] %strings%`
- **Return Type**: boolean

### Expression: ExprSubstring
- **Patterns**:
   - `[the] (part|sub[ ](text|string)) of %string% (between|from) [(ind(ex[es]|ices)|char[acter][s])] %integer% (and|to) [(index|char[acter])] %integer%`
   - `[the] (0:first|1:last) [%integer%] char[acter][s] (of|in) %string%`
   - `[the] %integer% (0:first|1:last) char[acter]s (of|in) %string%`
- **Return Type**: string

### Expression: CondExprContains
- **Patterns**:
   - `%string% [(1:does(n't| not))] contain[s] %string%`
   - `%objects% [(1:do[es](n't| not))] contain[s] %objects%`
- **Return Type**: boolean

### Expression: Is Set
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

### Expression: ExprDateTimestamp
- **Patterns**:
   - `[date] %date%'[s] [(1:unix)] timestamp`
   - `[the] [(1:unix)] timestamp of [date] %date%`
- **Return Type**: numbers

### Expression: ExprDateTodayAt
- **Patterns**:
   - `today [at %time%]`
- **Return Type**: date

### Expression: CondExprDateCompare
- **Patterns**:
   - `%dates% (was|were)( more|(n't| not) less) than %duration% [ago]`
   - `%dates% (was|were)((n't| not) more| less) than %duration% [ago]`
- **Return Type**: boolean

### Expression: ExprLength
- **Patterns**:
   - `%string%'[s] length`
   - `[the] length of %string%`
- **Return Type**: numbers

### Expression: ExprPrimeNumber
- **Patterns**:
   - `[the] %integer%(st|nd|rd|th) prime [number]`
- **Return Type**: number

### Expression: ExprStringOccurrence
- **Patterns**:
   - `[the] (0:first|1:last) occurrence of %string% in %string%`
- **Return Type**: number

