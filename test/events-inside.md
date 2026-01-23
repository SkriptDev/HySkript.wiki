### Event: EvtLoad
- **Patterns**:
   - `[on] load[ing]`
- **ContextValues**:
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
