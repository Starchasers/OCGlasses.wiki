### 2D Overlay Widget
## Text2D
`widget = component.glasses.addText2D();`

adds a Text to the 2D Overlay

## setText
`widget.setText("My Text")`


## getText
`=widget.getText()`

(String) returns configured text



# Experimental TrueType support
methods here may change, specially from which location and how fonts get loaded, currently fonts installed on your pc are used.

Fontnames and be queried from the GlassesTerminal
`require("component").glasses.getFonts()`

## setFont
`=widget.setFont("fontname")`

sets a font (empty string resets the font to vanilla minecraft font)

## setAntialias
`=widget.setAntialias(true)`

true or false to enable/disable antialiasing for TrueType Fonts (doesnt affect vanilla font rendering)

## setFontSize
`=widget.setFontSize(24)`

sets the TrueTypeFont size (doesnt affect vanilla font rendering)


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