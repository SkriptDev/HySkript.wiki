### Expression: ExprItemStack
- **Return Type**: itemstacks
- **Patterns**:
   - `item[ ]stack of %item%`

### Expression: ExprClassInfoOf
- **Return Type**: string
- **Patterns**:
   - `class[ ]info of %objects%`

### Expression: ExprInventory
- **Return Type**: inventories
- **Patterns**:
   - `inventory of %livingEntity%`

### Expression: ExprRandomNumber
- **Return Type**: number
- **Patterns**:
   - `[a] random integer [(1:strictly)] (from|between) %integer% (to|and) %integer%`
   - `[a] random number [(1:strictly)] (from|between) %number% (to|and) %number%`

### Expression: ExprNumberConvertBase
- **Return Type**: strings
- **Patterns**:
   - `%integers% [converted] to (2:binary|8:octal|16:hex[adecimal]|64:base[ ]64|custom:base %integer%)`
   - `(2:binary|8:octal|10:decimal|16:hex[adecimal]|64:base[ ]64) %strings% [converted] to (2:binary|8:octal|10:decimal|16:hex[adecimal]|64:base[ ]64|custom:base %integer%)`

### Expression: CondExprIsEmpty
- **Return Type**: boolean
- **Patterns**:
   - `%objects% (is|are)[(1:( not|n't))] empty`
   - `%strings% (is|are)[(1:( not|n't))] [an] empty string[s]`

### Expression: CondExprIsPrime
- **Return Type**: boolean
- **Patterns**:
   - `%numbers% (is|are) [a] prime [number[s]]`
   - `%numbers% (is|are)( not|n't) [a] prime [number[s]]`

### Expression: ExprLength
- **Return Type**: numbers
- **Patterns**:
   - `%string%'[s] length`
   - `[the] length of %string%`

### Expression: LitTimeConstants
- **Return Type**: time
- **Patterns**:
   - `(0:noon|0:midday|1:midnight)`
   - `%*integer% o'[ ]clock`

### Expression: ExprMutableList
- **Return Type**: objects
- **Patterns**:
   - `reverse[d] %objects%`
   - `shuffle[d] %objects%`
   - `sort[ed] %objects%`

### Expression: ExprSingleParameter
- **Return Type**: object
- **Patterns**:
   - `[the] (input|parameter)`

### Expression: ExprLoopValue
- **Return Type**: object
- **Patterns**:
   - `[the] loop-<.+>`

### Expression: ExprStringChars
- **Return Type**: strings
- **Patterns**:
   - `[all [[of] the]] upper[ ]case char[acter]s in %strings%`
   - `[all [[of] the]] lower[ ]case char[acter]s in %strings%`
   - `[all [[of] the]] digit char[acter]s in %strings%`
   - `[all [[of] the]] special char[acter]s in %strings%`
   - `[all [[of] the]] [white[ ]]space char[acter]s in %strings%`

### Expression: ExprDateAgoLater
- **Return Type**: date
- **Patterns**:
   - `%duration% (ago|in the past|before [the] [date] %date%)`
   - `%duration% (later|in the future|(from|after) [the] [date] %date%)`

### Expression: ExprStringOccurrence
- **Return Type**: number
- **Patterns**:
   - `[the] (0:first|1:last) occurrence of %string% in %string%`

### Expression: CondExprIsDivisible
- **Return Type**: boolean
- **Patterns**:
   - `%numbers% (is|are) divisible by %integer%`
   - `%numbers% (is|are)( not|n't) divisible by %integer%`

### Expression: ExprDateNow
- **Return Type**: date
- **Patterns**:
   - `(0:yesterday|1:now|2:tomorrow)`

### Expression: CondExprContains
- **Return Type**: boolean
- **Patterns**:
   - `%string% [(1:does(n't| not))] contain[s] %string%`
   - `%objects% [(1:do[es](n't| not))] contain[s] %objects%`

### Expression: ExprWhether
- **Return Type**: boolean
- **Patterns**:
   - `whether %~=boolean%`

### Expression: ExprStringCharAt
- **Return Type**: strings
- **Patterns**:
   - `[the] char[acter][s] at [(ind(ex[es]|ices)|pos[ition][s])] %integers% (of|in) %string%`

### Expression: ExprStringCase
- **Return Type**: strings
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

### Expression: ExprColorValues
- **Return Type**: objects
- **Patterns**:
   - `%colors%'[s] (0:hex[adecimal]|1:red|2:green|3:blue|4:alpha) value`
   - `[the] (0:hex[adecimal]|1:red|2:green|3:blue|4:alpha) value of %colors%`

### Expression: CondExprIsSet
- **Return Type**: boolean
- **Patterns**:
   - `%~objects% (is|are) set`
   - `%~objects% (is|are)( not|n't) set`

### Expression: ExprStringSplitJoin
- **Return Type**: strings
- **Patterns**:
   - `(concat[enate]|join) %strings% [(with|using|by) [[the] delimiter] %string%]`
   - `(split %string%|%string% split) (at|using|by) [[the] (delimiter|1:regex [pattern])] %string%`
   - `(split %string%|%string% split) (using|every) %integer% [char[acter][s]]`

### Expression: CondExprCompare
- **Return Type**: boolean
- **Patterns**:
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) (greater|more|higher|bigger|larger|above) [than] or (equal to|the same as)|>=) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) (less|smaller|below) [than] or (equal to|the same as)|<=) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) ((greater|more|higher|bigger|larger) than|above)|>) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)| [(8:each)]) ((less|smaller) than|below)|<) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] (is|are)(2:n't [(8:each)]|2:[(8: each)] not) between %objects% and %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] (is|are) [(8:each)] between %objects% and %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are)(2:(n't [(8:each)]|[(8: each)] not|4:[(8: each)] neither)) [equal to]|2:!=) %objects% [(0x10:(each|0x18:respectively))]`
   - `[(1:neither)] %objects% [(8:each)] ((is|are) [(8:each)] [(equal to|the same as)]|=[=]) %objects% [(0x10:(each|0x18:respectively))]`

### Expression: ExprAnswer
- **Return Type**: string
- **Patterns**:
   - `[the] [last] (answer|response)`

### Expression: ExprColorFromRGB
- **Return Type**: color
- **Patterns**:
   - `[the] color (from|of) [the] rgb[a] [value] %integers%`

### Expression: ExprColorFromHex
- **Return Type**: color
- **Patterns**:
   - `[the] color (from|of) [the] hex[adecimal] [value] %string%`

### Expression: ExprDateFromUnix
- **Return Type**: date
- **Patterns**:
   - `[the] date (from|of) [the] [(1:unix)] timestamp %integer%`

### Expression: ExecExprListOperators
- **Return Type**: objects
- **Patterns**:
   - `extract [the] (0:last|1:first|2:%integer%(st|nd|rd|th)) element out [of] %objects%`
   - `pop %objects%`
   - `(shift|poll) %objects%`
   - `splice %objects% (0:from %integer% to %integer%|1:starting (at|from) %integer%|2:up to %integer%) [[with] step %integer%]`

### Expression: CondExprMatch
- **Return Type**: boolean
- **Patterns**:
   - `%strings% [(1:do[es](n't| not))] [(2:part[ial]ly)] match[es] %strings%`

### Expression: ExprElement
- **Return Type**: object
- **Patterns**:
   - `(0:[the] first|1:[the] last|2:[a] random|3:[the] %integer%(st|nd|rd|th)) element out [of] %objects%`
   - `[the] (0:first|1:last) %integer% elements out [of] %objects%`
   - `%integer% random elements out [of] %objects%`
   - `%objects%[%integer%]`

### Expression: ExprArithmeticOperators
- **Return Type**: number
- **Patterns**:
   - `%number%[ ]+[ ]%number%`
   - `%number%[ ]-[ ]%number%`
   - `%number%[ ]*[ ]%number%`
   - `%number%[ ]/[ ]%number%`
   - `%number%[ ]^[ ]%number%`

### Expression: ExprTernary
- **Return Type**: objects
- **Patterns**:
   - `%objects% if %=boolean%[,] (otherwise|else) %objects%`
   - `%=boolean% ? %objects% : %objects%`

### Expression: ExprDateTodayAt
- **Return Type**: date
- **Patterns**:
   - `today [at %time%]`

### Expression: LitMathConstants
- **Return Type**: number
- **Patterns**:
   - `(0:pi|1:e|2:phi)`

### Expression: ExprDurationSinceUntil
- **Return Type**: duration
- **Patterns**:
   - `[the] (duration|time) [passed] since [date] %date%`
   - `[the] (duration|time) (until|till) [date] %date%`

### Expression: ExprDifference
- **Return Type**: object
- **Patterns**:
   - `[the] difference (between|of) %object% and %object%`

### Expression: ExprPrimeNumber
- **Return Type**: number
- **Patterns**:
   - `[the] %integer%(st|nd|rd|th) prime [number]`

### Expression: ExprDateFormatted
- **Return Type**: string
- **Patterns**:
   - `[date] %date% formatted as %string%`

### Expression: ExprParseAs
- **Return Type**: object
- **Patterns**:
   - `%string% parsed as %*type% [(using format|formatted as) %string%]`

### Expression: CondExprDateCompare
- **Return Type**: boolean
- **Patterns**:
   - `%dates% (was|were)( more|(n't| not) less) than %duration% [ago]`
   - `%dates% (was|were)((n't| not) more| less) than %duration% [ago]`

### Expression: ExprDateTimestamp
- **Return Type**: numbers
- **Patterns**:
   - `[date] %date%'[s] [(1:unix)] timestamp`
   - `[the] [(1:unix)] timestamp of [date] %date%`

### Expression: ExprBinaryMathFunctions
- **Return Type**: number
- **Patterns**:
   - `log[arithm] [base] %number% of %number%`
   - `root %number% of %number%`

### Expression: ExprDefaultValue
- **Return Type**: objects
- **Patterns**:
   - `%objects% (otherwise|?) %objects%`

### Expression: ExprVariableIndices
- **Return Type**: strings
- **Patterns**:
   - `[all [[of] the]] ind(exes|ices) of %^objects%`

### Expression: ExprRange
- **Return Type**: objects
- **Patterns**:
   - `[the] range from %object% to %object%`

### Expression: ExprUnaryMathFunctions
- **Return Type**: number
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

### Expression: CondExprStartsEnds
- **Return Type**: boolean
- **Patterns**:
   - `%strings% (0:start|1:end)[s] with %strings%`
   - `%strings% do[es](n't| not) (0:start|1:end) with %strings%`

### Expression: ExecExprReplace
- **Return Type**: strings
- **Patterns**:
   - `replace [(0:all|0:every|1:[the] first|2:[the] last)] [(regex:regex [pattern[s]])] %strings% in %strings% with %string%`
   - `replace [(0:all|0:every|1:[the] first|2:[the] last)] [(regex:regex [pattern[s]])] %strings% with %string% in %strings%`

### Expression: ExprBooleanOperators
- **Return Type**: boolean
- **Patterns**:
   - `not %=boolean%`
   - `%=boolean% (or|||) %=boolean%`
   - `%=boolean% (and|&&) %=boolean%`

### Expression: LitScriptName
- **Return Type**: string
- **Patterns**:
   - `[the] script[['s] name]`
   - `name of [the] script`

### Expression: ExprAmount
- **Return Type**: numbers
- **Patterns**:
   - `%~objects%'[s] [(1:recursive)] (amount|number|size)`
   - `[the] [(1:recursive)] (amount|number|size) of %~objects%`

### Expression: ExprSubstring
- **Return Type**: string
- **Patterns**:
   - `[the] (part|sub[ ](text|string)) of %string% (between|from) [(ind(ex[es]|ices)|char[acter][s])] %integer% (and|to) [(index|char[acter])] %integer%`
   - `[the] (0:first|1:last) [%integer%] char[acter][s] (of|in) %string%`
   - `[the] %integer% (0:first|1:last) char[acter]s (of|in) %string%`

### Expression: ExprDateInformation
- **Return Type**: object
- **Patterns**:
   - `[the] (0:year[s]|1:month[s]|2:day[s] (of|in) year|3:day[s] (of|in) month|4:day[s] (of|in) week|5:hour[s]|6:minute[s]|7:second[s]|8:milli[second][s]) (of|in) %date/time%`
   - `[the] (0:era|1:month|2:(weekday|day [(of|in) week])) [name] (of|in) [date] %date%`

