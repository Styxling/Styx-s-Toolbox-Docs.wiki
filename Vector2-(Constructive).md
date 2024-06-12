Delivers a Vector2.
```lua
Page:Vector2(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	default : Vector2, -- Values not provided default to 0
	limits : {min : Vector2, max : Vector2}, -- optional
	precision : number, -- optional
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local V2 = Page:Vector2({
	label = "Plane",
	default = Vector2.new(2, 4)
})
```

## Default Value
The default value can be a Vector2, a number, a dictionary, or a table. Here are some examples:
```lua
default = Vector2.new(1, 2)
--
default = {1, 2}
--
default = {x = 1, y = 2} -- Omitted values will be set to 0
--
-- The above 3 examples will all yield the same result
--
default = 1 -- This will create a value of Vector2.new(1, 1)
```

## Limits
The min and max values can also be equal to tables, or Vector2 values. If using a table, you can use "x" and "y" as indexes or simply put the numbers in the numerical order you wish them to be in.
```lua
limits = {
	min = Vector2.new(1, 2),
	max = Vector2.new(14, 15)
}
```
```lua
limits = {
	min = 0, -- The x and y values will have a minimum possible value of 0
	max = {14, 15} -- x, y
}
```
```lua
limits = {
	min = { -- This is simply another way you can enter these values.
		x = 1,
		y = 2
	},
	max = 20 -- The x and y values will have a maximum possible value of 20
}
```
If min or max are dictionaries, you can omit a key to remove the restriction for that axis.
```lua
limits = {
	min = {
		x = 1
	},
	max = {
		y = 15
	}
}
```
In the above example, the Y axis has no lower bound and the X axis has no upper bound.

## Precision
Dictates what the inputs should be rounded to. If precision is 1, the input will be rounded to the nearest integer. If the precision is 0.05, it will be rounded to the nearest number divisible by 0.05. Note that if the min and/or max limits are not divisible by the precision value you may end up having an output value that is not divisible by the precision value. This value applies to all axis.

## Methods
Uses the Basic Example as reference
```lua
V2:Hide() -- Hides the UI
V2:Show() -- Shows the UI
V2:GetValue() -> Vector2 -- Gets the current value
V2:SetValue(value : Vector2) -- Sets the current value
V2:GetValueChangedSignal(_function : (Vector2, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```