### private widget methods
```lua
widget.getOwner():String:owner
-- returns the widgets owner name, or nil if no owner was set

widget.getOwnerUUID():String:ownerUUID
-- returns the widgets owner uuid, or nil if no owner was set

widget.setOwner(String:playerName)
-- sets the widget owner if a valid playername is passed, otherwise the owner gets reset to nil.
-- returns true if a valid username or no username (reset) was passed
```