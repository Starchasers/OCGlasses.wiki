The Looking At Lets you render an object only if you are looking at a specified block.

Objects with this Attribute have the following functions available:
```lua
getLookingAt():number,number,number,boolean
-- Returns the coordinates of the set block and if the function is currently on or off.

setLookingAt(isLookingAt:boolean)
-- Lets you disable or enable this functionality.

setLookingAt(x:number,y:number,z:number)
-- Lets you set the block, which triggers the rendering of the object.
-- The x, y and z are integer values indicating absolute coordinates of the block in the world.
```

control the distance from which a widget can be seen
```lua
getViewDistance():number
-- returns the current view distance

setViewDistance(number:distance)
-- sets the distance from which the widget can be seen
```

visibility
```lua
isVisible():boolean
-- returns true if the widget will be rendered

setVisible(boolean:visibility)
-- controls visibility of the widget
```

visibility through other objects

note: rendering through objects can give unexpected results when rendering widgets with transparency. As minecraft doesn't depth sort the widgets a widget which is further away can overlay a widget which is closer to the player

```lua
isVisibleThroughObjects():boolean
-- returns true if the widget will be rendered when obstructed by blocks

setVisibleThroughObjects(boolean:visibility)
-- controls if the widget will be visible behind blocks
```

