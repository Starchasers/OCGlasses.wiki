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