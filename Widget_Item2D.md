### 2D Overlay Widget
## Item2D
```lua
widget = component.glasses.addItem2D()
-- adds a Item Icon to the 2D Overlay
```
```lua
setItem(String:name, Integer:meta):boolean
-- sets the widget item by its name and metaindex
-- returns false if the item couldn't be found/set, otherwise it's true
```

### Examples
```lua
-- add widget which shows an iron sword
glassesTerminal = require("component").glasses
glassesTerminal.removeAll()

Widget_ItemIcon = glassesTerminal.addItem2D()
Widget_ItemIcon.setItem("minecraft:iron_sword", 0)
Widget_ItemIcon.addTranslation(50, 50, 0) -- modifier #1 (translate the render position on the viewport)
Widget_ItemIcon.addScale(40, 40, 40)      -- modifier #2 (scale the render matrix)
```

### methods
* [default](Widget_Methods_default)
  * [getID](Widget_Methods_default#getID)
  * [removeWidget](Widget_Methods_default#removeWidget)
* [private](Widget_Methods_private)
  * [getOwner](Widget_Methods_private#getOwner)
  * [getOwnerUUID](Widget_Methods_private#getOwnerUUID)
  * [setOwner](Widget_Methods_private#setOwner)
* [alignment](Widget_Methods_alignments)
  * [setVerticalAlign](Widget_Methods_alignments#setVerticalAlign)
  * [setHorizontalAlign](Widget_Methods_alignments#setHorizontalAlign)
* [visibility](Widget_Methods_visibility)
  * [isVisible](Widget_Methods_visibility#isVisible)
  * [setVisible](Widget_Methods_visibility#setVisible)
  
* [Modifier Methods](WidgetModifiers)
  * [addColor](WidgetModifiers#addColor)
  * [addRotation](WidgetModifiers#addRotation)
  * [addScale](WidgetModifiers#addScale)
  * [addTranslation](WidgetModifiers#addTranslation)
  * [getModifiers](WidgetModifierMethods#getModifiers)
  * [removeModifier](WidgetModifierMethods#removeModifier)
  * [setCondition](WidgetModifierConditions)
* [Modifier Animation](WidgetModifiers#animation)
  * [setEasing](WidgetModifiers#seteasing)
  * [removeEasing](WidgetModifiers#removeeasing)