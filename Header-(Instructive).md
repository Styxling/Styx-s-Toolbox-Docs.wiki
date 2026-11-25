Headers are cosmetic elements that allow a visual degree of organization. Much like how the properties window of Roblox Studio has sections (Data, Tags, Attributes, etc) these headers are expanded by default but, when collapsed make all elements between themselves and the next header vanish. Unlike most other elements, headers don't pass an argument to the parent page's associated function.

Unlike in the [Constructive Method](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Constructive-Method) where headers need to be set manually, headers created via the [Instructive Method] cause subsequent elements to automatically treat the last header as their header. If one created a instruction with the following element types:
```
Color
String
Header
BrickColor
MinMaxVector3
Header
Boolean
Boolean
Button
```
the resulting UI would have the following structure:
```
Color
String
Header
	BrickColor
	MinMaxVector3
Header
	Boolean
	Boolean
	Button
```
Because the Color and String elements are not placed after a header, they cannot be hidden by a header. The BrickColor and MinMaxVector3 elements are after the first header, so the first header could hide them. The two Boolean elements and the Button came after the second header, placing them under the second header's control.

## Input Properties
```lua
{
	type : string,
	label : string
}
```

## Basic Example
```lua
{
	type = "Header",
	label = "Data"
}
```