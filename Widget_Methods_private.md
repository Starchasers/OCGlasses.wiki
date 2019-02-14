### private widget methods
```lua
widget.getOwner():String:owner
-- returns the widgets owner name, or nil if no owner was set

widget.getOwnerUUID():String:ownerUUID
-- returns the widgets owner uuid, or nil if no owner was set

widget.setOwner(String:playerName)
-- sets the widget owner if a valid playername is passed
-- owner gets reset when no name was passed
-- returns true + ownerUUID if a valid username or no username (reset) was passed
-- returns false when something went wrong
```