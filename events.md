### Event: Command
- **Patterns**:
   - `[on] command <.+>`
### Event: EvtLoad
- **Patterns**:
   - `[on] load[ing]`
- **ContextValues**:
   - `context-sender`
### Event: Player Chat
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
   - `context-playerref`
   - `context-sender`
### Event: Player Join/Quit
- **Description**:
  Events triggered when a player joins or quits the server.  
- **Patterns**:
   - `[on] player connect`
   - `[on] player ready`
   - `[on] player quit`
- **Since**: INSERT VERSION
- **ContextValues**:
   - `context-player`
### Event: EvtAtTime
- **Patterns**:
   - `at %*time%`
### Event: EvtPeriodical
- **Patterns**:
   - `every %*duration%`
### Event: EvtScriptLoad
- **Patterns**:
   - `[on] script load[ing]`
- **ContextValues**:
   - `context-argument[s]`
### Event: EvtWhen
- **Patterns**:
   - `when %=boolean%`
