# terminal commands
```lua
newUniqueKey()
-- generates a new unique terminal key
-- all linked glasses have to be repaired after that

removeAll()
-- removes all widgets

removeWidget(Integer:widgetId)
-- removes a specific widget

getWidgetCount()
-- gets the current widget count

requestResolutionEvents(String:userName)
-- requests the screen resolution event from the specified user
-- userName can be empty to request the event from all active glasses

getConnectedPlayers()
-- gets a list of all connected players, their UUID, screen resolution and GUI size
-- `PLAYER_NAME`, `PLAYER_UUID`, `SCREEN_WIDTH`, `SCREEN_HEIGHT`, `GUI_SCALE_FACTOR`

setRenderResolution(String:userName, Integer:width, Integer:height) 
-- set custom overlay render resolution
-- username can be empty to set the resolution for all active glasses
```