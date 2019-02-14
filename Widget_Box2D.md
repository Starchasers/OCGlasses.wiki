### 2D Overlay Widget
## Box2D
```lua
widget = component.glasses.addBox2D();
-- adds a gradient Box to the 2D Overlay
-- add 2 color modifiers to specify the color
```

### Example
```lua
-- draw a rectangle box with a gradient from opaque red to translucent green
glasses = require("component").glasses
widget = glasses.addBox2D();
widget.setSize(100, 20)
widget.addTranslation(50, 50)
widget.addColor(1, 0, 0, 1)
widget.addColor(0, 1, 0, 0.5)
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
* [size methods](Widget_Methods_size)
  * [getSize](Widget_Methods_size#getSize)
  * [setSize](Widget_Methods_size#setSize)
  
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