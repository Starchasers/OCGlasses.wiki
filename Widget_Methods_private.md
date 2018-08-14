### getOwner
`=widget.getOwner()`

(string) returns the widgets owner name, or nil if no owner was set

### getOwnerUUID
`=widget.getOwnerUUID()`

(string) returns the widgets owner uuid, or nil if no owner was set

### setOwner
`widget.setOwner("playername")`
* (string) Player Nick

   * (boolean) - true if a valid username or no username (reset) was passed 
   * (String) - new widget owners UUID (or nil for resets, invalid requests)

sets the widget owner if a valid playername is passed, otherwise the owner gets reset to nil.
